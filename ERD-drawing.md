# 추첨·발표 ERD

정리: Codex · 갱신일: 2026-10-16 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

추첨 실행·후보·결과·확인·공개 버전과 실패 이력에 해당하는 도메인 이미지와 11개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![추첨·발표 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/drawing.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/drawing.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처가 실제 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`draw_runs`](#draw_runs) | 추첨 실행·재시도·소유권·진행 상태 |
| [`draw_candidates`](#draw_candidates) | 이벤트별 추첨 후보와 응모·가중치 스냅샷 |
| [`draw_run_candidates`](#draw_run_candidates) | 추첨 실행별 후보 연결 |
| [`draw_results`](#draw_results) | 추첨 결과·당첨자·경품 배정 |
| [`award_cancellations`](#award_cancellations) | 개별 당첨 취소와 후속 재추첨 연결 |
| [`draw_publications`](#draw_publications) | 공개 명단의 버전·공개 시각 |
| [`draw_failures`](#draw_failures) | 추첨 실행 실패·재시도 근거 |
| [`draw_checks`](#draw_checks) | 추첨 실행 검증 이력 |
| [`draw_result_confirmations`](#draw_result_confirmations) | 재추첨 결과의 관리자 확인 기록 |
| [`draw_publication_results`](#draw_publication_results) | 공개 버전에 포함된 당첨 결과 연결 |
| [`draw_publication_executions`](#draw_publication_executions) | 공개 버전에 포함된 추첨 실행 근거 연결 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`events`](ERD-event#events) → [`draw_runs`](ERD-drawing#draw_runs) | 1:N | (`event_id`) → (`id`) | 필수 |
| [`draw_runs`](ERD-drawing#draw_runs) → [`draw_candidates`](ERD-drawing#draw_candidates) | 1:N | (`draw_run_id`) → (`id`) | 필수 |
| [`event_participants`](ERD-event#event_participants) → [`draw_candidates`](ERD-drawing#draw_candidates) | 1:N | (`participant_id`) → (`id`) | 필수 |
| [`draw_runs`](ERD-drawing#draw_runs) → [`draw_run_candidates`](ERD-drawing#draw_run_candidates) | 1:N | (`draw_run_id`) → (`id`) | 필수 |
| [`draw_candidates`](ERD-drawing#draw_candidates) → [`draw_run_candidates`](ERD-drawing#draw_run_candidates) | 1:N | (`candidate_id`) → (`id`) | 필수 |
| [`draw_runs`](ERD-drawing#draw_runs) → [`draw_results`](ERD-drawing#draw_results) | 1:N | (`draw_run_id`) → (`id`) | 필수 |
| [`event_prizes`](ERD-event#event_prizes) → [`draw_results`](ERD-drawing#draw_results) | 1:N | (`event_prize_id`) → (`id`) | 필수 |
| [`draw_run_candidates`](ERD-drawing#draw_run_candidates) → [`draw_results`](ERD-drawing#draw_results) | 1:1 | (`draw_run_id`, `candidate_id`) → (`draw_run_id`, `candidate_id`) | 선택 — NULL 가능: `candidate_id` |
| [`draw_results`](ERD-drawing#draw_results) → [`award_cancellations`](ERD-drawing#award_cancellations) | 1:1 | (`draw_result_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`award_cancellations`](ERD-drawing#award_cancellations) | 1:N | (`canceled_by`) → (`id`) | 필수 |
| [`draw_runs`](ERD-drawing#draw_runs) → [`award_cancellations`](ERD-drawing#award_cancellations) | 1:N | (`draw_run_id`) → (`id`) | 선택 — NULL 가능: `draw_run_id` |
| [`events`](ERD-event#events) → [`draw_publications`](ERD-drawing#draw_publications) | 1:N | (`event_id`) → (`id`) | 필수 |
| [`draw_runs`](ERD-drawing#draw_runs) → [`draw_publications`](ERD-drawing#draw_publications) | 1:N | (`source_draw_id`, `event_id`) → (`id`, `event_id`) | 필수 |
| [`users`](ERD-user#users) → [`draw_publications`](ERD-drawing#draw_publications) | 1:N | (`confirmed_by`) → (`id`) | 선택 — NULL 가능: `confirmed_by` |
| [`draw_runs`](ERD-drawing#draw_runs) → [`draw_failures`](ERD-drawing#draw_failures) | 1:N | (`draw_run_id`) → (`id`) | 필수 |
| [`draw_runs`](ERD-drawing#draw_runs) → [`draw_checks`](ERD-drawing#draw_checks) | 1:N | (`draw_run_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`draw_checks`](ERD-drawing#draw_checks) | 1:N | (`checked_by`) → (`id`) | 필수 |
| [`draw_runs`](ERD-drawing#draw_runs) → [`draw_result_confirmations`](ERD-drawing#draw_result_confirmations) | 1:1 | (`draw_run_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`draw_result_confirmations`](ERD-drawing#draw_result_confirmations) | 1:N | (`confirmed_by`) → (`id`) | 필수 |
| [`draw_publications`](ERD-drawing#draw_publications) → [`draw_publication_results`](ERD-drawing#draw_publication_results) | 1:N | (`publication_id`, `event_id`) → (`id`, `event_id`) | 필수 |
| [`draw_results`](ERD-drawing#draw_results) → [`draw_publication_results`](ERD-drawing#draw_publication_results) | 1:N | (`draw_result_id`, `draw_run_id`) → (`id`, `draw_run_id`) | 필수 |
| [`draw_runs`](ERD-drawing#draw_runs) → [`draw_publication_results`](ERD-drawing#draw_publication_results) | 1:N | (`draw_run_id`, `event_id`) → (`id`, `event_id`) | 필수 |
| [`draw_result_confirmations`](ERD-drawing#draw_result_confirmations) → [`draw_publication_results`](ERD-drawing#draw_publication_results) | 1:N | (`confirmation_id`, `draw_run_id`) → (`id`, `draw_run_id`) | 선택 — NULL 가능: `confirmation_id` |
| [`draw_publications`](ERD-drawing#draw_publications) → [`draw_publication_executions`](ERD-drawing#draw_publication_executions) | 1:N | (`publication_id`, `event_id`) → (`id`, `event_id`) | 필수 |
| [`draw_runs`](ERD-drawing#draw_runs) → [`draw_publication_executions`](ERD-drawing#draw_publication_executions) | 1:N | (`draw_run_id`, `event_id`) → (`id`, `event_id`) | 필수 |
| [`draw_result_confirmations`](ERD-drawing#draw_result_confirmations) → [`draw_publication_executions`](ERD-drawing#draw_publication_executions) | 1:N | (`confirmation_id`, `draw_run_id`) → (`id`, `draw_run_id`) | 필수 |

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 기존 MySQL 메타데이터를 추출한 커밋 이후 마이그레이션 변경이 없음을 확인했습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V007__create_drawing_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql) · [V016__add_initial_draw_terminal_states.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V016__add_initial_draw_terminal_states.sql) · [V019__add_draw_execution_control.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V019__add_draw_execution_control.sql) · [V022__add_award_cancellation_request_key.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V022__add_award_cancellation_request_key.sql) · [V024__preserve_publication_execution_evidence.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V024__preserve_publication_execution_evidence.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### draw_runs

추첨 실행·재시도·소유권·진행 상태 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 추첨 실행 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 추첨 대상 이벤트 ID |
| `run_number` | `INT` | — | 불가 | — | 이벤트별 추첨 차수. 이벤트별 최초 0, 새 재추첨마다 증가. 실패 재시도는 유지. |
| `draw_type` | `ENUM` | — | 불가 | — | 추첨 종류. INITIAL=최초 추첨, REPLACEMENT=당첨 취소에 따른 재추첨<br>물리 허용값: `INITIAL`, `REPLACEMENT` |
| `status` | `ENUM` | — | 불가 | — | 실행 상태. NO_ENTRIES=응모자 없음, NO_CANDIDATES=전원 제외 정상 종료<br>물리 허용값: `PREPARING`, `READY`, `RUNNING`, `CONFIRMED`, `FAILED`, `NO_ENTRIES`, `NO_CANDIDATES` |
| `algorithm_version` | `VARCHAR(100)` | — | 허용 | — | READY 이후 필수·불변. |
| `rules_snapshot` | `JSON` | — | 허용 | — | READY 이후 필수·불변. 경품·자리·가중치 기준·유지 당첨 결과 ID·대상 자리. |
| `snapshot_fixed_at` | `DATETIME(6)` | — | 허용 | — | UTC. 확정 전 NULL |
| `started_at` | `DATETIME(6)` | — | 허용 | — | UTC. 시작 전 NULL |
| `confirmed_at` | `DATETIME(6)` | — | 허용 | — | UTC. 확정 전 NULL |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 추첨 실행 및 작업 등록 시각 UTC |
| `attempt_id` | `BINARY(16)` | — | 허용 | — | 진행 중 시도와 멱등 실패 기록 ID |
| `lease_until` | `DATETIME(6)` | — | 허용 | — | UTC. 중단 복구용 소유권 만료 시각 |
| `retry_at` | `DATETIME(6)` | — | 허용 | — | UTC. FAILED에서 NULL이면 운영자 대기 |
| `retry_cycle_started_at` | `DATETIME(6)` | — | 허용 | — | UTC. 자동 재시도 구간의 시작 경계 |

고유 제약: (`id`, `event_id`) · (`event_id`, `run_number`)

<details>
<summary>CHECK 제약</summary>

- `chk_draw_attempt`: ``(((`attempt_id` is null) and (`lease_until` is null)) or ((`attempt_id` is not null) and (`lease_until` is not null) and (`retry_cycle_started_at` is not null) and (`status` in (_utf8mb4\'PREPARING\',_utf8mb4\'READY\',_utf8mb4\'RUNNING\'))))``
- `chk_draw_confirmed_time`: ``((`status` <> _utf8mb4\'CONFIRMED\') or (`confirmed_at` is not null))``
- `chk_draw_empty_fixed_input`: ``((`status` not in (_utf8mb4\'NO_ENTRIES\',_utf8mb4\'NO_CANDIDATES\')) or ((`algorithm_version` is not null) and (`rules_snapshot` is not null) and (`snapshot_fixed_at` is not null)))``
- `chk_draw_fixed_input`: ``((`status` not in (_utf8mb4\'READY\',_utf8mb4\'RUNNING\',_utf8mb4\'CONFIRMED\')) or ((`algorithm_version` is not null) and (`rules_snapshot` is not null) and (`snapshot_fixed_at` is not null)))``
- `chk_draw_number`: ``(((`draw_type` = _utf8mb4\'INITIAL\') and (`run_number` = 0)) or ((`draw_type` = _utf8mb4\'REPLACEMENT\') and (`run_number` >= 1)))``
- `chk_draw_retry`: ``((`retry_at` is null) or ((`status` = _utf8mb4\'FAILED\') and (`attempt_id` is null) and (`retry_cycle_started_at` is not null)))``

</details>

`NO_CANDIDATES`는 과거 전원 제외 흐름의 호환 값이며 신규 추첨 제외 정책으로 해석하지 않습니다.

### draw_candidates

이벤트별 추첨 후보와 응모·가중치 스냅샷 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L26)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 최초 추첨 후보 ID. 재추첨에서도 같은 후보 정보를 재사용 |
| `participant_id` | `BINARY(16)` | FK | 불가 | — | 원본 이벤트 응모자 관계 ID |
| `draw_run_id` | `BINARY(16)` | FK | 불가 | — | 최초 후보 정보를 고정한 추첨 실행 ID. 재추첨 참여 실행은 draw_run_candidates에 연결 |
| `ticket_count` | `BIGINT` | — | 불가 | — | 해당 이벤트에서 접수 완료된 응모의 실제 누적 차감 수량. 재추첨은 최초 추첨 당시 값 |
| `weight` | `BIGINT` | — | 불가 | — | 해당 응모자의 추첨 가중치. 현재 선형 가중치 정책의 정수 값. 추가 배율 없음. |
| `entry_snapshot` | `JSON` | — | 불가 | — | 확정 응모 근거 스냅샷. 응모 ID·실제 장수·접수 시각·등급별 사용량·적용 가중치. 재추첨 시 최초 값 유지 |
| `eligibility_snapshot` | `JSON` | — | 불가 | — | 후보 확정 당시 응모 자격과 제외 판단 스냅샷. 명단 확정 당시 자격·제외 판단 및 재추첨이면 최초 후보 ID. |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 후보 스냅샷 생성 시각 UTC |

고유 제약: (`draw_run_id`, `participant_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_candidate_counts`: ``((`ticket_count` >= 0) and (`weight` >= 1))``

</details>

### draw_run_candidates

추첨 실행별 후보 연결 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L42)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `draw_run_id` | `BINARY(16)` | PK·FK | 불가 | — | 후보가 참여한 추첨 실행 ID. 최초 및 재추첨 실행 |
| `candidate_id` | `BINARY(16)` | PK·FK | 불가 | — | 재사용하는 최초 추첨 후보 ID |

### draw_results

추첨 결과·당첨자·경품 배정 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L50)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | SELECTED 결과의 ID가 API의 winId |
| `draw_run_id` | `BINARY(16)` | FK | 불가 | — | 결과를 생성한 추첨 실행 ID |
| `event_prize_id` | `BINARY(16)` | FK | 불가 | — | 선정 또는 미충원된 이벤트 경품 ID |
| `slot_number` | `INT` | — | 불가 | — | 경품별 당첨 자리 번호. 1부터 해당 경품 당첨 인원까지 |
| `result_type` | `ENUM` | — | 불가 | — | 결과 종류. SELECTED=당첨자 선정, UNFILLED=후보 부족으로 미충원<br>물리 허용값: `SELECTED`, `UNFILLED` |
| `candidate_id` | `BINARY(16)` | FK | 허용 | — | 선정된 추첨 대상자 ID. UNFILLED는 NULL |
| `selection_order` | `INT` | — | 허용 | — | 실행 내 실제 당첨 선정 순서. 상위 등수부터 선정하며 UNFILLED는 NULL |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 선정·미충원 결과 기록 시각 UTC |

고유 제약: (`id`, `draw_run_id`) · (`draw_run_id`, `event_prize_id`, `slot_number`) · (`draw_run_id`, `candidate_id`) · (`draw_run_id`, `selection_order`)

<details>
<summary>CHECK 제약</summary>

- `chk_draw_result_shape`: ``(((`result_type` = _utf8mb4\'UNFILLED\') and (`candidate_id` is null) and (`selection_order` is null)) or ((`result_type` = _utf8mb4\'SELECTED\') and (`candidate_id` is not null) and (`selection_order` is not null)))``
- `chk_draw_selection_order`: ``((`selection_order` is null) or (`selection_order` >= 1))``
- `chk_draw_slot`: ``(`slot_number` >= 1)``

</details>

### award_cancellations

개별 당첨 취소와 후속 재추첨 연결 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L72)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 당첨 취소 ID |
| `draw_result_id` | `BINARY(16)` | FK·UQ | 불가 | — | 취소한 SELECTED 추첨 결과 ID |
| `draw_run_id` | `BINARY(16)` | FK | 허용 | — | 취소 저장 시 NULL, 재추첨 등록 시 설정 후 변경·해제 금지. 여러 취소가 같은 실행 참조 가능 |
| `canceled_by` | `BINARY(16)` | FK | 불가 | — | 당첨 취소를 확정한 관리자 ID |
| `reason` | `TEXT` | — | 불가 | — | 당첨 취소 사유 |
| `canceled_at` | `DATETIME(6)` | — | 불가 | — | 당첨 취소 확정 시각 UTC |
| `request_key` | `BINARY(16)` | UQ | 허용 | — | 신규 AD05 요청의 UUID 멱등 키. 과거 이력은 NULL |

고유 제약: (`draw_result_id`) · (`request_key`)

### draw_publications

공개 명단의 버전·공개 시각 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L86)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 공개 명단 버전 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 명단을 공개한 이벤트 ID |
| `source_draw_id` | `BINARY(16)` | FK | 불가 | — | 이번 공개·갱신의 원인이 된 추첨 실행 ID. 명단에는 이전 실행 결과도 포함 가능 |
| `revision` | `INT` | — | 불가 | — | 이벤트별 공개 명단 버전 번호. 최초 1, 갱신마다 증가 |
| `publication_type` | `ENUM` | — | 불가 | — | 공개 종류. INITIAL=최초 자동 공개, UPDATE=관리자 확인 후 명단 갱신<br>물리 허용값: `INITIAL`, `UPDATE` |
| `reason` | `TEXT` | — | 허용 | — | 공개 명단 변경 사유. UPDATE는 필수. 정상 최초 자동 공개는 NULL 가능 |
| `confirmed_by` | `BINARY(16)` | FK | 허용 | — | 공개 전 재추첨 결과 확인 관리자 ID. UPDATE는 필수. 정상 최초 추첨만 NULL 가능. 실행별 확인은 draw_result_confirmations에서 보존 |
| `confirmed_at` | `DATETIME(6)` | — | 허용 | — | 관리자 공개 확인 시각 UTC. UPDATE는 필수. 정상 최초 추첨만 NULL 가능. 실제 공개 시각과 구분 |
| `published_at` | `DATETIME(6)` | — | 불가 | — | 해당 명단 버전을 실제 공개에 반영한 시각 UTC |

고유 제약: (`id`, `event_id`) · (`event_id`, `revision`)

<details>
<summary>CHECK 제약</summary>

- `chk_publication_confirmation_pair`: ``(((`confirmed_by` is null) and (`confirmed_at` is null)) or ((`confirmed_by` is not null) and (`confirmed_at` is not null)))``
- `chk_publication_revision`: ``(`revision` >= 1)``
- `chk_publication_type_revision`: ``(((`publication_type` = _utf8mb4\'INITIAL\') and (`revision` = 1)) or ((`publication_type` = _utf8mb4\'UPDATE\') and (`revision` >= 2)))``
- `chk_publication_update`: ``((`publication_type` <> _utf8mb4\'UPDATE\') or ((`confirmed_by` is not null) and (`confirmed_at` is not null) and (`reason` is not null) and (trim(`reason`) <> _utf8mb4\'\')))``

</details>

### draw_failures

추첨 실행 실패·재시도 근거 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L108)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 같은 실패 기록의 저장 재시도에는 같은 ID 사용 |
| `draw_run_id` | `BINARY(16)` | FK | 불가 | — | 동일 실행의 여러 실패를 연결 |
| `failure_code` | `VARCHAR(50)` | — | 불가 | — | 실패 분류 코드. 원문 예외 메시지나 개인정보를 저장하지 않음 |
| `failed_at` | `DATETIME(6)` | — | 불가 | — | UTC. 기록 저장 시각과 구분 |
| `trace_id` | `VARCHAR(100)` | — | 허용 | — | 선택적인 상세 진단 기록 연결 ID. 발급·검색 시스템 연동 전에는 NULL 가능 |

### draw_checks

추첨 실행 검증 이력 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L118)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 정합성 검증 기록 ID |
| `draw_run_id` | `BINARY(16)` | FK | 불가 | — | 검증한 확정 추첨 실행 ID |
| `checked_by` | `BINARY(16)` | FK | 불가 | — | 검증을 요청한 관리자 ID |
| `passed` | `TINYINT(1)` | — | 불가 | — | 전체 검증 통과 여부. true=통과, false=불통과 |
| `checks_snapshot` | `JSON` | — | 불가 | — | 항목별 정합성 검증 결과 스냅샷. 검증 버전·검증 범위·항목 코드·통과 여부·메시지. |
| `checked_at` | `DATETIME(6)` | — | 불가 | — | 검증 완료·기록 시각 UTC |

### draw_result_confirmations

재추첨 결과의 관리자 확인 기록 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L130)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 재추첨 결과의 관리자 확인 이력 ID. 확정 후 수정·삭제 금지 |
| `draw_run_id` | `BINARY(16)` | FK·UQ | 불가 | — | 관리자가 확인한 REPLACEMENT 실행 ID. 최초 공개 전에도 기록 |
| `confirmed_by` | `BINARY(16)` | FK | 불가 | — | 실제 확인 관리자 ID |
| `confirmed_at` | `DATETIME(6)` | — | 불가 | — | 관리자 확인 시각 UTC. 실행 결과 확정 시각 및 실제 공개 시각과 구분 |

고유 제약: (`draw_run_id`) · (`id`, `draw_run_id`)

### draw_publication_results

공개 버전에 포함된 당첨 결과 연결 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L142)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `publication_id` | `BINARY(16)` | PK·FK | 불가 | — | 실제 공개 명단 버전 ID |
| `draw_result_id` | `BINARY(16)` | PK·FK | 불가 | — | 이 버전에 실제 포함한 SELECTED 결과 ID. 이전 실행 유지 결과와 새 재추첨 결과 모두 포함 |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 공개 버전과 결과 실행의 이벤트 일치를 복합 FK로 보장 |
| `draw_run_id` | `BINARY(16)` | FK | 불가 | — | 포함 결과의 원본 실행 ID. 공개 계기 실행과 다를 수 있음 |
| `confirmation_id` | `BINARY(16)` | FK | 허용 | — | REPLACEMENT 결과의 관리자 확인 이력. INITIAL 결과는 NULL. 유지 재추첨 결과는 기존 확인 재사용 |

### draw_publication_executions

공개 버전에 포함된 추첨 실행 근거 연결 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/drawing/V024__preserve_publication_execution_evidence.sql#L2)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `publication_id` | `BINARY(16)` | PK·FK | 불가 | — | — |
| `draw_run_id` | `BINARY(16)` | PK·FK | 불가 | — | — |
| `event_id` | `BINARY(16)` | FK | 불가 | — | — |
| `confirmation_id` | `BINARY(16)` | FK | 불가 | — | — |

[← 어뷰징 검토](ERD-abuse) · [ERD 목록](ERD) · [알림 →](ERD-notification)
