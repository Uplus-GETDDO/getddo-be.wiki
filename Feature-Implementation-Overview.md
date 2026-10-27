# 기능별 구현 상세

공통 기반·사용자·이벤트·출석·미션·요청 제한·차단 이력·알림·게임·백오피스의 주요 기능과 설계를 한곳에 정리했습니다. 인프라·추첨·응모·응모권은 [백엔드 README](https://github.com/Uplus-GETDDO/getddo-be/tree/dev)에서 먼저 확인할 수 있습니다.

## 목차

1. [공통 기반](#공통-기반)
2. [사용자](#사용자)
3. [이벤트·경품 관리·이벤트 취소](#이벤트경품-관리이벤트-취소)
4. [출석](#출석)
5. [미션](#미션)
6. [요청 빈도 제한](#요청-빈도-제한)
7. [응모 자동 일시 차단·이력 조회](#응모-자동-일시-차단이력-조회)
8. [알림](#알림)
9. [게임](#게임)
10. [백오피스·배너](#백오피스배너)

## 공통 기반

여러 기능에서 사용하는 HTTP 응답·오류·사용자 문맥·시간·페이지 조회·감사 기록을 제공합니다.

| 기능 | 구현 내용 |
| --- | --- |
| 응답·오류 | `ResponseEnvelope`와 공통 예외 처리로 성공·실패 응답을 통일 |
| 사용자 문맥 | `@CurrentUser`로 요청 헤더와 DB 사용자 정보를 대조한 사용자 전달 |
| 시간·페이지 | 공통 시간 기준과 페이지 조회·응답 모델을 기능별로 재사용 |
| 감사 기록 | 처리자·대상·변경 전후 정보를 해당 업무의 트랜잭션에 함께 기록 |

공통 기반은 표현과 반복 처리를 맡고, 관리자 자격·상태 전이 등 업무 규칙은 각 기능의 Service에서 검사합니다.

상세: [공통 기능 설명](Mentoring-Features#common) · [API 안내](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/README.md)

## 사용자

- 사전 등록된 가상 사용자를 조회하고 본인 정보·역할·멤버십을 사용자 문맥으로 제공합니다.
- 요청의 `X-User-ID`·역할·선택 멤버십을 DB 정보와 대조합니다. 관리자 권한은 각 관리자 기능에서도 검사합니다.
- 사용자 멤버십 `excellent/vip/vvip`와 응모권 등급 `BRONZE/SILVER/GOLD/PLATINUM`은 별개입니다.
- 시연용 사용자 선택을 제공하며 별도 회원가입·로그인 토큰 발급은 제공하지 않습니다.

상세: [사용자 설명](Mentoring-Features#user) · [사용자 문맥·헤더](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/user-profile.md)

## 이벤트·경품 관리·이벤트 취소

이벤트의 모집 기간·최소 멤버십·응모 방식과 경품별 등수·당첨 예정 인원을 관리합니다.

| 기능 | 처리 방식 |
| --- | --- |
| 등록 | 이벤트와 경품을 같은 트랜잭션에서 저장 |
| 조회 | 사용자·관리자 목록·상세 제공, 관리자 검색·정렬과 사용자 `myEntered`·목록 `winnerCount` 지원 |
| 수정 | 시작 전 진행 예정 이벤트만 수정, 기존 경품 ID를 유지하며 설정·이미지 교체 |
| 삭제 | 시작 전·응모 이력 없음 조건에서 논리 삭제, 배너는 관리자 별도 삭제 |
| 취소 | 이벤트 상태·응모권 반환·알림 작업·감사 기록을 함께 확정 |
| 모집 상태 | 전용 워커가 시작·마감 시각에 따라 상태 전환 |

이미지는 JPG·PNG 파일을 BE로 전송해 S3에 업로드합니다. 업로드 응답의 `imageKey`는 등록·수정에 사용하고 `imageUrl`은 미리보기·화면 표시에 사용합니다. 이벤트 썸네일 `imageKey`, 상세 안내 `detailImageKey`, 경품별 `imageKey`를 구분합니다.

변경 시에는 이벤트 잠금을 얻은 뒤 상태·시각을 다시 검사합니다. 이벤트·경품·감사 기록을 함께 처리해 일부만 반영되는 상황을 막습니다.

상세: [이벤트 처리 흐름·검증](Mentoring-Event-Flows) · [이미지 업로드](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/event-images.md)

## 출석

- KST 날짜를 기준으로 일일 출석·연속 출석 일수·단계별 보상을 관리합니다.
- 동일 사용자·날짜의 중복 기록을 막고 출석·보상 청구·응모권 지급을 함께 확정합니다.
- 같은 요청의 재전송이나 자정 전후 동시 요청에서도 최초 처리 결과와 업무일을 기준으로 처리합니다.
- 관리자는 일일·연속 출석 보상 정책을 조회하고 다음 적용일·적용월의 정책을 예약합니다.

일일 기록과 연속 출석 진행 상태를 구분해 보존하고, 보상 기준은 적용 중인 정책에서 읽습니다.

상세: [출석 흐름](Mentoring-Domain-Flows#출석) · [관리자 출석 정책](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/admin-attendance-policy.md)

## 미션

- 퀴즈·설문 제출과 완료 보상, 관리자 미션 등록·조회·설문 집계를 제공합니다.
- 퀴즈는 저장된 문제와 정답을 기준으로 판정하고, 설문은 제출 항목의 형식과 누락 여부를 검사합니다.
- 같은 제출 ID의 재전송과 유효한 새 제출을 구분하며, 같은 사용자의 퀴즈 동시 제출을 직렬화합니다.
- 제출·완료 판정·보상 청구·응모권 지급을 함께 처리해 중복 지급과 부분 반영을 막습니다.

설문 집계와 서술 답변 조회는 관리자 운영 기능에서 제공하며, 개별 응답자를 노출하지 않는 조회 범위를 따릅니다.

상세: [미션 흐름](Mentoring-Domain-Flows#미션) · [관리자 미션](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/admin-mission.md)

## 요청 빈도 제한

- 사용자별 요청 횟수를 제한하고 초과 시 `429`와 `Retry-After`를 반환합니다.
- Redis 공유 카운터로 여러 API 서버에 들어온 요청을 함께 집계합니다.
- 로컬 기본 `memory` 모드는 서버별로 요청 수를 관리하며 Redis 모드와 구분합니다.

요청 제한은 과도한 호출을 제어하고, 동일 요청의 중복 반영은 각 업무의 요청 ID·DB 제약·트랜잭션으로 방지합니다.

상세: [요청 빈도 제한](Mentoring-Domain-Flows#요청-빈도-제한) · [API·설정](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/rate-limit.md)

## 응모 자동 일시 차단·이력 조회

- 반복 요청 초과 조건을 충족하면 응모를 일시 차단하고 종료 시각까지 동일한 차단 결과를 반환합니다.
- Redis Lua로 요청 집계·차단 판정·근거 저널을 처리합니다.
- 별도 워커가 저널의 최초 판정 근거를 MySQL에 저장하고 실패한 저장을 재시도합니다.
- 관리자는 사용자·이벤트 정보와 차단 시각·판정 근거를 목록·상세에서 조회합니다.

차단은 이후 응모 요청에 적용합니다. 이미 정상 접수된 응모를 추첨에서 제외하거나 지급된 응모권을 자동 회수하는 기능으로 확장하지 않습니다.

상세: [자동 차단 구현](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/entry-auto-blocking.md) · [관리자 이력 조회](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/abuse-cases.md) · [저장 워커](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/06-runbook/abuse-history-worker.md)

## 알림

이벤트 시작·일정 변경·취소·결과 발표를 사용자 알림으로 연결합니다. 사용자별 목록·개별 읽음·전체 읽음과 관리자 실패 알림 확인·재처리를 제공합니다.

| 단계 | 처리 방식 |
| --- | --- |
| 작업 등록 | 원인이 되는 업무 변경과 알림 작업을 같은 트랜잭션에 저장 |
| 사용자 알림 생성 | 수신 대상을 확정하고 진행 위치를 저장하며 묶음 생성 |
| 모의 발송 | 대상 선점 후 결과 저장, 실패 시 정해진 간격으로 재시도 |
| 조회·읽음 | 본인 알림만 조회·변경, 목록 조회 자체는 읽음 상태를 바꾸지 않음 |

워커는 작업 상태·선점 차수·진행 위치를 확인해 중복 생성과 늦은 결과의 덮어쓰기를 방지합니다. 실제 외부 문자·이메일·푸시 발송은 제공하지 않습니다.

상세: [알림 흐름](Mentoring-Notification-Flows) · [워커 운영](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/06-runbook/notification-worker.md)

## 게임

| 타꼬런 | 글자색깔 맞추기 | 타꼬 타이밍 | 타꼬 주문 |
| --- | --- | --- | --- |
| ![타꼬런](https://raw.githubusercontent.com/Uplus-GETDDO/getddo-be/dev/docs/assets/games/takko-run.jpg) | ![글자색깔 맞추기](https://raw.githubusercontent.com/Uplus-GETDDO/getddo-be/dev/docs/assets/games/color-word.jpg) | ![타꼬 타이밍](https://raw.githubusercontent.com/Uplus-GETDDO/getddo-be/dev/docs/assets/games/takko-timing.jpg) | ![타꼬 주문](https://raw.githubusercontent.com/Uplus-GETDDO/getddo-be/dev/docs/assets/games/takko-order.jpg) |

- 네 게임의 목록·상세·시작·결과 제출·개인 통계·일일 보상을 제공합니다.
- 시작할 때 서버 규칙·게임 정보를 저장하고 결과 제출 시 플레이 소유권과 입력을 검증합니다.
- 게임별 검증기가 입력을 해석하며, 프론트에서 보낸 점수를 그대로 확정 점수로 사용하지 않습니다.
- 유효 결과·통계·보상 청구·응모권 지급을 함께 확정합니다. 보상은 사용자·게임별 KST 하루 1회입니다.
- 동일 플레이의 같은 입력 재전송은 기존 결과를 반환하고, 변경된 입력은 충돌로 처리합니다.

상세: [게임 처리 흐름·검증](Mentoring-Game-Flows) · [결과·보상·통계](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/game-results.md)

## 백오피스·배너

관리자에게 사용자·응모·참여자·응모권·일별 집계 조회와 배너 운영 기능을 제공합니다.

| 기능 | 구현 내용 |
| --- | --- |
| 사용자·참여 조회 | 검색·필터·정렬·페이지 조회와 사용자 표시명 제공 |
| 응모권·일별 집계 | 지급·사용·반환 이력과 업무별 운영 현황 조회 |
| 배너 CRUD | 이미지 키·연결 URL·노출 순서 등록·수정·삭제 |
| 배너 순서 | 순서 교환·삽입·삭제 후 재배치를 원자적으로 처리 |
| 운영 복구 | 알림 실패 내역 확인과 허용된 재처리 제공 |

관리자 조회는 업무별 읽기 모델을 사용하고, 상태를 변경하는 복구·배너 작업은 별도 권한·검증·감사 경계에서 처리합니다. 전용 공통 감사 로그 조회 화면은 제공 범위에 포함하지 않습니다.

상세: [백오피스 흐름](Mentoring-Backoffice-Flows) · [배너 흐름](Mentoring-Banner-Flows) · [사용자 조회](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/admin-users.md)

## 검증 자료

- [기능별 테스트 기록](Mentoring-Tests)
- [동시성·정합성 검증](Consistency-Verification)
- 각 기능의 상세 문서에 처리 흐름·설계 선택과 검증 근거를 연결했습니다.
