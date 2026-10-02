# 응모권 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

지갑·원장·배분·반환·회수에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![응모권 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/ticket.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/ticket.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`ticket_wallets`](#ticket_wallets) | 사용자별 만료월 지갑과 잔액 |
| [`ticket_ledger`](#ticket_ledger) | 응모권 거래 원장 |
| [`ticket_ledger_allocations`](#ticket_ledger_allocations) | 거래별 응모권 지급 출처와 배분 수량 |
| [`ticket_refund_jobs`](#ticket_refund_jobs) | 응모권 반환 작업과 재시도 상태 |
| [`ticket_recovery_targets`](#ticket_recovery_targets) | 부정 획득분 회수 결정과 근거 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/ticket/V008__create_ticket_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### ticket_wallets

사용자별 만료월 지갑과 잔액 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/ticket/V008__create_ticket_tables.sql#L7)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 응모권 지갑 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `expiry_month` | `DATE` | — | 불가 | — | 사용 가능한 마지막 KST 월의 1일. 지급월이 아니라 만료 묶음 구분값 |
| `valid_from` | `DATETIME(6)` | — | 불가 | — | 지갑 사용 가능 시작 시각 UTC. 반환분도 반환 즉시 사용 가능, 다음 달까지 잠금 금지 |
| `expires_at` | `DATETIME(6)` | — | 불가 | — | 만료일별 지갑의 공통 만료 시각 UTC. KST 만료 경계를 변환해 저장 |
| `balance` | `BIGINT` | — | 불가 | `0` | 현재 잔액. 0 이상 |
| `status` | `ENUM` | — | 불가 | — | ACTIVE=활성 / EXPIRED=만료<br>허용값: `ACTIVE`, `EXPIRED` |
| `version` | `BIGINT` | — | 불가 | `0` | 동시 변경 검증용 버전 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |

고유 제약: (`user_id`, `expiry_month`) · (`id`, `user_id`)

외래 키:

- (`user_id`) → [`users`](ERD-user#users) (`id`)

### ticket_ledger

응모권 거래 원장 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/ticket/V008__create_ticket_tables.sql#L25)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 응모권 원장 ID |
| `wallet_id` | `BINARY(16)` | FK | 불가 | — | 응모권 지갑 ID |
| `actor_id` | `BINARY(16)` | FK | 허용 | — | 처리자 사용자 ID. 시스템 처리이면 NULL |
| `event_entry_id` | `BINARY(16)` | FK | 허용 | — | 관련 개별 응모 ID |
| `mission_reward_claim_id` | `BINARY(16)` | FK | 허용 | — | 미션 보상 지급 ID |
| `attendance_reward_claim_id` | `BINARY(16)` | FK | 허용 | — | 출석 보상 지급 ID |
| `game_reward_claim_id` | `BINARY(16)` | FK | 허용 | — | 게임 보상 지급 ID |
| `recovery_target_id` | `BINARY(16)` | FK | 허용 | — | REVOKE에서 필수인 회수 결정 근거 ID. 같은 결정의 여러 입금·만료 지갑별 회수를 허용하므로 UNIQUE를 걸지 않음 |
| `expires_at` | `DATETIME(6)` | — | 허용 | — | GRANT 및 REFUND 입금의 만료 시각 UTC. 그 외 NULL. 같은 지갑의 만료와 일치 |
| `refund_of_id` | `BINARY(16)` | FK, UQ | 허용 | — | REFUND에서 필수인 원본 SPEND ID. 다른 유형은 NULL. 원본 차감 한 건은 전액 반환 원장 한 행으로 기록 |
| `related_ledger_id` | `BINARY(16)` | FK | 허용 | — | 회수 또는 정정 대상 원본 지급·거래 ID |
| `transaction_type` | `ENUM` | — | 불가 | — | 응모권 거래 유형<br>허용값: `GRANT`, `SPEND`, `REFUND`, `EXPIRE`, `REVOKE`, `CORRECTION` |
| `quantity` | `BIGINT` | — | 불가 | — | 증가는 양수, 감소는 음수. 0 금지 |
| `idempotency_key` | `VARCHAR(160)` | UQ | 불가 | — | 서버가 생성하는 원장 행별 고정 키. 거래 유형·업무 건 ID·지갑 또는 원본 거래 ID를 포함. 한 API 요청의 여러 원장 행은 서로 다른 키, 같은 거래 재시도는 같은 키 |
| `reason` | `TEXT` | — | 불가 | — | 처리 사유 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `balance_after` | `BIGINT` | — | 불가 | — | 이번 거래 직후 지갑 잔액. 0 이상 |
| `wallet_version` | `BIGINT` | — | 불가 | — | 원장 기록 시점 지갑 version. 행당 지갑 UPDATE 한 번 |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 지갑 소유 사용자 ID. wallet_id·user_id 복합 FK로 일치 검증 |

고유 제약: (`idempotency_key`) · (`refund_of_id`) · (`wallet_id`, `wallet_version`)

외래 키:

- (`actor_id`) → [`users`](ERD-user#users) (`id`)
- (`event_entry_id`) → [`event_entries`](ERD-event#event_entries) (`id`)
- (`mission_reward_claim_id`) → [`mission_reward_claims`](ERD-mission#mission_reward_claims) (`id`)
- (`attendance_reward_claim_id`) → [`attendance_reward_claims`](ERD-attendance#attendance_reward_claims) (`id`)
- (`game_reward_claim_id`) → [`game_reward_claims`](ERD-game#game_reward_claims) (`id`)
- (`recovery_target_id`) → [`ticket_recovery_targets`](ERD-ticket#ticket_recovery_targets) (`id`)
- (`refund_of_id`) → [`ticket_ledger`](ERD-ticket#ticket_ledger) (`id`)
- (`related_ledger_id`) → [`ticket_ledger`](ERD-ticket#ticket_ledger) (`id`)
- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`wallet_id`, `user_id`) → [`ticket_wallets`](ERD-ticket#ticket_wallets) (`id`, `user_id`)

### ticket_ledger_allocations

거래별 응모권 지급 출처와 배분 수량 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/ticket/V008__create_ticket_tables.sql#L66)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 원장 배분 ID |
| `ledger_id` | `BINARY(16)` | FK | 불가 | — | 이번 사용·반환·만료·회수 거래 ID |
| `source_credit_ledger_id` | `BINARY(16)` | FK | 불가 | — | 수량 변동 대상 입금 GRANT 또는 REFUND 원장 ID |
| `original_grant_id` | `BINARY(16)` | FK | 불가 | — | 추적되는 최초 GRANT ID. 반환 재사용 후에도 유지 |
| `quantity` | `BIGINT` | — | 불가 | — | 출처별 수량 변동. 입금 잔여 계산 시 사용·만료·회수는 음수, 반환 입금은 양수 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`ledger_id`, `source_credit_ledger_id`, `original_grant_id`)

외래 키:

- (`ledger_id`) → [`ticket_ledger`](ERD-ticket#ticket_ledger) (`id`)
- (`source_credit_ledger_id`) → [`ticket_ledger`](ERD-ticket#ticket_ledger) (`id`)
- (`original_grant_id`) → [`ticket_ledger`](ERD-ticket#ticket_ledger) (`id`)

### ticket_refund_jobs

응모권 반환 작업과 재시도 상태 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/ticket/V008__create_ticket_tables.sql#L80)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 응모권 반환 작업 ID |
| `spend_ledger_id` | `BINARY(16)` | FK, UQ | 불가 | — | 반환 대상 차감 원장 ID |
| `reason_type` | `ENUM` | — | 불가 | — | EVENT_CANCELED=이벤트 취소 / PARTICIPANT_EXCLUDED=추첨 대상 제외<br>허용값: `EVENT_CANCELED`, `PARTICIPANT_EXCLUDED` |
| `reason` | `TEXT` | — | 불가 | — | 처리 사유 |
| `status` | `ENUM` | — | 불가 | — | PENDING=대기 / PROCESSING=처리 중 / COMPLETED=완료 / FAILED=실패<br>허용값: `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `target_expires_at` | `DATETIME(6)` | — | 허용 | — | 실제 반환 성공 KST 월의 다다음 달 1일 00시를 UTC로 변환. 실패 후 다음 달 성공 시 재계산하며 완료된 반환의 재요청은 기존 값 유지 |
| `attempt_count` | `INT` | — | 불가 | `0` | 작업 실행 시도 횟수 |
| `last_error` | `TEXT` | — | 허용 | — | 마지막 작업 오류 내용 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 반환 요청·행 생성 시각 UTC |
| `completed_at` | `DATETIME(6)` | — | 허용 | — | 완료 시각 UTC |

고유 제약: (`spend_ledger_id`)

외래 키:

- (`spend_ledger_id`) → [`ticket_ledger`](ERD-ticket#ticket_ledger) (`id`)

### ticket_recovery_targets

부정 획득분 회수 결정과 근거 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/ticket/V008__create_ticket_tables.sql#L96)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 지급 건별 회수 결정 ID |
| `abuse_case_id` | `BINARY(16)` | FK | 불가 | — | 관리자 부정 확인 검토 건 ID |
| `original_grant_id` | `BINARY(16)` | FK | 불가 | — | 최초 지급 GRANT ID |
| `target_quantity` | `BIGINT` | — | 불가 | — | 회수 대상으로 결정한 수량. 실제 회수량과 다름 |
| `decided_by` | `BINARY(16)` | FK | 불가 | — | 회수 결정 관리자 ID |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 관리자 회수 결정·행 생성 시각 UTC |
| `reason` | `TEXT` | — | 불가 | — | 회수 결정 사유 |
| `status` | `ENUM` | — | 불가 | — | ACTIVE=유효 결정 / SUPERSEDED=후속 결정으로 대체<br>허용값: `ACTIVE`, `SUPERSEDED` |
| `supersedes_target_id` | `BINARY(16)` | FK | 허용 | — | 변경 전 회수 결정 ID. 기존 결정과 실제 원장은 보존 |
| `active_guard` | `BINARY(16)` | — | 허용 | — | MySQL STORED 생성 컬럼. ACTIVE일 때 original_grant_id, 그 외 NULL. 앱에서 직접 입력 금지<br>DB 생성 컬럼: `STORED` |

고유 제약: (`abuse_case_id`, `active_guard`)

외래 키:

- (`abuse_case_id`) → [`abuse_cases`](ERD-abuse#abuse_cases) (`id`)
- (`original_grant_id`) → [`ticket_ledger`](ERD-ticket#ticket_ledger) (`id`)
- (`decided_by`) → [`users`](ERD-user#users) (`id`)
- (`supersedes_target_id`) → [`ticket_recovery_targets`](ERD-ticket#ticket_recovery_targets) (`id`)

[← 보상 정책](ERD-reward) · [ERD 목록](ERD) · [어뷰징 검토 →](ERD-abuse)
