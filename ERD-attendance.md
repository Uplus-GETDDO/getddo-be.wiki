# 출석 ERD

정리: Codex · 갱신일: 2026-10-16 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

일일·연속 출석과 보상 청구에 해당하는 도메인 이미지와 5개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![출석 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/attendance.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/attendance.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처가 실제 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`attendance_streak_policy_sets`](#attendance_streak_policy_sets) | 연속 출석 정책 묶음과 적용 기간 |
| [`attendance_streak_policies`](#attendance_streak_policies) | 연속 출석 단계별 보상 조건 |
| [`attendances`](#attendances) | 사용자별 일일 출석 기록 |
| [`attendance_streaks`](#attendance_streaks) | 사용자별 연속 출석 진행 상태 |
| [`attendance_reward_claims`](#attendance_reward_claims) | 출석 보상 청구와 지급 근거 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`users`](ERD-user#users) → [`attendance_streak_policy_sets`](ERD-attendance#attendance_streak_policy_sets) | 1:N | (`created_by`) → (`id`) | 필수 |
| [`attendance_streak_policy_sets`](ERD-attendance#attendance_streak_policy_sets) → [`attendance_streak_policies`](ERD-attendance#attendance_streak_policies) | 1:N | (`policy_set_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`attendances`](ERD-attendance#attendances) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`attendance_streaks`](ERD-attendance#attendance_streaks) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`attendance_streak_policy_sets`](ERD-attendance#attendance_streak_policy_sets) → [`attendance_streaks`](ERD-attendance#attendance_streaks) | 1:N | (`policy_set_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`attendance_reward_claims`](ERD-attendance#attendance_reward_claims) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`attendances`](ERD-attendance#attendances) → [`attendance_reward_claims`](ERD-attendance#attendance_reward_claims) | 1:N | (`attendance_id`) → (`id`) | 필수 |
| [`reward_policies`](ERD-reward#reward_policies) → [`attendance_reward_claims`](ERD-attendance#attendance_reward_claims) | 1:N | (`reward_policy_id`) → (`id`) | 선택 — NULL 가능: `reward_policy_id` |
| [`attendance_streak_policies`](ERD-attendance#attendance_streak_policies) → [`attendance_reward_claims`](ERD-attendance#attendance_reward_claims) | 1:N | (`attendance_streak_policy_id`) → (`id`) | 선택 — NULL 가능: `attendance_streak_policy_id` |

다른 도메인에서 이 도메인을 참조하는 테이블: [`abuse_cases`](ERD-abuse#abuse_cases) · [`tickets`](ERD-ticket#tickets).

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 기존 MySQL 메타데이터를 추출한 커밋 이후 마이그레이션 변경이 없음을 확인했습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V004__create_attendance_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### attendance_streak_policy_sets

연속 출석 정책 묶음과 적용 기간 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 연속 출석 정책 묶음 ID |
| `created_by` | `BINARY(16)` | FK | 불가 | — | 등록 관리자 ID |
| `effective_month` | `DATE` | UQ | 불가 | — | 적용 시작월의 1일 KST |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`effective_month`)

### attendance_streak_policies

연속 출석 단계별 보상 조건 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L15)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 연속 출석 단계 정책 ID |
| `policy_set_id` | `BINARY(16)` | FK | 불가 | — | 소속 정책 묶음 ID |
| `milestone_days` | `INT` | — | 불가 | — | 연속 출석 기준 일수 1~28 |
| `reward_ticket_count` | `INT` | — | 불가 | — | 단계 달성 시 지급 수량 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`policy_set_id`, `milestone_days`)

<details>
<summary>CHECK 제약</summary>

- `chk_streak_policy_milestone`: ``(`milestone_days` between 1 and 28)``
- `chk_streak_policy_reward`: ``(`reward_ticket_count` >= 1)``

</details>

### attendances

사용자별 일일 출석 기록 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L28)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 출석 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `attendance_date` | `DATE` | — | 불가 | — | 출석 기준 날짜 KST |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`user_id`, `attendance_date`)

### attendance_streaks

사용자별 연속 출석 진행 상태 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L38)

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

<details>
<summary>CHECK 제약</summary>

- `chk_streak_days`: ``(`consecutive_days` between 0 and 31)``

</details>

### attendance_reward_claims

출석 보상 청구와 지급 근거 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/attendance/V004__create_attendance_tables.sql#L54)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 출석 보상 지급 ID |
| `attendance_id` | `BINARY(16)` | FK | 불가 | — | 보상 근거 출석 기록 ID |
| `reward_policy_id` | `BINARY(16)` | FK | 허용 | — | DAILY일 때 필수 |
| `attendance_streak_policy_id` | `BINARY(16)` | FK | 허용 | — | STREAK일 때 필수 |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 보상 대상 사용자 ID |
| `reward_type` | `ENUM` | — | 불가 | — | DAILY=기본 / STREAK=연속 출석<br>물리 허용값: `DAILY`, `STREAK` |
| `reward_date` | `DATE` | — | 불가 | — | 보상 기준 날짜 KST |
| `milestone_days` | `INT` | — | 허용 | — | 연속 출석 달성 단계 일수 |
| `source_key` | `VARCHAR(160)` | — | 불가 | — | 사용자·종류별 고정 업무 키. DAILY YYYY-MM-DD, STREAK YYYY-MM:단계일수. 정책 변경·재시도에도 유지 |
| `ticket_count` | `INT` | — | 불가 | — | 실제 지급 수량 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`id`, `user_id`) · (`user_id`, `reward_type`, `source_key`)

<details>
<summary>CHECK 제약</summary>

- `chk_attendance_claim_shape`: ``(((`reward_type` = _utf8mb4\'DAILY\') and (`reward_policy_id` is not null) and (`attendance_streak_policy_id` is null) and (`milestone_days` is null)) or ((`reward_type` = _utf8mb4\'STREAK\') and (`attendance_streak_policy_id` is not null) and (`milestone_days` is not null) and (`reward_policy_id` is null)))``
- `chk_attendance_claim_ticket`: ``(`ticket_count` >= 1)``
- `chk_attendance_milestone`: ``((`milestone_days` is null) or (`milestone_days` between 1 and 28))``

</details>

[← 이벤트·응모](ERD-event) · [ERD 목록](ERD) · [미션 →](ERD-mission)
