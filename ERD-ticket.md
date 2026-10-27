# 응모권 ERD

정리: Codex · 갱신일: 2026-10-27 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

응모권 한 장의 현재 상태와 처리 이력에 해당하는 도메인 이미지와 2개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![응모권 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/ticket.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/ticket.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처는 과거 배치 자료이며 아래 후속 변경을 포함한 현재 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`tickets`](#tickets) | 응모권 한 장의 등급·상태·사용 가능 기간·지급 출처 |
| [`ticket_histories`](#ticket_histories) | 응모권 지급·사용·반환·만료·정정 이력 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`users`](ERD-user#users) → [`tickets`](ERD-ticket#tickets) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`attendance_reward_claims`](ERD-attendance#attendance_reward_claims) → [`tickets`](ERD-ticket#tickets) | 1:N | (`attendance_reward_claim_id`, `user_id`) → (`id`, `user_id`) | 선택 — NULL 가능: `attendance_reward_claim_id` |
| [`mission_reward_claims`](ERD-mission#mission_reward_claims) → [`tickets`](ERD-ticket#tickets) | 1:1 | (`mission_reward_claim_id`, `user_id`) → (`id`, `user_id`) | 선택 — NULL 가능: `mission_reward_claim_id` |
| [`game_reward_claims`](ERD-game#game_reward_claims) → [`tickets`](ERD-ticket#tickets) | 1:1 | (`game_reward_claim_id`, `user_id`) → (`id`, `user_id`) | 선택 — NULL 가능: `game_reward_claim_id` |
| [`tickets`](ERD-ticket#tickets) → [`ticket_histories`](ERD-ticket#ticket_histories) | 1:N | (`ticket_id`) → (`id`) | 필수 |
| [`event_entries`](ERD-event#event_entries) → [`ticket_histories`](ERD-ticket#ticket_histories) | 1:N | (`event_entry_id`) → (`id`) | 선택 — NULL 가능: `event_entry_id` |
| [`ticket_histories`](ERD-ticket#ticket_histories) → [`ticket_histories`](ERD-ticket#ticket_histories) | 1:1 | (`original_use_history_id`, `ticket_id`) → (`id`, `ticket_id`) | 선택 — NULL 가능: `original_use_history_id` |
| [`ticket_histories`](ERD-ticket#ticket_histories) → [`ticket_histories`](ERD-ticket#ticket_histories) | 1:N | (`corrected_history_id`, `ticket_id`) → (`id`, `ticket_id`) | 선택 — NULL 가능: `corrected_history_id` |

## 후속 마이그레이션 반영 — 2026-10-27

- V029: `tickets.grade`에 `PLATINUM`을 추가합니다. 등급은 최초 지급 후 유지하며 장당 가중치는 1·3·5·10입니다.
- V033: `ticket_histories`에 `ix_ticket_histories_created(created_at,id)`, `ix_ticket_histories_op_created(operation_type,created_at,id)`를 추가합니다.

[V029__add_platinum_ticket_grade.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/ticket/V029__add_platinum_ticket_grade.sql) · [V033__add_ticket_history_admin_list_indexes.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/ticket/V033__add_ticket_history_admin_list_indexes.sql)

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 과거 MySQL 메타데이터에 후속 마이그레이션 변경을 아래와 같이 보완했습니다. 이번에는 DB 메타데이터를 다시 추출하지 않았습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V008__create_ticket_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/ticket/V008__create_ticket_tables.sql) · [V018__add_ticket_usable_lookup_index.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/ticket/V018__add_ticket_usable_lookup_index.sql) · [V023__add_ticket_expiry_scan_index.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/ticket/V023__add_ticket_expiry_scan_index.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### tickets

응모권 한 장의 등급·상태·사용 가능 기간·지급 출처 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/ticket/V008__create_ticket_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 응모권 한 장 ID. 반환과 재사용 후에도 유지 |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 소유 사용자 ID. 최초 확정 후 변경 금지 |
| `attendance_reward_claim_id` | `BINARY(16)` | FK | 허용 | — | 최초 출석 지급 근거 ID. 다른 보상 종류이면 NULL. 같은 청구로 여러 장 지급 가능. 확정 후 변경 금지 |
| `mission_reward_claim_id` | `BINARY(16)` | FK·UQ | 허용 | — | 최초 미션 지급 근거 ID. 다른 보상 종류이면 NULL. 청구당 티켓 1장. 확정 후 변경 금지 |
| `game_reward_claim_id` | `BINARY(16)` | FK·UQ | 허용 | — | 최초 게임 지급 근거 ID. 다른 보상 종류이면 NULL. 청구당 티켓 1장. 확정 후 변경 금지 |
| `grade` | `ENUM` | — | 불가 | — | 최초 지급 등급. 출석 BRONZE 고정, 게임·미션은 최초 확정한 무작위 등급. 이후 불변. 기존 무등급 응모권은 없다고 가정하며 있다면 일괄 BRONZE로 전환<br>물리 허용값: `BRONZE`, `SILVER`, `GOLD`, `PLATINUM` |
| `status` | `ENUM` | — | 불가 | — | 현재 상태. 최초 사용 가능 / 반환 후 사용 가능 / 사용됨 / 만료 처리됨<br>물리 허용값: `AVAILABLE`, `RETURNED`, `SPENT`, `EXPIRED` |
| `expires_at` | `DATETIME(6)` | — | 불가 | — | 현재 만료 시각 UTC. 반환 성공 시 갱신 |
| `version` | `BIGINT` | — | 불가 | `1` | 현재 변경 순번. 최초 지급 1, 변경마다 1 증가. 마지막 이력 버전과 일치 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 최초 지급 시각 UTC. 변경 금지 |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 최근 업무 처리 시각 UTC. 현재값 갱신과 함께 반영 |

고유 제약: (`mission_reward_claim_id`) · (`game_reward_claim_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_ticket_attendance_bronze`: ``((`attendance_reward_claim_id` is null) or (`grade` = _utf8mb4\'BRONZE\'))``
- `chk_ticket_source`: ``((((`attendance_reward_claim_id` is not null) + (`mission_reward_claim_id` is not null)) + (`game_reward_claim_id` is not null)) = 1)``
- `chk_ticket_times`: ``(`updated_at` >= `created_at`)``
- `chk_ticket_version`: ``(`version` >= 1)``

</details>

### ticket_histories

응모권 지급·사용·반환·만료·정정 이력 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/ticket/V008__create_ticket_tables.sql#L30)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 응모권 한 장의 처리 이력 ID. 확정 후 수정·삭제 없이 보존 |
| `ticket_id` | `BINARY(16)` | FK | 불가 | — | 처리 대상 응모권 ID. 한 티켓에 여러 버전의 이력이 누적됨 |
| `original_use_history_id` | `BINARY(16)` | FK·UQ | 허용 | — | REFUND의 원본 USE 이력 ID. 동일 사용 이력은 한 번만 반환. 다른 유형 NULL |
| `corrected_history_id` | `BINARY(16)` | FK | 허용 | — | CORRECTION의 정정 대상 이력 ID. 같은 티켓의 과거 기록. 다른 유형 NULL. 원본 수정 없이 새 이력 추가 |
| `event_entry_id` | `BINARY(16)` | FK | 허용 | — | USE 개별 응모 ID. 한 응모에 여러 티켓 사용 가능. 다른 처리 NULL |
| `operation_type` | `ENUM` | — | 불가 | — | 지급 / 사용 / 반환 / 만료 / 정정. 반환·정정은 해당 원본 이력에 연결<br>물리 허용값: `GRANT`, `USE`, `REFUND`, `EXPIRE`, `CORRECTION` |
| `ticket_version` | `BIGINT` | — | 불가 | — | 처리 후 티켓 버전. 최초 GRANT 1, 이후 1씩 증가하는 이력 순서 |
| `status` | `ENUM` | — | 불가 | — | 처리 결과 상태. 해당 버전 처리 완료 당시 값이며 이후 변경하지 않음<br>물리 허용값: `AVAILABLE`, `RETURNED`, `SPENT`, `EXPIRED` |
| `expires_at` | `DATETIME(6)` | — | 불가 | — | 처리 결과 만료 시각 UTC. 해당 버전 완료 당시 값이며 이후 변경하지 않음 |
| `reason` | `TEXT` | — | 불가 | — | 처리 사유. 원문 예외·개인정보·비밀값 저장 금지 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 실제 처리 시각 UTC. 반환 만료 계산의 기준 |

고유 제약: (`id`, `ticket_id`) · (`original_use_history_id`) · (`ticket_id`, `ticket_version`) · (`event_entry_id`, `ticket_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_history_correction_source`: ``(((`operation_type` = _utf8mb4\'CORRECTION\') and (`corrected_history_id` is not null)) or ((`operation_type` <> _utf8mb4\'CORRECTION\') and (`corrected_history_id` is null)))``
- `chk_history_entry`: ``(((`operation_type` = _utf8mb4\'USE\') and (`event_entry_id` is not null)) or ((`operation_type` <> _utf8mb4\'USE\') and (`event_entry_id` is null)))``
- `chk_history_no_self_correction`: ``((`corrected_history_id` is null) or (`corrected_history_id` <> `id`))``
- `chk_history_no_self_refund`: ``((`original_use_history_id` is null) or (`original_use_history_id` <> `id`))``
- `chk_history_refund_source`: ``(((`operation_type` = _utf8mb4\'REFUND\') and (`original_use_history_id` is not null)) or ((`operation_type` <> _utf8mb4\'REFUND\') and (`original_use_history_id` is null)))``
- `chk_history_state`: ``(((`operation_type` = _utf8mb4\'GRANT\') and (`status` = _utf8mb4\'AVAILABLE\')) or ((`operation_type` = _utf8mb4\'USE\') and (`status` = _utf8mb4\'SPENT\')) or ((`operation_type` = _utf8mb4\'REFUND\') and (`status` = _utf8mb4\'RETURNED\')) or ((`operation_type` = _utf8mb4\'EXPIRE\') and (`status` = _utf8mb4\'EXPIRED\')) or (`operation_type` = _utf8mb4\'CORRECTION\'))``
- `chk_history_version`: ``(((`operation_type` = _utf8mb4\'GRANT\') and (`ticket_version` = 1)) or ((`operation_type` <> _utf8mb4\'GRANT\') and (`ticket_version` >= 2)))``

</details>

`original_use_history_id`는 USE 원본의 반환 연결(최대 1건), `corrected_history_id`는 정정 대상 연결(여러 건 가능)입니다. 둘 다 `ticket_id`를 포함한 복합 FK로 같은 티켓의 이력만 참조합니다.

[← 보상 정책](ERD-reward) · [ERD 목록](ERD) · [어뷰징 검토 →](ERD-abuse)
