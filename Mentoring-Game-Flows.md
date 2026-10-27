# 게임 시작·서버 판정·결과 저장·일일 보상 흐름

- 담당자 / 범위: 전민규 / 해당 기능의 BE 구현과 연동 경계
- 작성: Codex 보조, 사용자 요청에 따른 코드·명세 대조
- 작성일: 2026-10-17 KST / 현행 설명 갱신: 2026-10-27 KST
- 기준 코드: README·dev `c1da1bb7`. 날짜·커밋이 표시된 테스트 결과는 당시 실행 기록으로 보존
- 검토 상태: 담당자 확인 전. 설명 게시·CI 성공·병합·실제 운영 완료를 구분한다.

[멘토링 순서](Mentoring) · [기능별 요약](Mentoring-Features) · [알림](Mentoring-Notification-Flows) · [게임](Mentoring-Game-Flows) · [백오피스](Mentoring-Backoffice-Flows) · [배너](Mentoring-Banner-Flows)

## 개요

게임은 FE가 보낸 점수를 그대로 저장하지 않는다. 서버가 시작할 때 규칙·seed·토큰을 발급하고, 종료 시 제출된 답변 또는 입력으로 점수를 계산한다. 유효한 결과의 통계와 보상은 같은 트랜잭션에서 확정한다.

| API | 역할 | 저장에 미치는 영향 |
| --- | --- | --- |
| G01 `GET /games` | 활성 게임 목록 | 조회만 수행 |
| G02 `GET /games/{gameId}` | 공개 규칙·상세 | 토큰이나 플레이를 생성하지 않음 |
| G03 `POST /games/{gameId}/plays` | 새 판 시작 | 플레이·시작 검증 문맥 저장, 201 |
| G04 `PUT /games/{gameId}/plays/{playId}/result` | 종료 입력 제출 | 최초 결과·유효 통계·보상 확정 |
| G05 `GET /games/{gameId}/statistics/me` | 본인 통계·오늘 보상 여부 | 조회로 통계 행·보상을 만들지 않음 |

경로의 `/api/v1`은 생략했다. 색깔·타꼬런·타이밍·주문 네 게임이 같은 시작·결과·통계·보상 흐름을 사용한다. 타꼬런 PR #113은 2026-10-17 병합됐다. 관리자 게임 AG01~03은 공개 게임 API와 별개이며 운영 계약 선결 작업이다.

## 처리 흐름

### ① 조회와 시작을 분리한다

```mermaid
sequenceDiagram
    autonumber
    participant FE as 게임 화면
    participant S as GamePlayStartService
    participant H as 게임별 시작 처리기
    participant DB as MySQL
    FE->>S: G03 새 플레이 시작
    S->>DB: 게임·활성 여부 조회
    S->>H: code·ruleVersion 지원 확인, 저장 규칙 검증
    S->>S: 새 playToken·seed 발급
    S->>DB: 규칙 스냅샷·토큰 해시·생성 버전·seed 저장
    S-->>FE: playId·토큰 원문·공개 규칙·seed
    Note over FE,DB: 상세 조회는 이 저장 흐름을 호출하지 않음
```

토큰 원문은 시작 응답으로 주고 DB에는 해시를 저장한다. 이후 운영자가 게임 설정을 바꾸더라도 발급한 판은 시작 스냅샷으로 판정한다. 시작을 다시 호출하면 새 판이며, 종료 제출의 재시도와는 다르다.

### ② 종료 입력을 검증한다

| 게임 | 서버가 받는 판정 자료 | 서버 판정 | 한 판 최소 보상 점수 |
| --- | --- | --- | ---: |
| 글자색깔 맞추기 | 순서·답·문제별 풀이 시간 | 저장한 생성 버전·seed와 규칙으로 답변 검증 | 50 |
| 타꼬런 | `endTick`, `inputs[].tick/type` | 120Hz·xorshift32로 점프·장애물·충돌 재현 | 400 |
| 타꼬 타이밍 | 종료까지의 타이밍 입력 | 저장 규칙·생성 seed로 성공·퍼펙트·첫 실패 종료 판정 | 50 |
| 타꼬 주문 | 종료까지의 주문 입력 | 저장 규칙·seed로 주문 정답·점수·세 번째 실패 종료 판정 | 18 |

타꼬런은 `TAKKO_RUN`, `takko-run-v1`, `takko-run-generator-v1`을 사용한다. 한 tick은 정확히 1/120초이고 G03의 `tickMs`도 `1000/120` 값이다. 반올림한 8.333ms를 반복해서 계산하지 않는다.

- `endTick`은 0부터 시작하는 마지막 진행 번호다. `endTick=348`이면 349번 진행한다.
- 첫 입력은 tick 0의 `press`다. 같은 tick 입력은 배열 순서를 유지하며 임의 정렬·중복 제거하지 않는다.
- 입력 적용 → 단계·속도 → 거리·점프 → 장애물 이동·생성 → 충돌 순서로 계산한다.
- 첫 충돌이 제출한 마지막 tick에 발생해야 정상 종료다. 충돌 없이 활성 10분의 마지막 번호 71,999까지 진행한 판도 정상 시간 종료다.
- 일시정지·탭 이동·카운트다운은 활성 tick에 포함하지 않는다. 키 해제 효과는 다음 활성 tick 입력으로 유지한다.

### ③ 결과·통계·보상을 하나의 트랜잭션으로 저장한다

```mermaid
sequenceDiagram
    autonumber
    participant FE as 게임 화면
    participant S as GamePlayResultService
    participant R as GamePlayResultRecorder
    participant V as 게임별 판정기
    participant G as TicketGrantService
    participant DB as MySQL
    FE->>S: 같은 playId·토큰·종료 입력 제출
    S->>DB: 소유권·게임·토큰 선확인
    S->>R: 결과 저장 트랜잭션 호출
    R->>DB: 플레이 행 NOWAIT 잠금·토큰 재확인
    alt 이미 확정
        R->>R: 최초 입력 해시와 비교
        R-->>S: 동일 입력이면 최초 결과, 다르면409
    else 미확정
        R->>V: 시작 스냅샷으로 점수 판정
        opt 유효 결과
            R->>DB: 사용자·게임 통계 행 잠금 또는 생성
        end
        R->>DB: 결과·해시·서버 완료 시각 저장
        opt 유효 결과
            R->>DB: 최고점·누적 점수·유효 횟수 갱신
            opt 최소 점수 충족 및 오늘 미수령
                R->>DB: KST 완료일 보상 청구
                R->>G: 기존 지급 서비스로 등급 응모권1장 지급
                G->>DB: 응모권·지급 이력 저장
            end
        end
        Note over R,DB: 결과·통계·청구·지급 실패는 함께 롤백
        R-->>S: 확정 결과
    end
    S-->>FE: 확정200 또는 실제 동시 처리202
```

통계 행을 먼저 잠그는 이유는 같은 사용자·게임의 서로 다른 판이 같은 날 동시에 끝날 수 있기 때문이다. 하루 보상 확인·청구도 같은 직렬화 구간에서 처리하고 DB의 일일 고유 제약으로 중복 지급을 막는다. 점수가 낮아도 유효 결과면 통계에 반영하며 일일 보상 기회를 쓰지 않는다.

### ④ 다시 보내거나 오류가 났을 때

| 상황 | 처리 |
| --- | --- |
| 확정한 판을 같은 입력으로 재전송 | 200, 최초 결과와 보상 그대로 |
| 같은 판에 다른 입력 | 409, 기존 결과 변경 없음 |
| 실제 다른 요청이 그 플레이를 처리 중 | 202 PROCESSING, 점수·보상 미확정 |
| 입력 필드 형식 오류 | 400, 결과를 INVALID로 저장하지 않음 |
| 형식은 맞지만 규칙·시작·종료가 맞지 않음 | 200 INVALID, 점수·통계·보상 제외 |
| 본문 또는 게임별 입력 상한 초과 | 계약에 따라 413, 결과 미확정. 각 게임의 상한을 구분 |
| 결과 제출 한도 초과 | 429와 Retry-After, 저장 처리 전 제한 |
| 타인·없는 판·토큰 불일치 | 404로 숨김 |

플레이 잠금 충돌과 일반 DB 경합을 모두 202로 감추지 않는다. 저장기는 별도 트랜잭션이며 일부 중복·잠금 경합은 롤백된 트랜잭션을 버린 뒤 제한적으로 재시도한다. 최종 실패를 점수 저장 성공으로 응답하지 않는다.

## 설계 선택

- 공통 시작·결과 Controller를 재사용한다. 게임별 차이는 시작 처리기와 판정기에 둬 각 게임의 결과·통계·지급 코드를 중복 구현하지 않는다.
- 점수는 서버가 확정한다. 입력 재현은 입력으로 가능한 결과를 확인하는 방식이며 실제 사람이 플레이했다는 증명은 아니다.
- `playId`와 정규화한 입력 해시를 쓴다. JSON 키 순서·공백은 같은 입력으로 보고 같은 tick의 입력 배열 순서는 다른 기록으로 구분한다.
- 게임별 보상 기준과 사유는 지원 버전을 명시한다. 미지원 게임에 색깔 게임의 50점 기준을 자동 적용하지 않는다.
- 보상 날짜는 최초 서버 완료 시각의 KST 날짜다. FE가 보내는 종료 시각으로 날짜를 바꾸지 않는다.

## 겪은 문제·현재의 대응

| 확인한 문제 | 대응 |
| --- | --- |
| 초기 BE 60Hz·LCG 안과 FE 초안의 120Hz·xorshift32가 다름 | 사용자 선택으로 FE A안·endTick/type 형식에 정렬하고 이전 검증 기록과 분리 |
| 공용 결과 코드를 타꼬런 신규 구현처럼 중복 포함할 위험 | 이미 병합한 GD-159를 최신 dev 기반으로 재사용 |
| 보상 기준 리터럴·미지원 버전의 기본 분기 | 규칙 상수와 버전별 명시 분기로 리뷰 반영 |
| 시작·판정 양쪽의 저장 규칙 오류 처리 중복 | 같은 규칙 파싱 메서드로 모으고 예외 원문의 JSON 은닉 유지 |

## 검증 근거와 한계

사용자가 실행한 타꼬런 초기 PR head d694f10c의 로컬 단위 XML은 1,241개, 실패·오류·스킵 0이었다. 이후 리뷰 반영 head e49f9c58의 GitHub Actions 빌드·테스트와 이미지 빌드는 성공했다. CI의 `./gradlew build`는 단위·MySQL 통합 테스트를 포함한다. 이 문서를 작성하면서 테스트를 새로 실행하지 않았다.

- [GameResultApiIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/e49f9c588c655818740a2da6e1a10bc9d26509d7/api/src/integrationTest/java/com/getddo/api/game/GameResultApiIntegrationTest.java): 기존 결과·멱등·잠금·보상·통계.
- [TakkoRunApiIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/e49f9c588c655818740a2da6e1a10bc9d26509d7/api/src/integrationTest/java/com/getddo/api/game/TakkoRunApiIntegrationTest.java): 타꼬런 상세·시작·형식·저득점·하루 보상·관리자 경계.
- [TakkoRunValidatorTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/e49f9c588c655818740a2da6e1a10bc9d26509d7/core/src/test/java/com/getddo/core/game/service/TakkoRunValidatorTest.java): 종료 번호·시간 상한·입력 시간선·저장 규칙.
- [TakkoRunResponseTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/e49f9c588c655818740a2da6e1a10bc9d26509d7/api/src/test/java/com/getddo/api/game/dto/response/TakkoRunResponseTest.java): 정확한 tickMs와 색깔 게임 응답 호환.

이 절의 수치와 링크는 2026-10-17 타꼬런 시험 기록이다. 현재 네 게임의 구현 여부와 이 과거 실행 범위를 구분한다. FE/BE의 고정 step·seed·입력 기록·G03/G04/G05 연동은 게임별 실행 근거로 확인한다. 통합 테스트의 보상 입력 생성은 Java 재생기를 이용하므로 독립적인 FE/Java 교차 검증을 대신하지 않는다. 실제 개발 DB의 게임 설정과 유효한 GAME 보상 정책, FE 연동·배포는 별도 확인이다. 보상 정책 누락은 보상 대상 결과·통계 저장까지 롤백시킬 수 있다. 서버 실제 경과시간과 활성시간 대조는 합의대로 후속이다. 타이밍·주문의 채택 계약은 [타이밍](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/05-api/game-takko-timing-draft.md)·[주문](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/05-api/game-takko-order-draft.md)을 따르며 각 게임의 시작 처리기·검증기가 현재 dev에 있다.

## 관련 자료

- [GamePlayStartService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/core/src/main/java/com/getddo/core/game/service/GamePlayStartService.java)
- [GamePlayResultService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/core/src/main/java/com/getddo/core/game/service/GamePlayResultService.java)
- [GamePlayResultRecorder.java](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/core/src/main/java/com/getddo/core/game/service/GamePlayResultRecorder.java)
- [TakkoRunReplay.java](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/core/src/main/java/com/getddo/core/game/domain/TakkoRunReplay.java)
- [GameStatisticsService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/core/src/main/java/com/getddo/core/game/service/GameStatisticsService.java)
- [game-takko-run.md](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/02-api/game-takko-run.md)
- [타꼬런 채택 계약](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/05-api/game-takko-run-draft.md) · [공통 게임 API](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/05-api/game.md)
