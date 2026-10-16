# 윤태형 담당 도메인별 서비스 흐름

- 작성: Claude (대화 기반 초안) / 윤태형 확인 전
- 기준: 2026-10-16 KST, 코드는 dev `88833cef`(요청 빈도 제한의 Redis 구현은 PR #107 리뷰 중), 측정 기준 커밋은 각 표에 적는다.
- 측정은 로컬 단일 머신(Docker MySQL 8.4)의 상대 비교이며 운영 성능이 아니다. 측정 코드는 저장소에 포함하지 않았다.
- 관련 작업: [GD-212](https://ureca4.atlassian.net/browse/GD-212)

[멘토링 순서](Mentoring) · [아키텍처](Mentoring-Architecture) · [기능별 설명](Mentoring-Features) · [테스트 결과](Mentoring-Tests)

README에는 각 도메인의 큰 흐름만 두고, 아래에 요청 하나가 처리되는 과정(시퀀스)과 선택·측정 근거를 정리한다.

목차: [응모권](#응모권) · [출석](#출석) · [미션](#미션) · [이벤트 응모](#이벤트-응모) · [요청 빈도 제한](#요청-빈도-제한)

## 응모권

**구현 기능·시연 흐름**

| 항목 | 내용 |
| --- | --- |
| 하는 일 | 응모권 한 장은 `tickets` 한 행이고, 상태가 바뀔 때마다 `ticket_histories`에 이력을 한 줄 추가한다. 지급은 출석·미션 보상 청구와, 차감은 응모와, 반환은 이벤트 취소와 같은 트랜잭션에서 처리하고, 만료는 워커가 처리한다. |
| API | 사용자 `GET /tickets/me`(보유), `GET /tickets/histories/me`(내역), 관리자 `GET /admin/ticket-grants`·`ticket-histories`·`ticket-refunds`·`users/{id}/tickets/consistency`·`tickets/inconsistencies` |
| 핵심 규칙 | 한 장은 두 번 쓰이거나 두 번 만료되지 않는다. 같은 요청을 다시 보내면 확정된 결과를 돌려준다. 등급(브론즈·실버·골드)은 지급 때 정해져 바뀌지 않는다. |
| 시연 흐름 | 출석·미션으로 지급 → 보유 응모권 확인 → 응모로 차감(등급별) → 내역에서 지급·사용 확인 → 관리자 응모권 이력·정합성 조회 |

**차감(응모)과 지급(출석·미션)**

```mermaid
sequenceDiagram
    autonumber
    participant Caller as 호출자 서비스<br/>응모·출석·미션
    participant Grant as TicketGrantService<br/>MANDATORY
    participant Use as TicketUseService<br/>MANDATORY
    participant DB as MySQL

    Note over Caller,DB: 모두 호출자가 연 트랜잭션 안에서 실행된다

    rect rgb(240, 248, 255)
    Caller->>Grant: grant(보상 청구)
    Grant->>DB: 청구 행 FOR UPDATE, 사용자·수량 확인
    alt 이미 지급된 청구
        Grant-->>Caller: 기존 응모권 반환 replayed=true
    else 처음 지급
        Grant->>DB: tickets INSERT + GRANT 이력 INSERT 버전 1
        Grant-->>Caller: 지급 결과
    end
    end

    rect rgb(255, 248, 240)
    Caller->>Use: use(응모 ID, 등급별 장수)
    Use->>DB: 같은 응모 ID의 USE 이력 조회
    alt 이미 처리된 응모 ID
        Use-->>Caller: 요청이 같으면 기존 결과, 다르면 거절
    else 처음 차감
        Use->>DB: 등급별 사용 가능 후보를 만료 빠른 순으로 잠금 없이 조회
        Use->>DB: 후보를 PK 순서로 한 장씩 FOR UPDATE 후 최신 값으로 재판정
        Use->>DB: 만료가 섞였는지 처리 시각으로 다시 확인
        Use->>DB: 상태 SPENT 로 UPDATE + USE 이력 INSERT
        Use-->>Caller: 차감 결과
    end
    end
```

**반환(이벤트 취소)과 만료(워커)**

```mermaid
sequenceDiagram
    autonumber
    participant Cancel as 이벤트 취소 서비스
    participant Refund as TicketRefundService<br/>MANDATORY
    participant Worker as 만료 워커<br/>전용 스레드, 60초 간격
    participant Expire as TicketExpiryService<br/>REQUIRES_NEW
    participant DB as MySQL

    Cancel->>Refund: refund(응모 ID) 응모마다 호출
    Refund->>DB: 응모의 USE 이력과 기존 반환 이력 조회
    alt 모두 이미 반환됨
        Refund-->>Cancel: 기존 결과 replayed=true
    else 반환할 것이 있음
        Refund->>DB: 응모권을 PK 순서로 FOR UPDATE
        Refund->>DB: 사용 직후 상태인지 판정
        Refund->>DB: RETURNED + 새 만료 시각 UPDATE, REFUND 이력 INSERT 원본 USE 연결
        Refund-->>Cancel: 반환 결과
    end

    loop 폴링마다 최대 50묶음, 묶음당 100장
        Worker->>Expire: expireDue(100)
        Expire->>DB: 만료 시각이 지난 응모권을 FOR UPDATE SKIP LOCKED
        Note right of Expire: 다른 처리가 잠근 응모권은 기다리지 않고 건너뜀
        Expire->>DB: EXPIRED UPDATE + EXPIRE 이력 INSERT
        Expire-->>Worker: 처리 장수
    end
```

**설계·기술 선택과 사용 이유**

- **현재 상태와 변경 기록 분리**: `tickets`는 현재 값, `ticket_histories`는 추가만 가능한 이력이다. `(ticket_id, 버전)` UNIQUE가 같은 버전의 중복 처리를, 반환 원본 UNIQUE가 같은 사용의 이중 반환을 DB에서 막는다.
- **차감은 후보를 잠그지 않고 읽은 뒤 PK로 한 장씩 잠금**: 범위 `FOR UPDATE`는 `REPEATABLE_READ`에서 gap lock을 만들 수 있다. PK 단위 잠금은 격리 수준과 상관없이 같은 동작을 한다(측정: PK 단위는 두 격리 수준 모두 약 565ms, 범위 잠금은 `REPEATABLE_READ`에서 770ms).
- **반환은 응모권 상태로 판정하고 상태가 이상할 때만 반환 이력을 잠금 읽기**: 이력이 없는 구간을 읽기 잠금으로 잡으면 서로 다른 사용자의 반환이 교착한다(측정: 항상 잠금 읽기는 60회 중 60회 교착, 현재 방식은 0회).
- **만료는 `FOR UPDATE SKIP LOCKED`**: 서버 여러 대의 워커가 겹쳐도 같은 응모권을 두 번 만료하지 않고, 다른 처리가 잠근 것은 기다리지 않고 건너뛴다(측정: 워커 4대에서 약 3.5초, 일반 `FOR UPDATE`는 20.9초).
- **응모권 서비스는 `MANDATORY`**: 호출자(응모·출석·미션)의 트랜잭션 안에서만 실행해 업무 기록과 함께 커밋·롤백된다.

**문제와 해결 과정**

- **반환 동시 처리의 교착**: 반환 이력을 항상 잠금 읽기로 보자 `REPEATABLE_READ`에서 서로 다른 사용자의 동시 반환이 교착했다. MySQL 교착 기록으로 원인을 확인했다 — `ticket_histories`의 `uq_ticket_histories_refund_source` 인덱스에서 두 트랜잭션이 아직 없는 구간을 읽기 잠금(S)으로 먼저 잡고 각자 그 구간에 INSERT하려다 서로 막혔다. 상태가 이상할 때만 확인하도록 좁혀 해결했다.
- **범위 잠금의 gap lock**: 후보 범위를 `FOR UPDATE`로 잠그는 대신 PK 단위 잠금으로 바꿨다.
- **잠금 순서 뒤집힘**: 만료된 응모권을 다른 것으로 바꿔 다시 잠그면 앞서 쥔 잠금과 순서가 뒤집혀 교착할 수 있어, 만료가 섞였으면 실패시키고(`TICKET-006`) 바꿔 잠그지 않는다.

**테스트 결과 (직접 측정)**

같은 서비스 코드에 잠금 방식만 바꿔 채택한 방식과 검토한 대안을 같은 조건에서 비교했다. 대안(범위 잠금, 항상 잠금 읽기, 일반 `FOR UPDATE`)은 비교용으로 만든 변형이고, 측정 코드는 저장소에 포함하지 않았다. 로컬 단일 머신(i5-1240P, RAM 15.7GB, Docker MySQL 8.4 Testcontainers, JDK 21)의 상대 비교이며 운영 성능이 아니다.

| 측정 | 실행일 | 기준 커밋 | 실행 명령 | 결과 |
| --- | --- | --- | --- | --- |
| 반환 이력 잠금 | 2026-10-16 | dev `9bc9ea00` | `GETDDO_BENCH=1 ./gradlew :storage:db:integrationTest --tests '*RefundDeadlockBenchmarkTest*'` | 채택 방식 교착 0건, 대안 교착 |
| 만료 워커 잠금 | 2026-10-16 | dev `9bc9ea00` | `GETDDO_BENCH=1 ./gradlew :storage:db:integrationTest --tests '*LockingBenchmarkTest*'` | 두 방식 모두 중복·누락 0건 |
| 차감 잠금 | 2026-10-16 | dev `9bc9ea00` | 위와 같음 | 두 방식 모두 실패 0건 |
| 교착 기록 캡처 | 2026-10-16 | `feat/GD-208` `18f00dda` | `GETDDO_BENCH=1 ./gradlew :storage:db:integrationTest --tests '*DeadlockCaptureTest*'` | 대안은 1회차에 교착, 채택 방식은 10회 0건 |

| 비교 | 조건 | 채택한 방식 | 대안 |
| --- | --- | --- | --- |
| 반환 이력 잠금 읽기(`REPEATABLE_READ`) | 서로 다른 사용자 4명 동시 반환, 60회 반복 | 교착 0회 | **항상 잠금 읽기: 60회 중 60회 교착**(반환 240건 중 180건 실패) |
| 반환 이력 잠금 읽기(`READ_COMMITTED`) | 같은 조건 | 교착 0회 | 교착 0회(구간 잠금이 없어 차이 없음) |
| 만료 워커(4,000장, 배치 100장) | 워커 2대 / 4대 | `SKIP LOCKED`: 약 7.5초 / 약 3.5초 | 일반 `FOR UPDATE`: 24.1초 / 20.9초(워커를 늘려도 빨라지지 않음) |
| 차감 잠금(`READ_COMMITTED`) | 같은 사용자 차감 4 + 지급 4 동시, 12회 | PK 단위 568ms | 범위 `FOR UPDATE` 568ms(차이 없음) |
| 차감 잠금(`REPEATABLE_READ`) | 같은 조건 | PK 단위 564ms | 범위 `FOR UPDATE` 770ms(약 37% 느림, 반복 간 범위가 겹쳐 크기는 단정하지 않음) |

**교착 원인(MySQL 교착 기록)**: `ticket_histories`의 `uq_ticket_histories_refund_source` 인덱스에서 두 트랜잭션이 아직 없는 구간을 읽기 잠금(S)으로 먼저 잡은 뒤 각자 그 구간에 INSERT(삽입 의도 잠금)하려다 서로 막혔고, 한쪽이 롤백됐다. 만료 워커는 모든 경우 처리 4,000장과 만료 이력 4,000건이 일치했다.



## 출석

**구현 기능·시연 흐름**

| 항목 | 내용 |
| --- | --- |
| API | `POST /api/v1/attendances` 출석, `GET /attendances/today` 오늘 현황, `GET /attendances?month=` 월별 조회 |
| 하는 일 | 서버 KST 업무일 기준으로 하루 한 번 출석을 인정하고, 일일 보상과 연속 출석 단계 보상(초기 설정 7일·14일·28일)을 응모권으로 지급한다. |
| 핵심 규칙 | 같은 날 다시 눌러도 새로 기록하거나 지급하지 않고 확정된 결과를 `created=false`로 돌려준다. 연속 출석은 매월 초기화되고, 같은 달 같은 단계의 보상은 한 번만 지급한다. |
| 시연 흐름 | 출석 버튼 → 일일 보상 응모권 지급 → 오늘 현황과 월별 달력의 연속 일수·단계 달성 확인 → 같은 날 다시 눌러 중복 지급이 없는지 확인 |

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant RL as RateLimitInterceptor
    participant S as AttendanceService<br/>트랜잭션 없음
    participant R as AttendanceRecorder<br/>READ_COMMITTED
    participant T as TicketGrantService<br/>MANDATORY
    participant DB as MySQL

    C->>RL: POST /attendances
    alt 사용자 한도 초과
        RL-->>C: 429 + Retry-After
    else 통과
        RL->>S: attend(사용자)
    end
    S->>S: 요청 시각을 한 번만 읽는다
    S->>R: record(사용자, 요청 시각)
    R->>DB: KST 업무일의 기존 출석 조회

    alt 오늘 이미 출석
        R-->>S: 저장된 결과 created=false
    else 첫 출석
        R->>DB: 일일 보상 정책 조회 (없으면 ATTENDANCE-001)
        R->>DB: 출석 INSERT, UNIQUE 사용자+날짜
        R->>DB: 월 연속 현황 FOR UPDATE 후 연속 일수와 새로 도달한 단계 계산
        R->>DB: 일일 보상 청구 INSERT
        R->>T: grant(일일 청구)
        T->>DB: 응모권 + GRANT 이력 INSERT
        loop 새로 도달한 단계마다
            R->>DB: 단계 보상 청구 INSERT
            R->>T: grant(단계 청구)
        end
        R-->>S: created=true, 보상 목록
    end

    opt 같은 날 동시 요청으로 UNIQUE 위반이나 교착
        S->>R: 새 트랜잭션에서 한 번 재처리
        R-->>S: 먼저 확정된 출석을 반환
    end

    S-->>C: 201 처음 출석, 200 이미 출석
```

**설계·기술 선택과 사용 이유**

- **한 트랜잭션에서 확정**: 출석 기록, 보상 청구, 응모권 지급을 함께 커밋하거나 함께 롤백해 "출석은 됐는데 보상이 빠지는" 일을 막는다.
- **바깥 서비스는 트랜잭션 없이(`NOT_SUPPORTED`)**: 안쪽 트랜잭션이 UNIQUE 위반이나 교착으로 롤백되면 그 트랜잭션은 다시 쓸 수 없다. 바깥에서 새 트랜잭션으로 한 번 더 처리해 먼저 확정된 출석을 돌려준다.
- **요청 시각을 한 번만 읽음**: 잠금을 기다리는 사이 KST 자정이 지나도 다음 날 출석으로 바뀌지 않는다.
- **동시성**: `(user_id, 출석일)` UNIQUE가 같은 날 중복을 막고, 월별 연속 현황 행을 `FOR UPDATE`로 잠가 같은 사용자의 동시 요청을 직렬화한다.

**문제와 해결 과정**

- 같은 날 연타·동시 요청과 자정 경계에서 이중 지급 위험 → UNIQUE 제약을 최종 방어선으로 두고, 위반이나 교착이면 새 트랜잭션에서 한 번만 재처리해 먼저 확정된 결과를 돌려준다.
- 호출자 트랜잭션에 합류하면 롤백 표시가 남아 재처리를 할 수 없었다 → 출석을 독립된 업무 단위로 분리했다.
- 연속 일수가 요청이 처리된 순서에 따라 달라지지 않도록 출석 기록(날짜)에서 다시 계산한다(순서가 뒤바뀐 출석 테스트로 검증).

## 미션

**구현 기능·시연 흐름**

| 항목 | 내용 |
| --- | --- |
| API | `GET /missions` 목록, `GET /missions/{id}` 상세, `POST /missions/{id}/submissions` 제출, `GET /missions/{id}/submissions/me` 내 제출 내역 |
| 하는 일 | 퀴즈·설문 제출을 받아 채점하고, 완료하면 보상 청구와 응모권 지급까지 한 트랜잭션에서 처리한다. |
| 핵심 규칙 | 퀴즈는 문항별 정답을 누적한다(한 번에 모두 보낼 필요 없음). 설문은 필수 문항에 모두 답해야 완료된다. 이미 완료한 미션을 다시 제출해도 추가 보상이 없다. 서버 도착 시각이 운영 기간 `[시작, 종료)` 안일 때만 받는다. |
| 시연 흐름 | 미션 목록 → 퀴즈 오답 제출(미완료) → 정답 제출(완료, 응모권 1장) → 같은 미션 재제출(추가 보상 없음) → 내 제출 내역 |

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant RL as RateLimitInterceptor
    participant S as MissionSubmissionService<br/>트랜잭션 없음
    participant R as MissionSubmissionRecorder<br/>READ_COMMITTED
    participant T as TicketGrantService<br/>MANDATORY
    participant DB as MySQL

    C->>RL: POST /missions/{id}/submissions<br/>Idempotency-Key
    alt 사용자 또는 미션별 한도 초과
        RL-->>C: 429 + Retry-After
    else 통과
        RL->>S: submit(사용자, 미션, 제출 ID, 답변)
    end
    S->>R: record
    R->>DB: 같은 제출 ID 조회
    alt 이미 처리된 제출 ID
        R->>R: 처음 요청 해시와 비교
        R-->>C: 같으면 저장된 결과 200, 다르면 409
    else 새 제출
        R->>DB: 미션 조회와 기존 완료 여부 확인
        R->>R: 서버 수신 시각이 운영 기간 안인지 판정 (밖이면 MISSION-004)
        R->>R: 채점 (퀴즈는 문항별 정답 누적, 설문은 필수 답변 검증)
        R->>DB: 제출 + 답변 INSERT, 요청 해시 저장
        R->>DB: 새로 맞힌 문항 진행 기록 (문항 ID 순서)
        opt 이번 제출로 완료
            R->>DB: 보상 청구 INSERT, UNIQUE 사용자+미션
            R->>T: grant(미션 청구)
            T->>DB: 응모권 + GRANT 이력 INSERT
        end
        R-->>S: 제출 결과 + reward (완료 때만)
    end

    opt UNIQUE 위반이나 잠금 실패
        S->>R: 새 트랜잭션에서 한 번 재처리
        R-->>S: 먼저 확정된 결과
    end
    Note over R,DB: 지급이 실패하면 제출, 답변, 정답 진행, 청구가 모두 롤백된다
    S-->>C: 201 새 제출, 200 재전송
```

**설계·기술 선택과 사용 이유**

- **제출 ID(`Idempotency-Key`)를 PK로**: 별도 멱등 테이블 없이 같은 키의 동시 요청을 PK가 직렬화한다.
- **처음 요청의 SHA-256 해시로 재전송 판정**: 이미 정답으로 완료한 문항의 답변은 저장하지 않아 저장된 답변만으로는 처음 요청을 복원할 수 없다. 해시로 같은 요청인지 다른 요청인지(409)를 가린다.
- **유일 제약 세 개로 동시 완료 직렬화**: 제출 PK, `(사용자, 퀴즈 문항)`, `(사용자, 미션)` 보상 청구.
- **한 트랜잭션**: 지급이 실패하면 제출·답변·정답 진행·청구가 모두 롤백된다.

**문제와 해결 과정**

- 재전송 본문 비교를 저장된 답변으로 하면 처음 요청을 복원하지 못해 다른 요청을 같은 요청으로 판정할 수 있었다 → 처음 요청의 해시 컬럼을 새 마이그레이션으로 추가했다.
- 같은 사용자의 동시 요청이 서로의 문항 행을 반대 순서로 기다리는 교착 위험 → 새로 맞힌 문항을 문항 ID 순서로 기록하도록 고정했다.
- 단답형 채점이 입력 공백이나 유니코드 조합 차이로 어긋나지 않도록 정규화(NFC, 앞뒤 공백 제거 등) 규칙을 두었다.

## 이벤트 응모

**구현 기능·시연 흐름**

| 항목 | 내용 |
| --- | --- |
| API | `POST /api/v1/events/{id}/entries` 응모, `GET /events/{id}/entries/me`·`GET /users/me/entries` 내 응모 내역, `GET /events/{id}/eligibility` 자격 확인, `GET /events/{id}/statistics` 현황 |
| 하는 일 | 응모 기록, 응모권 차감, 차감 이력, 응모자 누적 수량을 한 트랜잭션에서 확정한다. |
| 핵심 규칙 | 응모 ID(`Idempotency-Key`)가 곧 PK라서 같은 요청을 다시 보내면 최초 결과를 돌려준다(같은 키에 다른 내용이면 409). 마감은 차감 뒤와 커밋 직전, 두 번 확인한다. 업무 거절은 `REJECTED` 행으로 남기고 같은 키로 다시 보내면 처음과 같은 오류를 돌려준다. |
| 시연 흐름 | 자격 확인 → 등급별 응모권 수량을 골라 응모 → 접수 결과·잔여 응모권·사용 이력 일치 확인 → 같은 키로 재전송(중복 차감 없음) → 마감 이후 응모 거절과 내 응모 내역의 거절 기록 |

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant RL as RateLimitInterceptor
    participant S as EntryService<br/>트랜잭션 없음
    participant R as EntryRecorder<br/>READ_COMMITTED
    participant U as TicketUseService<br/>MANDATORY
    participant J as EntryRejectionRecorder<br/>REQUIRES_NEW
    participant DB as MySQL

    C->>RL: POST /events/{id}/entries<br/>Idempotency-Key
    alt 사용자 또는 이벤트별 한도 초과
        RL-->>C: 429 + Retry-After
    else 통과
        RL->>S: enter(응모 요청)
    end
    S->>R: record
    R->>DB: 같은 응모 ID 조회
    alt 이미 있는 응모 ID
        R-->>C: 접수 건은 기존 영수증, 거절 건은 처음과 같은 오류, 내용이 다르면 409
    else 새 응모
        R->>DB: 이벤트 행 FOR SHARE
        R->>R: 멤버십, 기간, 요청 형태, 1회 및 누적 상한 검증
        R->>DB: 참여자 행 PK FOR UPDATE (없으면 삽입)
        R->>DB: 응모 INSERT
        R->>U: use(응모 ID, 등급별 장수)
        U->>DB: 응모권 PK 잠금, SPENT UPDATE, USE 이력 INSERT
        R->>DB: 참여자 누적 차감 수량 증가
        R->>R: 마감 재확인, 커밋 직전 beforeCommit 에서 한 번 더 확인
        R-->>S: 영수증
    end

    opt 업무 거절 (마감, 멤버십 미달, 응모권 부족 등)
        R--xS: 예외 + 트랜잭션 롤백
        S->>J: 거절 이력 기록
        J->>DB: REJECTED 행 INSERT, 같은 응모 ID
        S-->>C: 처음 오류를 그대로 응답
    end
    opt 같은 키의 동시 요청으로 UNIQUE 위반이나 교착
        S->>R: 새 트랜잭션에서 한 번 재처리
    end

    S-->>C: 201 새 응모, 200 재전송
```

**설계·기술 선택과 사용 이유**

- **이벤트 행은 `FOR SHARE`로 읽음**: 응모끼리 서로 막지 않고, 추첨 준비의 `FOR UPDATE`만 진행 중인 응모의 커밋을 기다린다. 쓰기 잠금이면 같은 이벤트의 모든 응모가 줄을 서 인기 이벤트에서 병목이 된다(측정: 같은 이벤트에 64명이 동시 응모할 때 처리량 102건/초 대 23건/초, 약 4.4배).
- **잠금 순서 고정**: `이벤트(FOR SHARE)` → `참여자(PK FOR UPDATE)` → `응모권`으로 항상 같은 순서로 잡아 교착을 피한다.
- **멱등 키 = PK**: 별도 멱등 테이블 없이 같은 키의 동시 요청을 PK가 직렬화한다.
- **마감 이중 확인**: 차감 뒤 한 번, 커밋 직전에 한 번 더 확인한다. 추첨 준비는 진행 중인 응모의 커밋을 기다렸다가 후보에 넣으므로, 커밋 직전 확인이 없으면 마감 직후 커밋된 응모가 후보가 될 수 있다.
- **거절 이력은 `REQUIRES_NEW`**: 거절은 응모 트랜잭션을 롤백시키므로 거절 기록을 별도 트랜잭션에서 남기고 원래 오류를 다시 던진다.

**문제와 해결 과정**

- **마감 판정의 틈**: 확인과 DB의 커밋 확정 사이의 아주 짧은 간격은 어떤 구현으로도 없앨 수 없다. 공용 도메인 명세에 "마감 판정 예외"로 승인되어 있고, 간격 크기를 보장하는 수치는 문서에서 제거했다.
- **거절 건 저장**: 같은 트랜잭션에 거절을 쓸 수 없어 전용 서비스를 `REQUIRES_NEW`로 분리했다. 같은 키의 동시 요청은 PK가, 거절 기록의 중복 키는 먼저 확정된 결과를 다시 읽어 돌려주는 것으로 처리했다.
- **이벤트 행 잠금 선택**: 쓰기 잠금과 공유 잠금을 같은 조건에서 비교해 공유 잠금을 채택했다(아래 측정).

**테스트 결과 (직접 측정)**

| 측정 | 실행일 | 기준 커밋 | 실행 명령 | 결과 |
| --- | --- | --- | --- | --- |
| 이벤트 행 잠금 | 2026-10-16 | dev `9bc9ea00` | `GETDDO_BENCH=1 ./gradlew :storage:db:integrationTest --tests '*LockingBenchmarkTest*'` | 두 방식 모두 실패 0건 |

같은 서비스 코드에 이벤트 행 잠금 방식만 바꿔 같은 조건에서 비교했다(대안은 비교용 변형, 측정 코드는 저장소에 포함하지 않음). 로컬 단일 머신(i5-1240P, RAM 15.7GB, Docker MySQL 8.4 Testcontainers)의 상대 비교다.

| 비교 | 조건 | `FOR SHARE`(채택) | `FOR UPDATE` |
| --- | --- | --- | --- |
| 이벤트 행 잠금 | 서로 다른 사용자 64명이 같은 이벤트에 동시 응모, 동시 8, 8회 반복 | 중앙값 626ms, 102건/초, 건당 p95 102ms | 중앙값 2,774ms, 23건/초, 건당 p95 380ms (**약 4.4배 느림**) |

반복마다 범위가 겹치지 않았다(523~775ms 대 2,525~2,852ms).



## 요청 빈도 제한

**구현 기능·시연 흐름**

| 항목 | 내용 |
| --- | --- |
| 적용 대상 | 응모(사용자 20회/분, 같은 이벤트 10회/분), 출석(5회/분), 미션 제출(20회/분, 같은 미션 5회/분), 게임 결과 제출(10회/분) |
| 하는 일 | 사용자별로 일정 시간 안에 보낼 수 있는 요청 수를 제한한다. 넘으면 `429`, 오류 코드 `COMMON-006`, 다시 시도할 수 있을 때까지의 초를 `Retry-After`로 돌려준다. 거절은 비즈니스 로직보다 먼저 일어나 DB 작업(응모권 차감, 거절 이력 저장)을 하지 않는다. |
| 핵심 규칙 | 사용자는 `X-User-ID`로 구분한다. 고정 창 방식이라 창 안에서 한도까지 허용하고 창이 끝나면 다시 센다. 제한기가 실패하면 요청을 막지 않고 통과시키고 경고 로그를 남긴다. |

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant RL as RateLimitInterceptor
    participant L as RateLimiter<br/>메모리 또는 Redis
    participant API as Controller

    C->>RL: 요청 + X-User-ID
    RL->>RL: @RateLimited 정책 확인, 사용자 ID 형식 확인
    alt 정책 없음 또는 ID 없음/형식 오류
        RL->>API: 제한하지 않고 통과 (기존 사용자 검증이 처리)
    else 제한 대상
        RL->>L: tryAcquire(정책+사용자, 한도, 창)
        opt 범위별 한도가 있음 (이벤트, 미션)
            RL->>L: tryAcquire(정책+사용자+범위, 범위별 한도, 창)
        end
        alt 한도 초과
            RL-->>C: 429 COMMON-006 + Retry-After
        else 허용
            RL->>API: 통과
        end
    end
    Note over RL,L: 제한기가 실패하면 경고 로그만 남기고 통과시킨다 (fail-open)
```

**설계·기술 선택과 사용 이유**

- 서버 메모리 구현은 서버가 한 대일 때만 정확하다. 서버가 여러 대이면 한도가 서버마다 따로 적용되므로 `RateLimiter` 인터페이스 뒤에서 저장소를 환경변수(`RATE_LIMIT_STORE`)로 고르게 했다.
- Redis 구현은 Lua 스크립트 하나로 횟수 증가와 만료 설정을 원자적으로 실행하고, 창은 Redis 서버 시계로 잰다. 서버 사이의 시계 차이와 동시 요청에 영향받지 않는다.
- 제한 때문에 응모·출석이 모두 멈추는 것보다 낫다는 판단으로 저장소 장애 시에는 요청을 통과시킨다(fail-open).

**문제와 해결 과정**

- 서버 메모리 구현의 "서버별로 따로 센다" 한계 → Redis 구현(PR #107, 리뷰 중)으로 같은 키를 하나로 센다. 서버 두 대를 흉내 낸 테스트와 동시 50건 요청에서 정확한 횟수를 확인했다.
- 연결이 느리거나 끊겨도 요청이 오래 붙잡히지 않게 연결 500ms·명령 300ms 제한 시간을 두었다.
- 고정 창이라 창 경계에서 최대 한도의 두 배까지 허용될 수 있다는 한계가 있고, 슬라이딩 윈도·토큰 버킷 등과의 비교는 추후 예정이다.

참고: [요청 빈도 제한 문서](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/docs/02-api/rate-limit.md)
