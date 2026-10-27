# 게임 ERD

정리: Codex · 갱신일: 2026-10-16 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

게임·플레이·통계·보상·플레이 검증 근거에 해당하는 도메인 이미지와 6개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![게임 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/game.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/game.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처가 실제 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`games`](#games) | 게임 종류·운영 설정 |
| [`game_plays`](#game_plays) | 플레이 결과와 서버 검증 문맥 |
| [`user_game_stats`](#user_game_stats) | 사용자별 게임 통계 |
| [`game_reward_claims`](#game_reward_claims) | 게임 보상 청구와 지급 자격 근거 |
| [`game_log_batches`](#game_log_batches) | 플레이 로그 수집 배치와 입력 근거 |
| [`game_play_analyses`](#game_play_analyses) | 플레이 검증 분석 결과 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`games`](ERD-game#games) → [`game_plays`](ERD-game#game_plays) | 1:N | (`game_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`game_plays`](ERD-game#game_plays) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`user_game_stats`](ERD-game#user_game_stats) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`games`](ERD-game#games) → [`user_game_stats`](ERD-game#user_game_stats) | 1:N | (`game_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`game_reward_claims`](ERD-game#game_reward_claims) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`games`](ERD-game#games) → [`game_reward_claims`](ERD-game#game_reward_claims) | 1:N | (`game_id`) → (`id`) | 필수 |
| [`reward_policies`](ERD-reward#reward_policies) → [`game_reward_claims`](ERD-game#game_reward_claims) | 1:N | (`reward_policy_id`) → (`id`) | 필수 |
| [`game_plays`](ERD-game#game_plays) → [`game_reward_claims`](ERD-game#game_reward_claims) | 1:1 | (`game_play_id`, `user_id`, `game_id`) → (`id`, `user_id`, `game_id`) | 필수 |
| [`game_plays`](ERD-game#game_plays) → [`game_log_batches`](ERD-game#game_log_batches) | 1:N | (`game_play_id`) → (`id`) | 필수 |
| [`game_plays`](ERD-game#game_plays) → [`game_play_analyses`](ERD-game#game_play_analyses) | 1:N | (`game_play_id`) → (`id`) | 필수 |

다른 도메인에서 이 도메인을 참조하는 테이블: [`abuse_cases`](ERD-abuse#abuse_cases) · [`reward_policies`](ERD-reward#reward_policies) · [`tickets`](ERD-ticket#tickets).

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 기존 MySQL 메타데이터를 추출한 커밋 이후 마이그레이션 변경이 없음을 확인했습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V005__create_game_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql) · [V020__add_game_play_verification_context.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/game/V020__add_game_play_verification_context.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### games

게임 종류·운영 설정 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 게임 ID |
| `code` | `VARCHAR(50)` | UQ | 불가 | — | 게임 구분 코드 |
| `name` | `VARCHAR(100)` | — | 불가 | — | 게임명 |
| `description` | `TEXT` | — | 허용 | — | 상세 설명 |
| `rules` | `JSON` | — | 불가 | — | 게임 규칙 |
| `rule_version` | `VARCHAR(30)` | — | 불가 | — | 적용 게임 규칙 버전 |
| `is_active` | `TINYINT(1)` | — | 불가 | `1` | true=활성 / false=비활성 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |

고유 제약: (`code`)

### game_plays

플레이 결과와 서버 검증 문맥 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L19)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 게임 플레이 ID |
| `game_id` | `BINARY(16)` | FK | 불가 | — | 게임 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `rule_version` | `VARCHAR(30)` | — | 불가 | — | 적용 게임 규칙 버전 |
| `score` | `BIGINT` | — | 허용 | — | 서버가 판정한 게임 점수 |
| `result_hash` | `VARCHAR(64)` | — | 허용 | — | 같은 플레이에 다른 결과 제출을 방지하는 해시 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 플레이 시작·행 생성 시각 UTC |
| `completed_at` | `DATETIME(6)` | — | 허용 | — | 완료 시각 UTC |
| `rules_snapshot` | `JSON` | — | 허용 | — | 시작 시점 공개 규칙 원본 |
| `play_token_hash` | `VARCHAR(64)` | — | 허용 | — | 서버 발급 플레이 토큰 SHA-256 |
| `generator_version` | `VARCHAR(50)` | — | 허용 | — | 문제 생성 알고리즘 버전 |
| `generation_seed` | `BIGINT` | — | 허용 | — | 0이 아닌 unsigned 32-bit 문제 생성값 |

고유 제약: (`id`, `user_id`, `game_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_game_play_context`: ``(((`rules_snapshot` is null) and (`play_token_hash` is null) and (`generator_version` is null) and (`generation_seed` is null)) or ((`rules_snapshot` is not null) and (json_type(`rules_snapshot`) = _utf8mb4\'OBJECT\') and (`play_token_hash` is not null) and (char_length(`play_token_hash`) = 64) and (`generator_version` is not null) and (char_length(`generator_version`) > 0) and (`generation_seed` is not null) and (`generation_seed` between 1 and 4294967295)))``
- `chk_game_play_result`: ``((`rules_snapshot` is null) or ((`completed_at` is null) and (`score` is null) and (`result_hash` is null)) or ((`completed_at` is not null) and (`completed_at` >= `created_at`) and (`result_hash` is not null) and (char_length(`result_hash`) = 64) and ((`score` is null) or (`score` >= 0))))``

</details>

### user_game_stats

사용자별 게임 통계 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L34)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 식별자(UUID) |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `game_id` | `BINARY(16)` | FK | 불가 | — | 게임 ID |
| `best_score` | `BIGINT` | — | 불가 | `0` | 개인 최고 점수 |
| `total_score` | `BIGINT` | — | 불가 | `0` | 유효 플레이 누적 점수 |
| `valid_play_count` | `BIGINT` | — | 불가 | `0` | 유효 플레이 누적 횟수 |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 사용자별 게임 통계 최초 생성 시각 UTC |

고유 제약: (`user_id`, `game_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_game_stats`: ``((`best_score` >= 0) and (`valid_play_count` >= 0))``

</details>

### game_reward_claims

게임 보상 청구와 지급 자격 근거 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L50)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 게임 보상 지급 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 보상 대상 사용자 ID |
| `game_id` | `BINARY(16)` | FK | 불가 | — | 보상 대상 게임 ID |
| `game_play_id` | `BINARY(16)` | FK·UQ | 불가 | — | 유효 플레이 ID |
| `reward_policy_id` | `BINARY(16)` | FK | 불가 | — | 적용 정책 ID |
| `reward_date` | `DATE` | — | 불가 | — | 게임별 일일 보상 기준 날짜 KST |
| `source_key` | `VARCHAR(160)` | — | 불가 | — | 게임과 KST 날짜로 식별. 같은 플레이 재제출·정책 변경에도 새 보상 건으로 만들지 않음 |
| `ticket_count` | `INT` | — | 불가 | — | 보상 수량 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`id`, `user_id`) · (`game_play_id`) · (`user_id`, `source_key`) · (`user_id`, `game_id`, `reward_date`)

<details>
<summary>CHECK 제약</summary>

- `chk_game_claim_ticket`: ``(`ticket_count` = 1)``

</details>

### game_log_batches

플레이 로그 수집 배치와 입력 근거 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L72)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 로그 묶음 ID. 같은 묶음 재전송 시 동일 ID 유지 |
| `game_play_id` | `BINARY(16)` | FK | 불가 | — | 원본 게임 플레이 ID |
| `payload_hash` | `CHAR(64)` | — | 불가 | — | 서버가 계산한 원본 내용 SHA-256 |
| `event_count` | `INT` | — | 불가 | — | 묶음에 포함된 행동 이벤트 수 |
| `first_sequence_no` | `BIGINT` | — | 불가 | — | 묶음 내 최소 행동 순번 |
| `last_sequence_no` | `BIGINT` | — | 불가 | — | 묶음 내 최대 행동 순번 |
| `s3_bucket` | `VARCHAR(63)` | — | 불가 | — | 원본을 저장할 S3 버킷 |
| `s3_object_key` | `VARCHAR(1024)` | — | 불가 | — | 원본 객체 키. 경로 기록만으로 저장 완료를 의미하지 않음 |
| `storage_status` | `ENUM` | — | 불가 | `PENDING` | 원본 저장 대기 / 저장 완료 / 저장 실패<br>물리 허용값: `PENDING`, `STORED`, `FAILED` |
| `last_error_code` | `VARCHAR(100)` | — | 허용 | — | 최근 원본 저장 실패 사유 코드 |
| `received_at` | `DATETIME(6)` | — | 불가 | — | API 최초 수신 시각 UTC |
| `stored_at` | `DATETIME(6)` | — | 허용 | — | S3 저장 성공 확인 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | DB 기록 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 최근 상태 변경 시각 UTC |

<details>
<summary>CHECK 제약</summary>

- `chk_batch_count`: ``((`event_count` > 0) and (`first_sequence_no` <= `last_sequence_no`))``
- `chk_batch_storage`: ``(((`storage_status` = _utf8mb4\'STORED\') and (`stored_at` is not null)) or ((`storage_status` <> _utf8mb4\'STORED\') and (`stored_at` is null)))``

</details>

### game_play_analyses

플레이 검증 분석 결과 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/game/V005__create_game_tables.sql#L93)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 플레이 분석 ID |
| `game_play_id` | `BINARY(16)` | FK | 불가 | — | 분석 대상 게임 플레이 ID |
| `analyzer_version` | `VARCHAR(50)` | — | 불가 | — | 분석 로직과 규칙 및 설정을 식별하는 버전 |
| `input_hash` | `CHAR(64)` | — | 불가 | — | 정규화한 분석 입력 목록과 수집 종료 정보의 SHA-256 |
| `input_manifest` | `JSON` | — | 불가 | — | 분석한 batchId와 payloadHash 목록 및 기대 최종 순번 등 입력 스냅샷 |
| `status` | `ENUM` | — | 불가 | `PENDING` | 분석 작업 대기 / 처리 중 / 완료 / 실패<br>물리 허용값: `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `data_completeness` | `ENUM` | — | 불가 | `UNKNOWN` | 로그 수집 완전성. 어뷰징 판정과 별개<br>물리 허용값: `UNKNOWN`, `PARTIAL`, `COMPLETE` |
| `verdict` | `ENUM` | — | 허용 | — | 정상 / 어뷰징. 분석 전과 실패 시 NULL<br>물리 허용값: `NORMAL`, `ABUSE` |
| `event_count` | `INT` | — | 허용 | — | 중복 제거 후 분석한 행동 이벤트 수 |
| `duplicate_event_count` | `INT` | — | 허용 | — | 분석 입력에서 확인한 중복 이벤트 수 |
| `missing_sequence_count` | `BIGINT` | — | 허용 | — | 누락 순번 수. 최종 범위를 모르면 NULL |
| `metrics` | `JSON` | — | 허용 | — | 클릭 수와 입력 간격 및 반복 패턴 등 분석 지표 |
| `detection_reasons` | `JSON` | — | 허용 | — | 자동 판정 근거. 규칙 코드와 관측값 및 기준값 |
| `last_error_code` | `VARCHAR(100)` | — | 허용 | — | 최근 분석 작업 실패 사유 코드 |
| `started_at` | `DATETIME(6)` | — | 허용 | — | 최근 분석 시도 시작 시각 UTC |
| `completed_at` | `DATETIME(6)` | — | 허용 | — | 분석 성공 완료 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 분석 작업 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 최근 상태 변경 시각 UTC |

고유 제약: (`game_play_id`, `analyzer_version`, `input_hash`)

<details>
<summary>CHECK 제약</summary>

- `chk_analysis_counts`: ``(((`event_count` is null) or (`event_count` >= 0)) and ((`duplicate_event_count` is null) or (`duplicate_event_count` >= 0)) and ((`missing_sequence_count` is null) or (`missing_sequence_count` >= 0)))``
- `chk_analysis_result`: ``(((`status` = _utf8mb4\'COMPLETED\') and (`verdict` is not null) and (`completed_at` is not null)) or ((`status` <> _utf8mb4\'COMPLETED\') and (`verdict` is null) and (`completed_at` is null)))``

</details>

[← 미션](ERD-mission) · [ERD 목록](ERD) · [보상 정책 →](ERD-reward)
