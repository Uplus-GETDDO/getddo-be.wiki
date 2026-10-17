# 이벤트·경품 관리와 취소·모집 상태 전환

- 작성: Codex 보조 / 박지훈 확인 전
- 갱신일: 2026-10-17 KST
- 코드 기준: dev [`6daa5119`](https://github.com/Uplus-GETDDO/getddo-be/tree/6daa51196d24cce298d2824cdeae0ef883fa4408)
- 테스트 기록: 2026-10-16, dev `15f2d95c`. 이번 문서 작성에서는 테스트를 재실행하지 않았습니다.

[README 수행 경과](https://github.com/Uplus-GETDDO/getddo-be/blob/docs/GD-212/README.md#프로젝트-수행-경과) · [멘토링 안내](Mentoring) · [이벤트 ERD](ERD-event) · [테스트 결과](Mentoring-Tests)

README에는 시연의 큰 흐름과 핵심 선택을 두고, 이 문서에는 요청 처리 순서와 저장 경계·문제 해결 근거를 정리합니다. 다이어그램은 핵심 서비스와 저장 작업을 중심으로 표현했으며 Controller의 응답 변환 등은 생략했습니다.

## 개요

이벤트에 제목·설명·기간·응모 조건과 등수별 경품·당첨 인원을 설정합니다. 사용자와 관리자가 목록·상세를 조회하고, 관리자는 시작 전 수정·삭제와 이벤트 취소를 요청합니다. 시작·마감 시각에 모집 상태를 바꾸는 워커도 이 범위입니다.

| 기능 | API 또는 호출 주체 | 주요 저장 정보 |
| --- | --- | --- |
| 등록 | `POST /api/v1/admin/events` | 이벤트·경품·등록 감사 기록 |
| 조회 | `GET /api/v1/events`, `GET /api/v1/events/{eventId}`와 관리자 조회 | 상태·기간·조건·경품 조회 |
| 수정 | `PUT /api/v1/admin/events/{eventId}` | 전체 설정·경품·일정 변경 작업·변경 감사 기록 |
| 삭제 | `DELETE /api/v1/admin/events/{eventId}` | 삭제 시각·시작 알림 생성 중지·삭제 감사 기록 |
| 취소 | `POST /api/v1/admin/events/{eventId}/cancel` | 취소 상태·시각·반환·취소 안내 작업·감사 기록 |
| 모집 상태 전환 | 전용 이벤트 워커 | 진행 예정·진행 중·마감 상태와 감사 기록 |

실제 응모 접수·응모권 차감은 응모 기능, 반환의 장별 처리와 이력은 응모권 기능, 후보 확정·추첨·당첨자 공개는 추첨 기능이 맡습니다. 이벤트 서비스는 필요한 기능을 호출하고 함께 확정할 저장 작업의 범위를 정합니다. 공용 정책은 [이벤트 규칙](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/02-domain/event.md)과 [이벤트 API](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/05-api/event.md)를 따릅니다.

## 처리 흐름

### ① 이벤트·경품 등록

```mermaid
sequenceDiagram
    autonumber
    participant A as 관리자
    participant S as EventRegistrationService
    participant DB as MySQL
    participant Audit as 감사 기록 서비스

    A->>S: 이벤트 설정과 경품 목록 등록
    Note over S,Audit: 한 트랜잭션에서 처리
    S->>DB: 활성 관리자 확인
    S->>S: 기간·응모 조건·경품 구성 검증
    S->>S: 현재 시각으로 초기 상태 결정
    S->>DB: 이벤트와 경품 저장
    S->>Audit: EVENT_CREATE와 생성 스냅샷 기록
    Audit->>DB: audit_logs 추가
    S-->>A: 커밋 후 201과 등록 결과
```

- 경품은 별도 등록을 완료한 뒤 붙이지 않고 이벤트와 함께 저장합니다. 같은 등수에 경품 종류 하나와 당첨 인원을 설정합니다.
- 종료 시각은 시작 시각보다 뒤여야 하며, 응모권 사용 여부·가중치·1인 상한의 조합을 검사합니다. 등록과 수정은 같은 검증 기준을 사용합니다.
- 초기 상태는 시작 전이면 `SCHEDULED`, 모집 기간 안이면 `OPEN`, 마감 후이면 `CLOSED`입니다. 과거에 시작한 이벤트 등록도 서버 시각에 맞는 상태로 처리합니다.
- 이벤트·경품 저장이나 감사 기록 중 하나가 실패하면 모두 롤백합니다. 이벤트만 남거나 경품 일부만 남는 등록 성공을 반환하지 않습니다.

### ② 사용자·관리자 조회

조회 서비스는 읽기 트랜잭션에서 목록과 전체 건수를 읽습니다. 저장소는 JDBC로 조건을 조합하고, 관리자 목록의 경품은 해당 페이지의 이벤트 ID를 모아 한 번에 읽습니다.

| 입력·상황 | 처리 |
| --- | --- |
| 상세 경로의 이벤트 ID | Spring의 `@PathVariable UUID` 변환을 사용합니다. 잘못된 형식은 서비스 호출 전에 거절하고, 서비스는 권한과 미삭제 이벤트 존재 여부를 확인합니다. |
| 관리자 `from`, `to` | KST `YYYY-MM-DD` 날짜를 받습니다. 시작일 자정 이상·종료일 다음 날 자정 미만으로 변환해 모집 기간이 겹치는 이벤트를 찾습니다. |
| 날짜 검색 예시 | 10월 10~23일 검색은 10월 24일 00:00 직전까지 포함합니다. 10월 5~15일 모집 이벤트도 검색 기간과 겹치므로 포함합니다. |
| 재추첨 중 사용자 표시 | 발표 기록이 있으면 `PUBLISHED`, 최초 발표 전이면 `DRAW_CONFIRMED`로 표현합니다. 관리자 응답에는 실제 `REDRAWING`을 제공합니다. |
| 삭제된 이벤트 | 사용자·관리자 목록과 상세에서 제외합니다. 상세는 없는 이벤트와 동일하게 404로 처리합니다. |

관리자 응답의 `drawScheduledAt`은 마감 +5분의 최초 자동 추첨 기준 시각입니다. 실제 당첨자 공개 시각은 관리자의 발표 요청으로 정해지므로 이 값으로 사용자 발표 카운트다운을 만들지 않습니다.

### ③ 시작 전 수정과 경품 교체

```mermaid
sequenceDiagram
    autonumber
    participant A as 관리자
    participant S as EventModificationService
    participant DB as MySQL
    participant N as 알림 변경 서비스
    participant Audit as 감사 기록 서비스

    A->>S: 전체 설정과 경품 목록 PUT
    S->>S: 관리자·입력 검사
    S->>DB: 이벤트·경품 잠금 조회
    S->>S: 잠금 획득 후 현재 시각·상태 재검사
    S->>S: 시작 앞당김·경품 ID 소유권 검사
    alt 기존 ID와 전체 설정이 같음
        S-->>A: 저장·알림·감사 추가 없이 기존 결과
    else 실제 변경
        S->>DB: 기존 경품을 빈 임시 등수로 이동 후 flush
        S->>DB: 최종 설정·경품 목록 반영 후 flush
        opt 시작 시각을 늦춤
            S->>N: 이전 시작 작업 중지·일정 변경 안내 등록
        end
        S->>Audit: EVENT_UPDATE와 변경 전후 기록
        Note over S,Audit: 저장·알림 작업·감사를 함께 커밋 또는 롤백
        S-->>A: 변경 결과
    end
```

- 미삭제 이벤트가 `SCHEDULED`이고 현재 시각이 기존 시작 시각 전이어야 합니다. 잠금을 기다리는 동안 시작됐다면 수정하지 않습니다.
- 시작 시각은 유지하거나 늦출 수 있으며, 현재 설정된 시작 시각보다 앞당길 수 없습니다.
- 유지할 경품은 기존 ID를 보내고, 신규 경품은 ID 없이 보냅니다. 목록에서 빠진 기존 경품은 제거합니다. 다른 이벤트의 경품 ID와 중복 ID는 거절합니다.
- ID 없는 경품은 이름·설명이 같아도 신규입니다. 등록 후 응답의 ID를 다음 수정에 사용해야 하며, ID 없는 요청을 그대로 다시 보내는 것을 같은 경품 수정으로 간주하지 않습니다.
- 실제 시작 연기에만 일정 변경 안내를 등록합니다. 제목·설명·경품만 바뀌면 일정 변경 알림을 만들지 않습니다.

예를 들어 A 경품이 1등, B 경품이 2등일 때 A를 바로 2등으로 바꾸면 B와 겹쳐 DB의 등수 중복 금지에 걸립니다. 두 경품을 비어 있는 임시 등수로 옮긴 뒤 최종 2등·1등을 적용합니다. 중간 상태는 커밋하지 않고 기존 ID와 생성 시각을 유지합니다.

### ④ 삭제와 취소

두 기능은 목적과 저장 결과가 다릅니다.

| 구분 | 삭제 | 취소 |
| --- | --- | --- |
| 허용 조건 | 시작 전이고 응모 이력 없음 | 이미 취소된 상태를 제외한 미삭제 이벤트 |
| 이벤트 저장 | `deleted_at` 기록, 기존 status 유지 | `CANCELED`와 `canceled_at` 기록 |
| 이벤트·경품 행 | 물리 삭제하지 않음 | 유지 |
| 응모권 반환 | 정상 삭제 조건에서는 차감 응모가 없음 | 해당 이벤트의 차감 응모를 찾아 반환 |
| 알림 | 남은 시작 알림 생성을 중지하고 기존 생성 알림은 보존 | 취소 안내 작업 등록 |
| 재요청 | 이미 삭제됐으면 404 | 이미 취소됐으면 409 `EVENT-017` |

삭제는 이벤트 잠금을 얻은 뒤 시각과 응모 이력을 검사하고, 삭제 시각·시작 알림 중지·`EVENT_DELETE` 감사 기록을 함께 저장합니다. 시작 전이면 취소된 이벤트도 응모 이력이 없는 조건에서 삭제할 수 있습니다. 배너 행은 자동으로 삭제하지 않고 관리자가 별도로 관리합니다.

취소는 다음 순서로 처리합니다.

```mermaid
sequenceDiagram
    autonumber
    participant A as 관리자
    participant S as EventCancellationService
    participant DB as MySQL
    participant R as 응모권 반환 서비스
    participant N as 알림 변경 서비스
    participant Audit as 감사 기록 서비스

    A->>S: 이벤트 ID와 취소 사유
    S->>S: 활성 관리자·취소 사유 검사
    S->>DB: 이벤트 쓰기 잠금·미삭제 상태 조회
    alt 이미 취소됨
        S-->>A: 409 EVENT-017
    else 취소 가능
        S->>DB: CANCELED·취소 시각 저장
        loop 차감이 있었던 응모마다
            S->>R: 원본 응모 ID로 반환
            R->>DB: 응모권 상태·REFUND 이력 반영
        end
        S->>N: 취소 안내 작업 등록
        S->>Audit: EVENT_CANCEL·전후 상태·반환 수량 기록
        Note over S,Audit: 취소·반환·안내 작업·감사를 함께 확정
        S-->>A: 200과 확정된 반환 수량
    end
```

반환 서비스는 호출자의 트랜잭션에 참여합니다. 반환이나 안내 작업·감사 저장이 실패하면 취소 상태도 함께 롤백합니다. 알림 작업 등록 성공과 사용자별 알림의 실제 생성·모의 발송 완료는 구분합니다.

취소 서비스는 `READ_COMMITTED`를 사용합니다. 이벤트 잠금을 기다리는 동안 먼저 확정된 응모의 USE 이력을 반환 서비스가 일반 조회로도 읽도록 하기 위해서입니다. 이벤트를 먼저 잠그고 응모·응모권, 알림 순서로 처리합니다. 이미 취소된 요청에서는 반환·안내·감사 기록을 다시 추가하지 않습니다.

### ⑤ 시작·마감 자동 전환

```mermaid
sequenceDiagram
    autonumber
    participant W as 이벤트 전용 워커
    participant S as EventLifecycleService
    participant T as 이벤트별 전환 서비스
    participant DB as MySQL
    participant Audit as 감사 기록 서비스

    W->>S: 전환 대상 순회 요청
    S->>DB: 마지막 시도 ID 다음의 처리 대상 조회
    loop 후보 이벤트마다
        S->>T: 이벤트 ID·이번 순회 기준 시각
        T->>DB: FOR UPDATE SKIP LOCKED
        alt 이미 잠겼거나 전환 조건이 바뀜
            T-->>S: 건너뜀
        else 전환 가능
            T->>DB: 모집 상태 변경
            T->>Audit: EVENT_STATUS_CHANGE 기록
            Note over T,Audit: 이벤트 한 건의 상태·감사를 함께 커밋
            T-->>S: 처리 결과
        end
        Note right of S: 한 건 실패는 롤백하고 다음 후보 계속 처리
    end
    S->>S: 마지막 시도 ID로 순회 위치 갱신
```

- 전용 스레드 하나에서 기본 1초의 고정 지연으로 실행하고, 한 번에 최대 20개 후보를 순회합니다. 같은 시각에 시작하는 이벤트도 순서대로 처리하며, 한 워커의 폴링은 겹치지 않습니다.
- `SCHEDULED`는 시작 시각이 지나면 `OPEN`, 마감까지 지났으면 바로 `CLOSED`가 됩니다. `OPEN`은 마감 시각이 지나면 `CLOSED`로 바꿉니다.
- 후보 목록 전체에 하나의 트랜잭션을 걸지 않고 이벤트마다 따로 처리합니다. 이미 다른 요청이나 워커가 잠근 이벤트는 기다리지 않고 다음 후보로 넘어갑니다.
- 마지막으로 **처리를 시도한** 이벤트 ID를 기억합니다. 실패한 이벤트만 매번 처음부터 고르지 않도록 뒤의 ID부터 순환하며, 이 위치 정보 자체를 상태 전환 완료 기록으로 사용하지는 않습니다.
- 추첨·공개 서비스가 상태를 바꿀 때는 `EventStatusChangeService.changeStatus(eventId, expectedStatus, newStatus)`를 제공합니다. 호출자의 트랜잭션 안에서만 실행하고(`MANDATORY`), 예상 상태 불일치나 취소 상태의 복귀를 거절합니다. 이 메서드가 추첨이나 공개를 대신 수행하지는 않습니다.

## 설계 선택

| 선택 | 사용 이유 |
| --- | --- |
| HTTP 변환과 업무 검증 분리 | UUID·날짜 바인딩은 Spring, 권한·상태·기간·경품 규칙은 서비스가 검사합니다. 관리자 날짜를 UTC 검색 경계로 바꾸는 처리도 조회 서비스에 둡니다. |
| JDBC 조회·JPA 변경 | 검색 조건·공개 상태·페이지 건수는 SQL로 표현하고, 이벤트·경품 변경은 Entity와 트랜잭션으로 관리합니다. |
| 이벤트 행 잠금 후 재검사 | 응모·수정·삭제·취소·상태 전환이 같은 이벤트를 처리할 때 최신 상태를 기준으로 순서를 맞춥니다. |
| 업무와 공통 감사 기록의 원자성 | 설정·상태만 바뀌고 변경 이력이 빠지는 일을 막습니다. 감사 저장 실패도 업무 저장과 함께 롤백합니다. |
| 이벤트별 워커 트랜잭션·순환 조회 | 실패한 한 이벤트가 다른 이벤트의 시작·마감을 계속 막지 않도록 합니다. |
| 전용 스케줄러 | 오래 걸리는 다른 예약 작업과 이벤트 모집 상태 폴링이 같은 스레드를 기다리지 않게 합니다. |

## 겪은 문제

| 문제 | 원인과 보완 |
| --- | --- |
| 시작 전 요청이 잠금 대기 후에도 수정됨 | 입력 수신 시각만으로 판단하지 않고 잠금 획득 후 시각·상태를 다시 검사합니다. |
| 경품의 1등·2등 교환이 중간에 실패 | 등수 UNIQUE가 중간 저장에도 적용됩니다. 비어 있는 임시 등수와 중간 flush를 거쳐 최종 등수를 반영합니다. |
| 삭제와 알림 생성의 교착 | 서로 다른 잠금 순서를 이벤트 → 알림 작업 순서로 맞췄습니다. 실제 두 트랜잭션의 생성 선행·삭제 선행 경합 테스트로 확인했습니다. |
| 감사 저장 실패가 후속 이벤트 전환까지 막음 | 후보 전체가 아니라 한 이벤트씩 확정하고, 실패 후에도 다음 후보를 처리하도록 분리했습니다. |

## 검증 기록

다음은 **2026-10-16 KST, dev `15f2d95c`**에서 실제 실행해 보존한 기록입니다. 2026-10-17 문서 변경의 신규 실행 결과가 아닙니다.

| event 패키지 범위 | 실행 수 | 실패·오류·건너뜀 |
| --- | ---: | --- |
| 단위·MVC·설정 | 131 | 모두 0 |
| MySQL 통합 | 124 | 모두 0 |
| 합계 | **255** | 모두 0 |

실행 명령:

```powershell
.\gradlew.bat test build --continue --offline --no-daemon --init-script gradle/test-limits.init.gradle --max-workers=1 --no-parallel
```

이 명령은 프로젝트 전체 테스트·빌드이고, 위 표는 그중 event 패키지 집계입니다. 원본은 [실행 결과 설명](Mentoring-Tests), [집계 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/mentoring-2026-10-16/test-summary.json), [클래스별 CSV](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/mentoring-2026-10-16/test-classes.csv)에 있습니다. 기능 동시성 검증을 운영 처리량·성능 개선 수치로 설명하지 않습니다.

| 대표 검증 | 확인한 동작 |
| --- | --- |
| 등록·조회 | 이벤트·경품·감사 저장의 롤백, 기간·응모 조건, 모집 기간 겹침 검색과 공개 상태 응답 |
| 수정 | 잠금 대기 중 시작 시각 경계, 경품 ID 유지·등수 교환, 동일 설정 재요청과 변경 안내 중복 방지 |
| 삭제 | 논리 삭제·경품 보존·조회 제외, 생성 중 알림과 경합, 삭제 감사·알림 중지 실패 롤백 |
| 취소 | 응모 차감과 경합, 반환·안내·감사 실패 롤백, 이미 취소된 요청의 부가 처리 없음 |
| 상태 전환 | 두 워커의 선점, 잠긴 이벤트 건너뛰기, 감사 실패 뒤 다른 이벤트 처리와 재시도 |
| 내부 상태 변경 | 호출자 트랜잭션 참여, 커밋·롤백 후 상태, 취소·삭제·예상 상태 불일치 거절 |

## 관련 구현과 테스트

- [등록 서비스](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/event/service/EventRegistrationService.java) · [조회 서비스](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/event/service/EventQueryService.java)
- [수정 서비스](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/event/service/EventModificationService.java) · [경품 등수 교체](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/storage/db/src/main/java/com/getddo/db/event/entity/EventEntity.java)
- [삭제 서비스](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/event/service/EventDeletionService.java) · [취소 서비스](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/event/service/EventCancellationService.java)
- [전용 워커](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/api/src/main/java/com/getddo/api/event/config/EventLifecycleWorker.java) · [이벤트별 전환](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/event/service/EventLifecycleTransitionService.java)
- [등록 통합 테스트](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/integrationTest/java/com/getddo/api/event/AdminEventRegistrationTest.java) · [수정 통합 테스트](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/integrationTest/java/com/getddo/api/event/AdminEventModificationTest.java)
- [삭제 통합 테스트](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/integrationTest/java/com/getddo/api/event/AdminEventDeletionTest.java) · [취소 통합 테스트](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/integrationTest/java/com/getddo/api/event/AdminEventCancellationTest.java)
- [모집 상태·감사 통합 테스트](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/integrationTest/java/com/getddo/api/event/EventLifecycleAndAuditIntegrationTest.java) · [내부 상태 변경 통합 테스트](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/src/integrationTest/java/com/getddo/db/event/EventStatusChangeIntegrationTest.java)
