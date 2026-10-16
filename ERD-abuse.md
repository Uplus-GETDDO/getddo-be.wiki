# 어뷰징 검토 ERD

정리: Codex · 갱신일: 2026-10-16 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

응모권 지급 전 차단·탐지 근거에 해당하는 도메인 이미지와 1개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![어뷰징 검토 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/abuse.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/abuse.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처가 실제 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`abuse_cases`](#abuse_cases) | 지급 전 탐지·차단 근거와 관련 행위 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`events`](ERD-event#events) → [`abuse_cases`](ERD-abuse#abuse_cases) | 1:N | (`event_id`) → (`id`) | 선택 — NULL 가능: `event_id` |
| [`users`](ERD-user#users) → [`abuse_cases`](ERD-abuse#abuse_cases) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`attendances`](ERD-attendance#attendances) → [`abuse_cases`](ERD-abuse#abuse_cases) | 1:N | (`attendance_id`) → (`id`) | 선택 — NULL 가능: `attendance_id` |
| [`mission_submissions`](ERD-mission#mission_submissions) → [`abuse_cases`](ERD-abuse#abuse_cases) | 1:N | (`mission_submission_id`) → (`id`) | 선택 — NULL 가능: `mission_submission_id` |
| [`game_plays`](ERD-game#game_plays) → [`abuse_cases`](ERD-abuse#abuse_cases) | 1:N | (`game_play_id`) → (`id`) | 선택 — NULL 가능: `game_play_id` |
| [`users`](ERD-user#users) → [`abuse_cases`](ERD-abuse#abuse_cases) | 1:N | (`reviewed_by`) → (`id`) | 선택 — NULL 가능: `reviewed_by` |

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 기존 MySQL 메타데이터를 추출한 커밋 이후 마이그레이션 변경이 없음을 확인했습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V009__create_abuse_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/abuse/V009__create_abuse_tables.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### abuse_cases

지급 전 탐지·차단 근거와 관련 행위 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/abuse/V009__create_abuse_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 어뷰징 탐지 ID |
| `event_id` | `BINARY(16)` | FK | 허용 | — | 관련 이벤트 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `attendance_id` | `BINARY(16)` | FK | 허용 | — | 원본 출석 기록 ID |
| `mission_submission_id` | `BINARY(16)` | FK | 허용 | — | 원본 미션 제출 ID |
| `game_play_id` | `BINARY(16)` | FK | 허용 | — | 원본 게임 플레이 ID |
| `reviewed_by` | `BINARY(16)` | FK | 허용 | — | ALLOWED·CONFIRMED에서 필수, PENDING에서는 NULL |
| `request_id` | `VARCHAR(100)` | — | 허용 | — | 관련 HTTP 요청 추적 ID |
| `detection_key` | `VARCHAR(160)` | UQ | 불가 | — | 탐지 건 중복 저장 방지 키 |
| `detection_type` | `VARCHAR(50)` | — | 불가 | — | 탐지 유형 코드 |
| `detection_reason` | `TEXT` | — | 불가 | — | 탐지 사유 |
| `evidence` | `JSON` | — | 허용 | — | 탐지 근거 |
| `occurred_at` | `DATETIME(6)` | — | 불가 | — | 탐지 대상 행위 발생 시각 UTC |
| `detected_at` | `DATETIME(6)` | — | 불가 | — | 탐지 시각 UTC |
| `review_status` | `ENUM` | — | 불가 | — | PENDING=검토 전<br>물리 허용값: `PENDING`, `ALLOWED`, `CONFIRMED` |
| `reviewed_at` | `DATETIME(6)` | — | 허용 | — | ALLOWED·CONFIRMED에서 필수, PENDING에서는 NULL |
| `review_reason` | `TEXT` | — | 허용 | — | ALLOWED·CONFIRMED에서 필수, PENDING에서는 NULL |

고유 제약: (`detection_key`)

<details>
<summary>CHECK 제약</summary>

- `chk_abuse_one_source`: ``((((`attendance_id` is not null) + (`mission_submission_id` is not null)) + (`game_play_id` is not null)) <= 1)``
- `chk_abuse_review_shape`: ``(((`review_status` = _utf8mb4\'PENDING\') and (`reviewed_by` is null) and (`reviewed_at` is null) and (`review_reason` is null)) or ((`review_status` in (_utf8mb4\'ALLOWED\',_utf8mb4\'CONFIRMED\')) and (`reviewed_by` is not null) and (`reviewed_at` is not null) and (`review_reason` is not null)))``
- `chk_abuse_source_evidence`: ``((`attendance_id` is not null) or (`mission_submission_id` is not null) or (`game_play_id` is not null) or ((`request_id` is not null) and (`evidence` is not null)))``

</details>

[← 응모권](ERD-ticket) · [ERD 목록](ERD) · [추첨·발표 →](ERD-drawing)
