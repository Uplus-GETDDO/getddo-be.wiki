# 이벤트·응모 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

이벤트·경품·응모자·응모 요청·배너에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![이벤트·응모 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/event.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/event.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`events`](#events) | 이벤트 기본 정보와 응모 조건 |
| [`event_prizes`](#event_prizes) | 이벤트별 경품·등수·당첨 인원 |
| [`event_participants`](#event_participants) | 이벤트별 응모자와 자격 상태 |
| [`event_entries`](#event_entries) | 개별 응모 요청과 처리 결과 |
| [`banners`](#banners) | 이벤트 배너와 노출 순서 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### events

이벤트 기본 정보와 응모 조건 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L4)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 이벤트 ID |
| `created_by` | `BINARY(16)` | FK | 불가 | — | 등록 관리자 ID |
| `title` | `VARCHAR(200)` | — | 불가 | — | 이벤트 제목 |
| `description` | `TEXT` | — | 불가 | — | 상세 설명 |
| `image_key` | `VARCHAR(500)` | — | 허용 | — | 이미지 저장소 경로 |
| `event_type` | `ENUM` | — | 불가 | — | NO_TICKET=응모권 미사용 / TICKET=응모권 사용<br>허용값: `NO_TICKET`, `TICKET` |
| `weighting_enabled` | `BOOLEAN` | — | 불가 | `0` | 추첨 가중치 적용 여부 |
| `max_tickets_per_user` | `INT` | — | 허용 | — | 사용자별 이벤트 누적 상한. 일반 가중치 5, 미적용 1, 월말 소진용 NULL. 미사용 이벤트는 응모권 0장 |
| `starts_at` | `DATETIME(6)` | — | 불가 | — | 응모 시작 시각 UTC |
| `ends_at` | `DATETIME(6)` | — | 불가 | — | 응모 마감 시각 UTC |
| `status` | `ENUM` | — | 불가 | — | 이벤트 상태<br>허용값: `SCHEDULED`, `OPEN`, `CLOSED`, `DRAW_CONFIRMED`, `PUBLISHED`, `SUSPENDED`, `CANCELED`, `REDRAWING`, `NO_ENTRANTS`, `NO_ELIGIBLE_ENTRANTS` |
| `suspended_from_status` | `ENUM` | — | 허용 | — | 중단 직전 상태. SCHEDULED=예정 / OPEN=진행. 재개는 이 값을 복원하지 않고 현재 시각으로 판정. 마감 후 중단 요청은 즉시 취소<br>허용값: `SCHEDULED`, `OPEN` |
| `suspended_at` | `DATETIME(6)` | — | 허용 | — | 일시 중단 시각 UTC |
| `canceled_at` | `DATETIME(6)` | — | 허용 | — | 취소 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `deleted_at` | `DATETIME(6)` | — | 허용 | — | 논리 삭제 시각 UTC. NULL이면 삭제되지 않은 이벤트 |
| `membership_rule` | `ENUM` | — | 불가 | — | excellent=우수 / vip=VIP / vvip=VVIP<br>허용값: `excellent`, `vip`, `vvip` |

외래 키:

- (`created_by`) → [`users`](ERD-user#users) (`id`)

### event_prizes

이벤트별 경품·등수·당첨 인원 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L29)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 이벤트 경품 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 연결 이벤트 ID |
| `prize_rank` | `INT` | — | 불가 | — | 경품 등수. 단일 경품은 1 |
| `name` | `VARCHAR(200)` | — | 불가 | — | 경품명 |
| `description` | `TEXT` | — | 허용 | — | 상세 설명 |
| `image_key` | `VARCHAR(500)` | — | 허용 | — | 이미지 저장소 경로 |
| `winner_count` | `INT` | — | 불가 | — | 당첨 인원. 1 이상 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |

고유 제약: (`event_id`, `prize_rank`)

외래 키:

- (`event_id`) → [`events`](ERD-event#events) (`id`)

### event_participants

이벤트별 응모자와 자격 상태 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L45)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 이벤트 응모자 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 연결 이벤트 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `eligibility_status` | `ENUM` | — | 불가 | — | ELIGIBLE=제외되지 않음 / EXCLUDED=추첨 대상 제외<br>허용값: `ELIGIBLE`, `EXCLUDED` |
| `exclusion_reason` | `TEXT` | — | 허용 | — | 추첨 대상 제외 상세 사유 |
| `excluded_at` | `DATETIME(6)` | — | 허용 | — | 추첨 대상 제외 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 최초 응모 접수 완료·행 생성 시각 UTC |
| `used_ticket_count` | `BIGINT` | — | 불가 | `0` | 사용자별 이벤트 누적 차감 응모권 수. 조건부 UPDATE로 상한 원자적 검증 |
| `exclusion_reason_code` | `ENUM` | — | 허용 | — | EXCLUDED에서 필수. ABUSE=부정 확인 / INELIGIBLE=자격 미달. 제외 사유와 관계없이 해당 이벤트 차감 응모권 반환; 부정 획득분은 반환·회수 동시 처리<br>허용값: `ABUSE`, `INELIGIBLE` |

고유 제약: (`event_id`, `user_id`) · (`id`, `event_id`, `user_id`)

외래 키:

- (`event_id`) → [`events`](ERD-event#events) (`id`)
- (`user_id`) → [`users`](ERD-user#users) (`id`)

### event_entries

개별 응모 요청과 처리 결과 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L64)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 개별 응모 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 연결 이벤트 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `participant_id` | `BINARY(16)` | FK | 허용 | — | ACCEPTED일 때만 연결. REJECTED는 기존 응모자가 있어도 NULL |
| `idempotency_key` | `VARCHAR(100)` | — | 불가 | — | 동일 요청 중복 처리 방지 키 |
| `requested_ticket_count` | `INT` | — | 불가 | — | 요청한 응모권 차감 수량 |
| `deducted_ticket_count` | `INT` | — | 불가 | `0` | 실제 차감 응모권 수량 |
| `status` | `ENUM` | — | 불가 | — | ACCEPTED=접수 완료 / REJECTED=접수 거절<br>허용값: `ACCEPTED`, `REJECTED` |
| `rejection_code` | `VARCHAR(50)` | — | 허용 | — | REJECTED에서 필수. 전용 코드 없는 업무상 거절은 OTHER |
| `rejection_reason` | `VARCHAR(500)` | — | 허용 | — | 거절 상세 사유. OTHER이면 구체적 사유 필수 |
| `single_entry_guard` | `INT` | — | 허용 | — | 1회 제한 이벤트의 성공 건만 1. 추가 응모 및 거절 건은 NULL |
| `requested_at` | `DATETIME(6)` | — | 불가 | — | 서버 요청 수신 시각 UTC |
| `accepted_at` | `DATETIME(6)` | — | 허용 | — | 접수 완료 시각 UTC. 성공은 created_at과 동일, 거절은 NULL |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 응모 처리 결과 확정·행 생성 시각 UTC. 성공 시 accepted_at과 동일 |

고유 제약: (`event_id`, `user_id`, `idempotency_key`) · (`event_id`, `user_id`, `single_entry_guard`)

외래 키:

- (`event_id`) → [`events`](ERD-event#events) (`id`)
- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`participant_id`, `event_id`, `user_id`) → [`event_participants`](ERD-event#event_participants) (`id`, `event_id`, `user_id`)

### banners

이벤트 배너와 노출 순서 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/event/V006__create_event_tables.sql#L91)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 배너 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 연결 이벤트 ID |
| `created_by` | `BINARY(16)` | FK | 불가 | — | 등록 관리자 ID |
| `image_key` | `VARCHAR(500)` | — | 불가 | — | 이미지 저장소 경로 |
| `display_order` | `INT` | — | 불가 | — | 서비스 전체 노출 순서 1~5. 최대 5개 보장은 추후 범위 및 중복 제약 함께 적용 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `deleted_at` | `DATETIME(6)` | — | 허용 | — | 논리 삭제 시각 UTC. NULL이면 삭제되지 않은 배너 |

외래 키:

- (`event_id`) → [`events`](ERD-event#events) (`id`)
- (`created_by`) → [`users`](ERD-user#users) (`id`)

[← 사용자](ERD-user) · [ERD 목록](ERD) · [출석 →](ERD-attendance)
