# 보상 정책 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

출석·미션·게임의 보상 정책에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![보상 정책 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/reward.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/reward.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`reward_policies`](#reward_policies) | 보상 유형·수량·적용 기간 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/reward/V002__create_reward_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### reward_policies

보상 유형·수량·적용 기간 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/reward/V002__create_reward_tables.sql#L7)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 보상 정책 ID |
| `created_by` | `BINARY(16)` | FK | 불가 | — | 등록 관리자 ID |
| `reward_type` | `ENUM` | — | 불가 | — | ATTENDANCE=출석 / MISSION=미션 / GAME=게임<br>허용값: `ATTENDANCE`, `MISSION`, `GAME` |
| `game_id` | `BINARY(16)` | FK | 허용 | — | GAME 정책일 때 필수. ATTENDANCE·MISSION은 NULL. 게임별 현재·예약 정책의 소유 게임 |
| `reward_ticket_count` | `INT` | — | 불가 | — | 보상으로 지급할 응모권 수 |
| `effective_from` | `DATETIME(6)` | — | 불가 | — | 정책 적용 시작 시각 UTC |
| `effective_until` | `DATETIME(6)` | — | 허용 | — | 정책 적용 종료 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `open_guard` | `BINARY(16)` | — | 허용 | — | MySQL VIRTUAL 생성 컬럼. 종료일 없는 ATTENDANCE는 16바이트 0, 종료일 없는 GAME은 game_id, 그 외 NULL. 앱 입력 금지. SQL 생성 시 생성식 적용 필수<br>DB 생성 컬럼: `VIRTUAL` |

고유 제약: (`reward_type`, `open_guard`) · (`game_id`, `effective_from`)

외래 키:

- (`game_id`) → [`games`](ERD-game#games) (`id`)
- (`created_by`) → [`users`](ERD-user#users) (`id`)

[← 게임](ERD-game) · [ERD 목록](ERD) · [응모권 →](ERD-ticket)
