# 추첨·발표 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

추첨 실행·후보·결과·당첨·발표에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![추첨·발표 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/drawing.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/drawing.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`draw_runs`](#draw_runs) | 추첨 실행과 조건 스냅샷 |
| [`draw_candidates`](#draw_candidates) | 실행별 후보·가중치 스냅샷 |
| [`draw_results`](#draw_results) | 경품별 추첨 결과와 빈 자리 |
| [`current_awards`](#current_awards) | 현재 유효한 당첨 |
| [`award_cancellations`](#award_cancellations) | 당첨 취소와 대체 추첨 연결 |
| [`publications`](#publications) | 추첨 결과 발표 이력 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### draw_runs

추첨 실행과 조건 스냅샷 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L4)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 추첨 실행 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 연결 이벤트 ID |
| `executed_by` | `BINARY(16)` | FK | 허용 | — | 추첨 실행 관리자 ID. 자동 실행은 NULL |
| `previous_draw_id` | `BINARY(16)` | FK | 허용 | — | 직전 추첨 실행 ID |
| `original_draw_id` | `BINARY(16)` | FK | 허용 | — | 최초 추첨 실행 ID. 재추첨이면 최초 실행 참조 |
| `run_number` | `INT` | — | 불가 | — | 추첨 실행 차수. 최초 0, 재추첨부터 1씩 증가 |
| `idempotency_key` | `VARCHAR(100)` | UQ | 불가 | — | 동일 요청 중복 처리 방지 키 |
| `execution_type` | `ENUM` | — | 불가 | — | AUTO=자동 / MANUAL=관리자 수동<br>허용값: `AUTO`, `MANUAL` |
| `status` | `ENUM` | — | 불가 | — | PREPARING=입력 준비 / READY=입력 확정 / RUNNING=실행 중 / CONFIRMED=결과 확정 / FAILED=실패<br>허용값: `PREPARING`, `READY`, `RUNNING`, `CONFIRMED`, `FAILED` |
| `reason` | `TEXT` | — | 허용 | — | 새 재추첨의 업무상 사유. 시스템 실행 오류와 구분, 재추첨은 필수 |
| `algorithm_version` | `VARCHAR(100)` | — | 허용 | — | 추첨 알고리즘 버전 |
| `rules_snapshot` | `JSON` | — | 허용 | — | 가중치·선정 순서·경품 자리·유지 당첨자·경품별 인원 등 실행 조건 |
| `snapshot_fixed_at` | `DATETIME(6)` | — | 허용 | — | READY 진입 시 후보·조건 스냅샷 확정 시각 UTC. 동일 실행 재시도에서 불변 |
| `started_at` | `DATETIME(6)` | — | 허용 | — | 실행 시작 시각 UTC |
| `confirmed_at` | `DATETIME(6)` | — | 허용 | — | 추첨 결과 확정 시각 UTC |
| `failure_count` | `INT` | — | 불가 | `0` | 동일 추첨 실행의 실패 횟수 |
| `last_failure_code` | `VARCHAR(50)` | — | 허용 | — | 마지막 실행 실패 코드. 성공 후에도 이전 실패 요약 유지 |
| `last_failure_reason` | `TEXT` | — | 허용 | — | 마지막 실행 실패 사유. 성공 후에도 이전 실패 요약 유지 |
| `last_failed_at` | `DATETIME(6)` | — | 허용 | — | 마지막 실행 실패 시각 UTC. 성공 후에도 이전 실패 요약 유지 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`event_id`, `run_number`) · (`idempotency_key`)

외래 키:

- (`event_id`) → [`events`](ERD-event#events) (`id`)
- (`executed_by`) → [`users`](ERD-user#users) (`id`)
- (`previous_draw_id`) → [`draw_runs`](ERD-drawing#draw_runs) (`id`)
- (`original_draw_id`) → [`draw_runs`](ERD-drawing#draw_runs) (`id`)

### draw_candidates

실행별 후보·가중치 스냅샷 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L34)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 추첨 후보 ID |
| `draw_run_id` | `BINARY(16)` | FK | 불가 | — | 추첨 실행 ID |
| `participant_id` | `BINARY(16)` | FK | 불가 | — | 이벤트 응모자 ID |
| `ticket_count` | `BIGINT` | — | 불가 | — | 차감 응모권 수. NO_TICKET 이벤트는 0 |
| `weight` | `DECIMAL(30,10)` | — | 불가 | — | 적용 가중치. NO_TICKET 이벤트는 1 |
| `entry_snapshot` | `JSON` | — | 불가 | — | 응모 기록 스냅샷. 응모 ID·차감량·접수 시각 등 |
| `eligibility_snapshot` | `JSON` | — | 불가 | — | 당시 추첨 자격과 검토 결과 스냅샷 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`draw_run_id`, `participant_id`)

외래 키:

- (`draw_run_id`) → [`draw_runs`](ERD-drawing#draw_runs) (`id`)
- (`participant_id`) → [`event_participants`](ERD-event#event_participants) (`id`)

### draw_results

경품별 추첨 결과와 빈 자리 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L49)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 추첨 결과 ID |
| `draw_run_id` | `BINARY(16)` | FK | 불가 | — | 추첨 실행 ID |
| `event_prize_id` | `BINARY(16)` | FK | 불가 | — | 이벤트 경품 ID |
| `candidate_id` | `BINARY(16)` | FK | 허용 | — | 선정 후보 ID. 미선정 자리는 NULL |
| `slot_number` | `INT` | — | 불가 | — | 경품별 당첨 자리 번호. 1부터 winner_count까지 |
| `selection_order` | `INT` | — | 허용 | — | 실제 당첨 선정 순서. 미선정은 NULL |
| `result_type` | `ENUM` | — | 불가 | — | SELECTED=당첨자 / UNFILLED=빈 자리. 빈 자리도 행으로 기록<br>허용값: `SELECTED`, `UNFILLED` |
| `publication_status` | `ENUM` | — | 허용 | — | SELECTED만 PENDING/PUBLISHED/EXCLUDED. EXCLUDED=선정 후 현재 유효 당첨에서 제외. UNFILLED는 NULL<br>허용값: `PENDING`, `PUBLISHED`, `EXCLUDED` |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`draw_run_id`, `event_prize_id`, `slot_number`) · (`draw_run_id`, `candidate_id`) · (`draw_run_id`, `selection_order`)

외래 키:

- (`draw_run_id`) → [`draw_runs`](ERD-drawing#draw_runs) (`id`)
- (`event_prize_id`) → [`event_prizes`](ERD-event#event_prizes) (`id`)
- (`candidate_id`) → [`draw_candidates`](ERD-drawing#draw_candidates) (`id`)

### current_awards

현재 유효한 당첨 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L69)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 현재 당첨 배정 ID |
| `event_id` | `BINARY(16)` | FK | 불가 | — | 연결 이벤트 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `event_prize_id` | `BINARY(16)` | FK | 불가 | — | 이벤트 경품 ID |
| `draw_result_id` | `BINARY(16)` | FK, UQ | 불가 | — | 추첨 결과 ID |
| `slot_number` | `INT` | — | 불가 | — | 경품별 당첨 자리 번호 |
| `assigned_at` | `DATETIME(6)` | — | 불가 | — | 공개 명단 반영 시각 UTC |

고유 제약: (`event_id`, `user_id`) · (`event_prize_id`, `slot_number`) · (`draw_result_id`)

외래 키:

- (`event_id`) → [`events`](ERD-event#events) (`id`)
- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`event_prize_id`) → [`event_prizes`](ERD-event#event_prizes) (`id`)
- (`draw_result_id`) → [`draw_results`](ERD-drawing#draw_results) (`id`)

### award_cancellations

당첨 취소와 대체 추첨 연결 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L87)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 당첨 취소 ID |
| `draw_result_id` | `BINARY(16)` | FK, UQ | 불가 | — | 추첨 결과 ID |
| `canceled_by` | `BINARY(16)` | FK | 불가 | — | 당첨 취소 관리자 ID |
| `replacement_draw_id` | `BINARY(16)` | FK, UQ | 불가 | — | 취소 자리의 대체 재추첨 실행 ID |
| `reason` | `TEXT` | — | 불가 | — | 처리 사유 |
| `canceled_at` | `DATETIME(6)` | — | 불가 | — | 취소 시각 UTC. 원본 메모: created_at으로 수정 가능 |

고유 제약: (`draw_result_id`) · (`replacement_draw_id`)

외래 키:

- (`draw_result_id`) → [`draw_results`](ERD-drawing#draw_results) (`id`)
- (`canceled_by`) → [`users`](ERD-user#users) (`id`)
- (`replacement_draw_id`) → [`draw_runs`](ERD-drawing#draw_runs) (`id`)

### publications

추첨 결과 발표 이력 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/drawing/V007__create_drawing_tables.sql#L102)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 결과 발표 ID |
| `event_id` | `BINARY(16)` | FK, UQ | 불가 | — | 연결 이벤트 ID |
| `draw_run_id` | `BINARY(16)` | FK | 불가 | — | 최초 공개의 추첨 실행 ID. 재추첨 일부 교체는 current_awards의 각 결과 출처로 조회 |
| `published_by` | `BINARY(16)` | FK | 허용 | — | 최초 공개 처리자 ID. 시스템 자동 발표는 NULL |
| `revision` | `INT` | — | 불가 | `1` | 공개 명단 버전. 최초 1, 관리자 확인 후 변경할 때 증가 |
| `updated_by` | `BINARY(16)` | FK | 허용 | — | 마지막 명단 갱신 관리자 ID |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 마지막 공개 명단 반영 시각 UTC. 최초 공개 시 published_at과 동일 |
| `published_at` | `DATETIME(6)` | — | 불가 | — | 결과 발표 시각 UTC |

고유 제약: (`event_id`)

외래 키:

- (`event_id`) → [`events`](ERD-event#events) (`id`)
- (`draw_run_id`) → [`draw_runs`](ERD-drawing#draw_runs) (`id`)
- (`published_by`) → [`users`](ERD-user#users) (`id`)
- (`updated_by`) → [`users`](ERD-user#users) (`id`)

[← 어뷰징 검토](ERD-abuse) · [ERD 목록](ERD) · [알림 →](ERD-notification)
