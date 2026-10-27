# 이벤트·응모 ERD

정리: Codex · 갱신일: 2026-10-27 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-23/full.png) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

이벤트·경품·응모자·응모 요청·배너에 해당하는 도메인 이미지와 6개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

```mermaid
erDiagram
    events ||--o{ event_prizes : has
    events ||--o{ event_participants : accepts
    events ||--o{ event_entries : records
    users ||--o{ event_participants : joins
    users ||--o{ event_entries : requests
    event_participants |o--o{ event_entries : links
    events |o--o{ banners : links
    banner_catalog_lock {
        tinyint id PK
    }
```

참여자 연결은 거절 응모에서 NULL일 수 있고, 배너 이벤트 연결은 이전 URL 행에서 NULL일 수 있습니다. `banner_catalog_lock`은 FK 없이 독립된 제어 행입니다. 복합 FK의 정확한 구성은 아래 관계 표를 따릅니다.

<details>
<summary>과거 도메인 이미지 — 2026-10-23</summary>

[![이벤트·응모 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-23/domains/event.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-23/domains/event.png)

2026-10-23에 제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. `events.detail_image_key`가 포함되며, 도메인 내 테이블·문구·관계선은 다시 그리거나 가리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 이 캡처는 당시 배치 자료입니다. 현재 컬럼·관계 표에는 V028·V029·V031·V036을 보완했으며 캡처보다 최신 SQL 정의를 우선합니다.

</details>

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`events`](#events) | 이벤트 기본 정보·모집 기간·응모 조건·운영 상태 |
| [`event_prizes`](#event_prizes) | 이벤트별 경품·등수·당첨 인원 |
| [`event_participants`](#event_participants) | 이벤트별 접수 완료 응모자와 누적 사용량 |
| [`event_entries`](#event_entries) | 개별 응모 요청의 접수·거절 결과와 요청 장수 |
| [`banners`](#banners) | 이미지·노출 순서·연결 이벤트·이전 URL |
| [`banner_catalog_lock`](#banner_catalog_lock) | 배너 전체 개수·순서 변경을 직렬화하는 고정 제어 행 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`events`](ERD-event#events) → [`banners`](ERD-event#banners) | 1:N | (`event_id`) → (`id`) | 선택 — 이전 URL 행은 NULL 가능 |
| [`events`](ERD-event#events) → [`event_prizes`](ERD-event#event_prizes) | 1:N | (`event_id`) → (`id`) | 필수 |
| [`events`](ERD-event#events) → [`event_participants`](ERD-event#event_participants) | 1:N | (`event_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`event_participants`](ERD-event#event_participants) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`event_entries`](ERD-event#event_entries) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`event_participants`](ERD-event#event_participants) → [`event_entries`](ERD-event#event_entries) | 1:N | (`participant_id`, `user_id`) → (`id`, `user_id`) | 선택 — NULL 가능: `participant_id` |
| [`events`](ERD-event#events) → [`event_entries`](ERD-event#event_entries) | 1:N | (`event_id`) → (`id`) | 필수 |
| [`event_participants`](ERD-event#event_participants) → [`event_entries`](ERD-event#event_entries) | 1:N | (`participant_id`, `event_id`, `user_id`) → (`id`, `event_id`, `user_id`) | 선택 — NULL 가능: `participant_id` |

다른 도메인에서 이 도메인을 참조하는 테이블: [`abuse_cases`](ERD-abuse#abuse_cases) · [`draw_candidates`](ERD-drawing#draw_candidates) · [`draw_publications`](ERD-drawing#draw_publications) · [`draw_results`](ERD-drawing#draw_results) · [`draw_runs`](ERD-drawing#draw_runs) · [`notification_jobs`](ERD-notification#notification_jobs) · [`notifications`](ERD-notification#notifications) · [`ticket_histories`](ERD-ticket#ticket_histories).

## 후속 마이그레이션 반영 — 2026-10-27

- V028: `banners.event_id`와 이벤트 FK·인덱스, `banner_catalog_lock` 테이블을 추가합니다.
- V029: `event_entries.requested_platinum_count`와 등급별 장수 CHECK를 확장합니다.
- V031: `events.detail_image_key`를 추가합니다.
- V036: `event_entries`의 `(created_at,id)`, `(event_id,created_at,id)`와 `event_participants`의 `(event_id,created_at,id)` 조회 인덱스를 추가합니다.

[V028__link_banner_events_and_catalog_lock.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/event/V028__link_banner_events_and_catalog_lock.sql) · [V029__add_platinum_ticket_grade.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/ticket/V029__add_platinum_ticket_grade.sql) · [V031__add_event_detail_image_key.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/event/V031__add_event_detail_image_key.sql) · [V036__add_admin_entry_query_indexes.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/event/V036__add_admin_entry_query_indexes.sql)

## 컬럼 설명

표는 과거 BE dev `88833cef`의 MySQL 메타데이터를 바탕으로 V028·V029·V031·V036의 변경을 보완했습니다. 현재 이벤트·응모 영역은 배너 카탈로그 잠금까지 6개 테이블입니다. MySQL 메타데이터를 다시 추출하지 않았으므로 기존 JSON·이미지는 당시 스냅샷으로 구분하고 최신 SQL 링크를 함께 확인합니다.

관련 마이그레이션: [V006__create_event_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql) · [V017__add_event_list_index.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V017__add_event_list_index.sql) · [V026__add_entry_rejection_columns.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V026__add_entry_rejection_columns.sql) · [V027__add_event_lifecycle_due_indexes.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V027__add_event_lifecycle_due_indexes.sql)

추가 마이그레이션: [V031__add_event_detail_image_key.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/63d6b5b5/storage/db/src/main/resources/db/migration/event/V031__add_event_detail_image_key.sql)

[기존 정의 스냅샷 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-23/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### events

이벤트 기본 정보·모집 기간·응모 조건·운영 상태 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 이벤트 ID |
| `title` | `VARCHAR(200)` | — | 불가 | — | 이벤트 제목 |
| `description` | `TEXT` | — | 불가 | — | 상세 설명 |
| `image_key` | `VARCHAR(500)` | — | 허용 | — | 이미지 저장소 경로 |
| `detail_image_key` | `VARCHAR(500)` | — | 허용 | `NULL` | 이벤트 상세 설명 이미지의 S3 저장 키. 예: `events/uuid.png`. 썸네일·경품 이미지와 별도로 보관하며 URL 자체는 저장하지 않음 |
| `event_type` | `ENUM` | — | 불가 | — | NO_TICKET=응모권 미사용 / TICKET=응모권 사용<br>물리 허용값: `NO_TICKET`, `TICKET` |
| `weighting_enabled` | `TINYINT(1)` | — | 불가 | `0` | 추첨 가중치 적용 여부 |
| `max_tickets_per_user` | `INT` | — | 허용 | — | 사용자별 이벤트 누적 상한 |
| `starts_at` | `DATETIME(6)` | — | 불가 | — | 응모 시작 시각 UTC |
| `ends_at` | `DATETIME(6)` | — | 불가 | — | 응모 마감 시각 UTC |
| `status` | `ENUM` | — | 불가 | — | 이벤트 상태<br>물리 허용값: `SCHEDULED`, `OPEN`, `CLOSED`, `DRAW_CONFIRMED`, `PUBLISHED`, `CANCELED`, `REDRAWING`, `NO_ENTRANTS`, `NO_ELIGIBLE_ENTRANTS` |
| `canceled_at` | `DATETIME(6)` | — | 허용 | — | 취소 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `deleted_at` | `DATETIME(6)` | — | 허용 | — | 논리 삭제 시각 UTC |
| `membership_rule` | `ENUM` | — | 불가 | — | excellent=우수 / vip=VIP / vvip=VVIP<br>물리 허용값: `excellent`, `vip`, `vvip` |

<details>
<summary>CHECK 제약</summary>

- `chk_event_dates`: ``(`ends_at` > `starts_at`)``
- `chk_event_ticket_limit`: ``((`max_tickets_per_user` is null) or (`max_tickets_per_user` > 0))``

</details>

`NO_ELIGIBLE_ENTRANTS`는 과거 DB 상태 매핑을 위해 남은 물리 값이며 신규 종료 정책으로 사용하지 않습니다. 중단 컬럼·등록 관리자 컬럼은 현재 이벤트 테이블에 없습니다.

### event_prizes

이벤트별 경품·등수·당첨 인원 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L26)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 이벤트 경품 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 연결 이벤트 ID |
| `prize_rank` | `INT` | — | 불가 | — | 경품 등수 |
| `name` | `VARCHAR(200)` | — | 불가 | — | 경품명 |
| `description` | `TEXT` | — | 허용 | — | 상세 설명 |
| `winner_count` | `INT` | — | 불가 | — | 당첨 인원 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `image_key` | `VARCHAR(500)` | — | 허용 | — | 경품 이미지 저장소 경로 |

고유 제약: (`event_id`, `prize_rank`)

<details>
<summary>CHECK 제약</summary>

- `chk_event_prize_rank`: ``(`prize_rank` >= 1)``
- `chk_event_prize_winner_count`: ``(`winner_count` > 0)``

</details>

### event_participants

이벤트별 접수 완료 응모자와 누적 사용량 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L43)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 이벤트 응모자 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 연결 이벤트 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 최초 응모 접수 완료·행 생성 시각 UTC |
| `used_ticket_count` | `BIGINT` | — | 불가 | `0` | 사용자별 이벤트 누적 차감 응모권 수 |

고유 제약: (`event_id`, `user_id`) · (`id`, `event_id`, `user_id`) · (`id`, `user_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_participant_used`: ``(`used_ticket_count` >= 0)``

</details>

### event_entries

개별 응모 요청의 접수·거절 결과와 요청 장수 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L58)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 클라이언트가 최초 요청 전에 발급한 응모 UUID. 같은 응모 재시도는 동일 ID, 새로운 추가 응모는 새 ID 사용. PK로 중복 저장 방지 |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 응모 대상 이벤트 ID. 거절 건은 응모자가 없어 직접 보관한다 |
| `participant_id` | `BINARY(16)` | FK | 허용 | — | 접수 완료된 응모의 이벤트 참여자 ID. 거절 건은 NULL |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `status` | `ENUM` | — | 불가 | `ACCEPTED` | 접수 결과. ACCEPTED는 응모자·차감이 있고 REJECTED는 업무 규칙 거절 이력이다<br>물리 허용값: `ACCEPTED`, `REJECTED` |
| `rejection_code` | `VARCHAR(20)` | — | 허용 | — | 거절 건의 오류 코드(예: ENTRY-005, TICKET-006). 접수 건은 NULL |
| `rejection_reason` | `VARCHAR(200)` | — | 허용 | — | 거절 건의 사용자 안내 사유. 원문 예외·개인정보 저장 금지. 접수 건은 NULL |
| `requested_ticket_count` | `INT` | — | 불가 | — | 요청한 응모권 차감 수량 |
| `deducted_ticket_count` | `INT` | — | 불가 | `0` | 실제 차감 응모권 수량 |
| `requested_bronze_count` | `INT` | — | 불가 | `0` | 요청한 브론즈 응모권 장수 |
| `requested_silver_count` | `INT` | — | 불가 | `0` | 요청한 실버 응모권 장수 |
| `requested_gold_count` | `INT` | — | 불가 | `0` | 요청한 골드 응모권 장수 |
| `requested_platinum_count` | `INT` | — | 불가 | `0` | 요청한 플래티넘 응모권 장수 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 접수 완료된 응모의 처리 결과 기록 시각 UTC. 접수 성립·마감 판정은 차감과 함께 트랜잭션 확정 기준 |

<details>
<summary>CHECK 제약</summary>

- `chk_entry_deducted`: ``(`deducted_ticket_count` >= 0)``
- `chk_entry_requested`: ``(`requested_ticket_count` >= 0)``
- `chk_entry_requested_grades`: ``((`requested_bronze_count` >= 0) and (`requested_silver_count` >= 0) and (`requested_gold_count` >= 0) and (`requested_platinum_count` >= 0))``
- `chk_entry_status`: ``(((`status` = _utf8mb4\'ACCEPTED\') and (`participant_id` is not null) and (`rejection_code` is null) and (`rejection_reason` is null)) or ((`status` = _utf8mb4\'REJECTED\') and (`participant_id` is null) and (`rejection_code` is not null) and (`rejection_reason` is not null) and (`deducted_ticket_count` = 0)))``

</details>

`ACCEPTED`는 참여자 ID가 있고 거절 필드가 NULL이며, `REJECTED`는 참여자 ID가 NULL이고 거절 코드·사유가 있습니다. 요청 멱등 키 UUID는 `id`에 저장하며 별도 `idempotency_key` 컬럼은 없습니다. 참여자 연결의 기존 2컬럼·추가 3컬럼 복합 FK를 모두 표시했습니다.

### banners

이미지·노출 순서·이동 URL · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L72)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 배너 ID |
| `image_key` | `VARCHAR(500)` | — | 불가 | — | 이미지 저장소 경로 |
| `display_order` | `INT` | UQ | 불가 | — | 서비스 전체 노출 순서 1~5 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `event_url` | `VARCHAR(500)` | — | 허용 | — | 이전 URL 행 보존용 값 |
| `event_id` | `BINARY(16)` | FK | 허용 | `NULL` | 연결 이벤트 ID. V028 이전 행은 관리자 연결 전까지 NULL |

고유 제약: (`display_order`)

<details>
<summary>CHECK 제약</summary>

- `chk_banner_order`: ``(`display_order` between 1 and 5)``

</details>

`event_url` 자체는 FK가 아니지만 현재 배너는 별도 `event_id`로 이벤트에 연결됩니다. 기존 URL에서 이벤트 ID를 추측해 채우지 않습니다. FK가 이벤트 자동 연쇄 삭제를 의미하지는 않습니다.

### banner_catalog_lock

빈 목록에서도 최대 5개 제한과 순서 변경을 직렬화하는 고정 제어 행입니다.

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `TINYINT` | PK | 불가 | — | 고정값 1. CHECK `id = 1` |

외래 키·UUID·Auditing 필드는 없습니다. 초기 마이그레이션이 `id=1` 한 행을 생성합니다.

[← 사용자](ERD-user) · [ERD 목록](ERD) · [출석 →](ERD-attendance)
