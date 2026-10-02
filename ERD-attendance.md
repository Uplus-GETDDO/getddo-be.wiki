# 출석 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

일일·연속 출석과 보상 기록에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![출석 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/attendance.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/attendance.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`attendances`](#attendances) | 사용자별 일일 출석 기록 |
| [`attendance_streaks`](#attendance_streaks) | 사용자별 월간 연속 출석 상태 |
| [`attendance_streak_policy_sets`](#attendance_streak_policy_sets) | 적용월별 연속 출석 정책 묶음 |
| [`attendance_streak_policies`](#attendance_streak_policies) | 연속 출석 단계와 보상 수량 |
| [`attendance_reward_claims`](#attendance_reward_claims) | 출석 보상 지급 기록 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### attendances

사용자별 일일 출석 기록 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L7)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 출석 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID. 가상 사용자도 고정 ID 사용 |
| `attendance_date` | `DATE` | — | 불가 | — | 출석 기준 날짜 KST |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`user_id`, `attendance_date`)

외래 키:

- (`user_id`) → [`users`](ERD-user#users) (`id`)

### attendance_streaks

사용자별 월간 연속 출석 상태 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L17)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 월별 연속 출석 상태 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `policy_set_id` | `BINARY(16)` | FK | 불가 | — | 해당 월에 적용한 연속 출석 정책 묶음 ID |
| `streak_month` | `DATE` | — | 불가 | — | KST 기준 출석 기준월의 1일 |
| `consecutive_days` | `INT` | — | 불가 | — | 마지막 출석일까지 이어진 연속 출석 일수 |
| `last_attendance_date` | `DATE` | — | 불가 | — | 마지막 출석 인정 날짜 KST |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 연속 출석 상태 갱신 시각 UTC |

고유 제약: (`user_id`, `streak_month`)

외래 키:

- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`policy_set_id`) → [`attendance_streak_policy_sets`](ERD-attendance#attendance_streak_policy_sets) (`id`)

### attendance_streak_policy_sets

적용월별 연속 출석 정책 묶음 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L33)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 연속 출석 정책 묶음 ID |
| `created_by` | `BINARY(16)` | FK | 불가 | — | 등록 관리자 ID |
| `effective_month` | `DATE` | UQ | 불가 | — | 적용 시작월의 1일 KST. 다음 정책 시작 전까지 유지 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`effective_month`)

외래 키:

- (`created_by`) → [`users`](ERD-user#users) (`id`)

### attendance_streak_policies

연속 출석 단계와 보상 수량 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L43)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 연속 출석 단계 정책 ID |
| `policy_set_id` | `BINARY(16)` | FK | 불가 | — | 소속 정책 묶음 ID. 적용월과 등록자는 묶음에서 관리 |
| `milestone_days` | `INT` | — | 불가 | — | 연속 출석 기준 일수 1~28. 단계 수 고정 아님 |
| `reward_ticket_count` | `INT` | — | 불가 | — | 단계 달성 시 지급 수량 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`policy_set_id`, `milestone_days`)

외래 키:

- (`policy_set_id`) → [`attendance_streak_policy_sets`](ERD-attendance#attendance_streak_policy_sets) (`id`)

### attendance_reward_claims

출석 보상 지급 기록 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L56)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 출석 보상 지급 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 보상 대상 사용자 ID |
| `attendance_id` | `BINARY(16)` | FK | 불가 | — | 보상 근거 출석 기록 ID |
| `reward_type` | `ENUM` | — | 불가 | — | DAILY=기본 / STREAK=연속 출석<br>허용값: `DAILY`, `STREAK` |
| `reward_policy_id` | `BINARY(16)` | FK | 허용 | — | DAILY일 때 필수. STREAK는 NULL |
| `attendance_streak_policy_id` | `BINARY(16)` | FK | 허용 | — | STREAK일 때 필수. DAILY는 NULL |
| `reward_date` | `DATE` | — | 불가 | — | 보상 기준 날짜 KST |
| `milestone_days` | `INT` | — | 허용 | — | 연속 출석 달성 단계 일수. 기본 출석은 NULL |
| `source_key` | `VARCHAR(160)` | — | 불가 | — | 기본: 날짜, 연속: KST 기준월과 단계. 사용자별 중복 방지 키 |
| `ticket_count` | `INT` | — | 불가 | — | 실제 지급 수량 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`user_id`, `reward_type`, `source_key`)

외래 키:

- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`attendance_id`) → [`attendances`](ERD-attendance#attendances) (`id`)
- (`reward_policy_id`) → [`reward_policies`](ERD-reward#reward_policies) (`id`)
- (`attendance_streak_policy_id`) → [`attendance_streak_policies`](ERD-attendance#attendance_streak_policies) (`id`)

[← 이벤트·응모](ERD-event) · [ERD 목록](ERD) · [미션 →](ERD-mission)
