# 게임 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

게임·플레이·통계·보상 기록에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![게임 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/game.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/game.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`games`](#games) | 게임 정보와 규칙 |
| [`game_plays`](#game_plays) | 플레이 기록과 결과 검증 |
| [`user_game_stats`](#user_game_stats) | 사용자별 게임 통계 |
| [`game_reward_claims`](#game_reward_claims) | 게임 보상 지급 기록 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### games

게임 정보와 규칙 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L4)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 게임 ID |
| `code` | `VARCHAR(50)` | UQ | 불가 | — | 게임 구분 코드 |
| `name` | `VARCHAR(100)` | — | 불가 | — | 게임명 |
| `description` | `TEXT` | — | 허용 | — | 상세 설명 |
| `rules` | `JSON` | — | 불가 | — | 게임 규칙 |
| `rule_version` | `VARCHAR(30)` | — | 불가 | — | 적용 게임 규칙 버전 |
| `is_active` | `BOOLEAN` | — | 불가 | `1` | true=활성 / false=비활성 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |

고유 제약: (`code`)

### game_plays

플레이 기록과 결과 검증 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L18)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 게임 플레이 ID |
| `game_id` | `BINARY(16)` | FK | 불가 | — | 게임 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `play_token` | `VARCHAR(100)` | UQ | 불가 | — | 서버가 발급한 개별 게임 플레이 식별 토큰 |
| `rule_version` | `VARCHAR(30)` | — | 불가 | — | 적용 게임 규칙 버전 |
| `status` | `ENUM` | — | 불가 | — | STARTED=시작 / VALID=유효 결과 / INVALID=무효 결과<br>허용값: `STARTED`, `VALID`, `INVALID` |
| `score` | `BIGINT` | — | 허용 | — | 서버가 판정한 게임 점수 |
| `validation_data` | `JSON` | — | 허용 | — | 판정 및 재검증 근거와 적용 규칙 |
| `result_hash` | `VARCHAR(64)` | — | 허용 | — | 같은 플레이에 다른 결과 제출을 방지하는 해시 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 플레이 시작·행 생성 시각 UTC |
| `completed_at` | `DATETIME(6)` | — | 허용 | — | 완료 시각 UTC |

고유 제약: (`play_token`) · (`id`, `user_id`, `game_id`)

외래 키:

- (`game_id`) → [`games`](ERD-game#games) (`id`)
- (`user_id`) → [`users`](ERD-user#users) (`id`)

### user_game_stats

사용자별 게임 통계 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L37)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 사용자별 게임 통계 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `game_id` | `BINARY(16)` | FK | 불가 | — | 게임 ID |
| `best_score` | `BIGINT` | — | 불가 | `0` | 개인 최고 점수 |
| `total_score` | `BIGINT` | — | 불가 | `0` | 유효 플레이 누적 점수 |
| `valid_play_count` | `BIGINT` | — | 불가 | `0` | 유효 플레이 누적 횟수 |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 사용자별 게임 통계 최초 생성 시각 UTC |

고유 제약: (`user_id`, `game_id`)

외래 키:

- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`game_id`) → [`games`](ERD-game#games) (`id`)

### game_reward_claims

게임 보상 지급 기록 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L53)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 게임 보상 지급 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 보상 대상 사용자 ID |
| `game_id` | `BINARY(16)` | FK | 불가 | — | 보상 대상 게임 ID |
| `game_play_id` | `BINARY(16)` | FK | 불가 | — | 유효 플레이 ID |
| `reward_policy_id` | `BINARY(16)` | FK | 불가 | — | 적용 정책 ID |
| `reward_date` | `DATE` | — | 불가 | — | 게임별 일일 보상 기준 날짜 KST |
| `source_key` | `VARCHAR(160)` | — | 불가 | — | 게임과 KST 날짜로 식별. 정책 변경으로 초기화 안 함 |
| `ticket_count` | `INT` | — | 불가 | — | 보상 수량. 현재 정책 1장 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`user_id`, `source_key`) · (`user_id`, `game_id`, `reward_date`)

외래 키:

- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`game_id`) → [`games`](ERD-game#games) (`id`)
- (`reward_policy_id`) → [`reward_policies`](ERD-reward#reward_policies) (`id`)
- (`game_play_id`, `user_id`, `game_id`) → [`game_plays`](ERD-game#game_plays) (`id`, `user_id`, `game_id`)

[← 미션](ERD-mission) · [ERD 목록](ERD) · [보상 정책 →](ERD-reward)
