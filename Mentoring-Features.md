# 기능별 구현 방식·사용 이유·검증 근거

- 작성: Codex / 박지훈 검토용
- 기준: 2026-10-16 KST, dev `15f2d95c`
- 관련 작업: [GD-212](https://ureca4.atlassian.net/browse/GD-212)
- 검토 상태: 담당자 확인 전. 게시 여부와 기능 완료 여부는 구분한다.

[멘토링 순서](Mentoring) · [아키텍처](Mentoring-Architecture) · [기능별 설명](Mentoring-Features) · [테스트 결과](Mentoring-Tests)

기능별로 “어떤 요청을 처리하는가 → 현재 구현 방식 → 이 방식이 해결하는 문제 → 무엇을 테스트했는가” 순서로 설명한다. 아래 이유는 현재 코드의 책임과 효과를 설명한 것이며, 과거에 모든 대안을 비교·채택했다는 주장은 아니다. 실제 실행 결과·테스트 수는 [테스트 결과](Mentoring-Tests)를 함께 본다.

## User

**사용자 문맥·관리자 사용자 조회**

- 구현: 미리 준비한 사용자를 선택하고 DB의 역할·멤버십을 대조한다. 본인 정보와 관리자 사용자 목록·상세 조회를 제공한다.
- 사용 이유: 헤더 값을 그대로 권한으로 신뢰하지 않고 실제 DB 값을 사용하며 HTTP 문맥 처리를 공통화한다.
- 검증 항목과 범위: 필수 헤더·UUID·역할 불일치와 본인 응답, 관리자 조회 권한·검색을 테스트한다. 로그인 인증·사용자 정보 수정은 범위 밖이다.
- 코드: [CurrentUserArgumentResolver.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/main/java/com/getddo/api/common/context/CurrentUserArgumentResolver.java)
- 대표 테스트: [UserContextIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/integrationTest/java/com/getddo/api/user/UserContextIntegrationTest.java)

## Event

**이벤트·경품 CRUD·취소·상태 전환**

등록·조회·수정·삭제·취소와 전용 워커의 상세 처리 순서, 설계 선택과 검증 기록은 [이벤트 서비스 흐름](Mentoring-Event-Flows)에 정리했습니다. 아래는 기존 기준 코드의 요약입니다.

- 구현: 이벤트와 경품을 함께 등록하고 시작 전 설정 수정·삭제 제한을 적용한다. 취소는 응모권 반환·안내·감사와 연결하며, 워커가 시작·마감 상태를 전환한다.
- 사용 이유: 부분 등록·부분 반환·업무만 변경되고 감사가 없는 상태를 막는다. 이벤트 잠금으로 응모·취소·추첨의 처리 순서를 맞춘다.
- 검증 항목과 범위: 시간 경계·경품 ID 유지/등수 교체·반환/감사 실패 롤백·두 워커 선점·실패 이벤트 뒤의 처리·인덱스 EXPLAIN을 검증한다. imageKey는 저장하지만 imageUrl 연결은 후속이다.
- 코드: [EventCancellationService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/event/service/EventCancellationService.java)
- 대표 테스트: [EventLifecycleAndAuditIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/integrationTest/java/com/getddo/api/event/EventLifecycleAndAuditIntegrationTest.java)

## Attendance

**출석·연속 출석·보상**

- 구현: KST 업무일로 출석을 기록하고 당일 보상과 월별 연속 출석 단계 보상을 지급한다. 출석·연속 현황·청구·응모권을 같은 트랜잭션에서 확정한다.
- 사용 이유: 동일 날짜 요청·자정 경합·보상 지급 실패에도 출석과 지급 기록이 어긋나지 않게 한다.
- 검증 항목과 범위: 동시 출석, 월별 단계, 자정 처리 순서와 지급 원자성을 검증한다. 기간을 여러 번 호출한 횟수 자체를 출석 일수로 계산하지 않는다.
- 코드: [AttendanceRecorder.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/attendance/service/AttendanceRecorder.java)
- 대표 테스트: [AttendanceConcurrencyTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/src/integrationTest/java/com/getddo/db/attendance/AttendanceConcurrencyTest.java)

## Mission

**퀴즈·설문 조회·제출**

- 구현: 퀴즈 정답 진행·설문 답변·완료 보상 청구를 저장한다. 제출 ID와 최초 요청 해시로 같은 요청의 재전송을 식별한다.
- 사용 이유: 이미 맞힌 문항을 누적하면서 보상은 한 번 지급하고, 같은 제출 ID의 다른 본문을 구별한다.
- 검증 항목과 범위: 동시 완료·지급 실패 롤백·기존 정답 누적·기간 경계·정답 비노출·같은 ID의 다른 요청을 검증한다. 관리자 수동 승인·반려 미션은 제공하지 않는다.
- 코드: [MissionSubmissionRecorder.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/mission/service/MissionSubmissionRecorder.java)
- 대표 테스트: [MissionSubmissionRollbackIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/src/integrationTest/java/com/getddo/db/mission/MissionSubmissionRollbackIntegrationTest.java)

## Game

**게임 조회·시작·결과 검증 기반**

- 구현: 활성 게임 목록·상세·공개 규칙을 조회하고 플레이 시작 시 토큰 해시·규칙 스냅샷·생성 버전·seed를 저장한다. ColorWordValidator가 서버 검증 기반을 제공한다.
- 사용 이유: 조회와 플레이 생성을 분리하고 시작 이후 규칙이 바뀌어도 당시 조건으로 문제·점수를 검증할 수 있게 한다.
- 검증 항목과 범위: 활성 게임·공개 필드·시작 저장 실패·토큰/규칙/seed와 검증기 입력을 테스트한다. 기준 dev의 결과 제출 API·게임 보상·통계 전체 연결은 완료로 표시하지 않는다.
- 코드: [GamePlayStartService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/game/service/GamePlayStartService.java)
- 대표 테스트: [GamePlayApiIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/integrationTest/java/com/getddo/api/game/GamePlayApiIntegrationTest.java)

## Ticket

**응모권 지급·사용·반환·만료·운영 조회**

- 구현: tickets 한 행이 응모권 한 장이며 ticket_histories에 변경 이력을 추가한다. 사용자 조회와 관리자 지급/사용/반환 이력·정합성 점검 조회를 제공한다.
- 사용 이유: 장별 등급·만료·사용 원본을 추적하고 같은 청구·응모·사용 이력의 중복 처리와 잔액 초과 사용을 막는다.
- 검증 항목과 범위: 같은/다른 사용자의 동시 차감·반환, 재요청 재생·만료 경합·호출자 롤백·운영 조회를 MySQL에서 검증한다. 관리자 임의 지급·회수 기능을 의미하지 않는다.
- 코드: [TicketUseService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/ticket/service/TicketUseService.java)
- 대표 테스트: [TicketCrossUserConcurrencyTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/src/integrationTest/java/com/getddo/db/ticket/TicketCrossUserConcurrencyTest.java)

## Entry

**응모 접수·거절 이력·현황**

- 구현: Idempotency-Key UUID를 응모 PK로 사용한다. 이벤트 공유 잠금 → 참여자 → 티켓 순서로 처리하며 접수·차감·이력을 함께 저장한다. 업무 거절은 별도 결과로 기록한다.
- 사용 이유: 클릭 중복·재전송·동시 응모·마감/취소 경합에서 중복 차감과 상한 초과를 막고 최초 처리 결과를 재생한다.
- 검증 항목과 범위: 멱등·등급별 수량·멤버십·마감 직전 최종 검사·중복/거절 이력과 추첨 스냅샷 경합을 검증한다. 커밋 직전 검사와 실제 DB commit 사이 간격의 예외는 공용 응모 규칙을 따른다.
- 코드: [EntryRecorder.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/entry/service/EntryRecorder.java)
- 대표 테스트: [EntryCommitBoundaryIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/src/integrationTest/java/com/getddo/db/entry/EntryCommitBoundaryIntegrationTest.java)

## Drawing

**자동 추첨·재추첨·공개 기록·결과 조회**

- 구현: 후보·응모권 수·가중치·규칙을 고정하고 추첨 실행별 결과를 저장한다. 개별 당첨 취소·빈 자리 재추첨·확인 기록과 공개 버전별 결과를 보관한다.
- 사용 이유: 현재 내부 결과가 달라져도 이미 공개한 버전의 명단을 보존하고 같은 실행의 중복 선정과 사용자 중복 당첨을 막는다.
- 검증 항목과 범위: 스냅샷·선정·실패/lease 복구·기존 당첨 유지·공개 명단/마스킹을 검증한다. 최신 정책의 최초 명단 확인·수동 공개·PUBLISHED 연결(GD-199)은 기준 dev의 기존 공개 서비스와 구분한다.
- 코드: [DrawExecutionService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/drawing/service/DrawExecutionService.java)
- 대표 테스트: [DrawExecutionIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/src/integrationTest/java/com/getddo/db/drawing/DrawExecutionIntegrationTest.java)

## Notification

**알림 생성·모의 발송·읽음·복구**

- 구현: 작업 발생 키와 사용자 조합으로 알림을 생성하고 생성 작업·모의 발송의 선점과 재시도 구간을 관리한다. 읽음은 발송 상태와 분리한다.
- 사용 이유: 장애 후 재처리해도 같은 사용자에게 같은 알림을 중복 생성하지 않고, 늦게 끝난 이전 처리자가 현재 시도를 덮어쓰지 못하게 한다.
- 검증 항목과 범위: 시작·일정 변경·취소 안내, 선점·재시도·수동 복구·중복 방지·본인 읽음을 검증한다. 실제 문자·이메일·외부 푸시는 발송하지 않는다.
- 코드: [NotificationJobService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/notification/service/NotificationJobService.java)
- 대표 테스트: [NotificationJobIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/src/integrationTest/java/com/getddo/db/notification/NotificationJobIntegrationTest.java)

## Common

**공통 응답·시간·감사·요청 제한**

- 구현: 공통 응답·오류·페이지 모델·TimeProvider를 제공한다. AuditLogService는 호출자 트랜잭션에서 변경 근거를 기록하며 요청 제한은 인메모리 카운터를 쓴다.
- 사용 이유: 응답과 날짜 기준을 통일하고 감사 실패를 업무 실패로 전파한다. 반복 요청을 제한하되 멱등·DB 잠금을 대체하지 않는다.
- 검증 항목과 범위: 응답·페이지/날짜 경계·감사 원자성·429/Retry-After·동시 요청을 검증한다. 공통 감사 조회 API는 최신 scope에서 제외돼 있고 Redis 분산 제한은 현재 구현이 아니다.
- 코드: [AuditLogService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/audit/service/AuditLogService.java)
- 대표 테스트: [RateLimitApiIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/integrationTest/java/com/getddo/api/common/ratelimit/RateLimitApiIntegrationTest.java)

## Remaining

기준 dev에 병합된 코드와 현재 공용 정책을 대조한 후속 확인이다. 각 담당자의 작업 브랜치 완료 여부까지 판정하지 않는다.

| 영역 | 기준 dev와 남은 연결 |
| --- | --- |
| 이미지 | images.bucket/base-url 설정과 imageKey 저장은 있다. S3 업로드 API·이벤트/경품 imageUrl·CloudFront·FE 표시 연결은 별도 확인 |
| 게임 | 조회·시작·검증기 기반은 있다. 결과 제출·보상 지급·통계의 전체 API 연결은 기준 dev에 없음 |
| 최초 공개 | 공용 정책은 마감+5분 자동 추첨 후 관리자 확인·별도 수동 공개다. GD-199의 최초 공개 연결을 기존 공개 서비스와 구분해 확인 |
| 배너·관리자 정책 | 공용 계약과 테이블이 존재하는 것만으로 CRUD·순서 관리·정책 운영 API 완료를 판단하지 않음. 기준 dev에 배너 Controller 없음 |
| 지급 전 차단 | abuse_cases 등 저장 구조는 있으나 전용 차단 서비스/API가 기준 dev에 없음. 추첨 후보 제외·응모권 회수를 되살리지 않음 |
| 운영 검증 | 실제 AWS·SSM 배포, 이미지/IAM·CloudFront, FE 종합 흐름과 부하 성능은 로컬 테스트 결과와 별도로 확인 |

정책 원본: [구현 범위](https://github.com/Uplus-GETDDO/getddo-spec/blob/8666b4e/00-requirements/scope.md), [응모 규칙](https://github.com/Uplus-GETDDO/getddo-spec/blob/8666b4e/02-domain/entry.md), [추첨 규칙](https://github.com/Uplus-GETDDO/getddo-spec/blob/8666b4e/02-domain/drawing.md). 기존 ADR·문서의 초안이나 과거 자동 공개 표현을 최신 완료 범위로 사용하지 않는다.
