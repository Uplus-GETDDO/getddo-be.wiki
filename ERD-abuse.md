# 어뷰징 검토 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

의심 행위 탐지와 관리자 검토에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![어뷰징 검토 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/abuse.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/abuse.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`abuse_cases`](#abuse_cases) | 의심 행위 탐지 근거와 검토 결과 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/abuse/V009__create_abuse_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### abuse_cases

의심 행위 탐지 근거와 검토 결과 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/abuse/V009__create_abuse_tables.sql#L4)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 어뷰징 탐지 ID |
| `event_id` | `BINARY(16)` | FK | 허용 | — | 관련 이벤트 ID. 출석·미션·게임 검토는 NULL 가능 |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `event_entry_id` | `BINARY(16)` | FK | 허용 | — | 원본 응모 기록 ID. 원본 FK 4개 중 해당하는 하나만 입력 |
| `attendance_id` | `BINARY(16)` | FK | 허용 | — | 원본 출석 기록 ID. 원본 FK 4개 중 해당하는 하나만 입력 |
| `mission_submission_id` | `BINARY(16)` | FK | 허용 | — | 원본 미션 제출 ID. 원본 FK 4개 중 해당하는 하나만 입력 |
| `game_play_id` | `BINARY(16)` | FK | 허용 | — | 원본 게임 플레이 ID. 원본 FK 4개 중 해당하는 하나만 입력 |
| `reviewed_by` | `BINARY(16)` | FK | 허용 | — | ALLOWED·CONFIRMED에서 필수, PENDING에서는 NULL |
| `request_id` | `VARCHAR(100)` | — | 허용 | — | 관련 HTTP 요청 추적 ID. 원본 기록 없는 거절 요청은 필수 |
| `detection_key` | `VARCHAR(160)` | UQ | 불가 | — | 탐지 건 중복 저장 방지 키 |
| `detection_type` | `VARCHAR(50)` | — | 불가 | — | 탐지 유형 코드. 규칙과 코드 목록은 확정 필요 |
| `detection_reason` | `TEXT` | — | 불가 | — | 탐지 사유 |
| `evidence` | `JSON` | — | 허용 | — | 탐지 근거. 원본 기록 없는 거절 요청은 필수 |
| `occurred_at` | `DATETIME(6)` | — | 불가 | — | 탐지 대상 행위 발생 시각 UTC |
| `detected_at` | `DATETIME(6)` | — | 불가 | — | 탐지 시각 UTC. 원본 메모: created_at으로 수정 가능 |
| `review_status` | `ENUM` | — | 불가 | — | PENDING=검토 전 / ALLOWED=허용 / CONFIRMED=부정행위 확인. 실제 추첨 제외는 event_participants<br>허용값: `PENDING`, `ALLOWED`, `CONFIRMED` |
| `reviewed_at` | `DATETIME(6)` | — | 허용 | — | ALLOWED·CONFIRMED에서 필수, PENDING에서는 NULL. UTC |
| `review_reason` | `TEXT` | — | 허용 | — | ALLOWED·CONFIRMED에서 필수, PENDING에서는 NULL |

고유 제약: (`detection_key`)

외래 키:

- (`event_id`) → [`events`](ERD-event#events) (`id`)
- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`event_entry_id`) → [`event_entries`](ERD-event#event_entries) (`id`)
- (`attendance_id`) → [`attendances`](ERD-attendance#attendances) (`id`)
- (`mission_submission_id`) → [`mission_submissions`](ERD-mission#mission_submissions) (`id`)
- (`game_play_id`) → [`game_plays`](ERD-game#game_plays) (`id`)
- (`reviewed_by`) → [`users`](ERD-user#users) (`id`)

[← 응모권](ERD-ticket) · [ERD 목록](ERD) · [추첨·발표 →](ERD-drawing)
