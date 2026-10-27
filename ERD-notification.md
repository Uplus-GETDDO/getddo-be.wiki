# 알림 ERD

정리: Codex · 갱신일: 2026-10-27 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

알림 생성 작업과 사용자 알림에 해당하는 도메인 이미지와 2개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![알림 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/notification.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/notification.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처는 과거 배치 자료이며 아래 후속 변경을 포함한 현재 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`notification_jobs`](#notification_jobs) | 알림 생성·발송 작업과 재시도 상태 |
| [`notifications`](#notifications) | 사용자별 알림·읽음·전달 상태 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`events`](ERD-event#events) → [`notification_jobs`](ERD-notification#notification_jobs) | 1:N | (`event_id`) → (`id`) | 선택 — NULL 가능: `event_id` |
| [`notification_jobs`](ERD-notification#notification_jobs) → [`notification_jobs`](ERD-notification#notification_jobs) | 1:N | (`source_job_id`) → (`id`) | 선택 — NULL 가능: `source_job_id` |
| [`notification_jobs`](ERD-notification#notification_jobs) → [`notifications`](ERD-notification#notifications) | 1:N | (`job_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`notifications`](ERD-notification#notifications) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`events`](ERD-event#events) → [`notifications`](ERD-notification#notifications) | 1:N | (`event_id`) → (`id`) | 선택 — NULL 가능: `event_id` |

## 후속 마이그레이션 반영 — 2026-10-27

- V032: `notification_jobs`에 `ix_notification_job_schedule(scheduled_at,id)`를 추가합니다.
- V034: 같은 테이블에 `ix_notification_job_created(created_at,id)`를 추가합니다. 기존 payload·수신자·읽음 상태 모델을 바꾸지 않습니다.

[V032__add_notification_job_schedule_index.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/notification/V032__add_notification_job_schedule_index.sql) · [V034__add_notification_job_created_index.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/notification/V034__add_notification_job_created_index.sql)

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 과거 MySQL 메타데이터에 후속 마이그레이션 변경을 아래와 같이 보완했습니다. 이번에는 DB 메타데이터를 다시 추출하지 않았습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V010__create_notification_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/notification/V010__create_notification_tables.sql) · [V014__add_notification_worker_indexes.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/notification/V014__add_notification_worker_indexes.sql) · [V021__add_notification_retry_baselines.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/notification/V021__add_notification_retry_baselines.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### notification_jobs

알림 생성·발송 작업과 재시도 상태 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/notification/V010__create_notification_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 알림 생성 작업 ID |
| `event_id` | `BINARY(16)` | FK | 허용 | — | 연결 이벤트 ID |
| `source_job_id` | `BINARY(16)` | FK | 허용 | — | 일정 변경 및 취소 시 기존 시작 알림 수신자를 찾는 원본 작업 ID |
| `payload` | `JSON` | — | 불가 | — | 알림 내용과 최초 생성 시점의 대상 스냅샷 |
| `occurrence_key` | `VARCHAR(160)` | UQ | 불가 | — | 작업별 고정 발생 키 |
| `notification_type` | `ENUM` | — | 불가 | — | 시작·최초 발표·제외·일정 변경·취소·결과 변경. 실제 업무 확정에 연결해 발생 키 고정<br>물리 허용값: `EVENT_START`, `RESULT_PUBLISHED`, `ENTRY_EXCLUDED`, `EVENT_SCHEDULE_CHANGED`, `EVENT_CANCELED`, `RESULT_CHANGED` |
| `status` | `ENUM` | — | 불가 | — | PENDING=대기<br>물리 허용값: `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `last_processed_user_id` | `BINARY(16)` | — | 허용 | — | 고정 대상 집합에서 UUID 바이트 순으로 마지막 처리한 사용자 ID |
| `attempt_count` | `INT` | — | 불가 | `0` | 작업 실행 시도 횟수 |
| `scheduled_at` | `DATETIME(6)` | — | 불가 | — | 알림 생성 예정 시각 UTC |
| `next_attempt_at` | `DATETIME(6)` | — | 허용 | — | 다음 재시도 예정 시각 UTC |
| `lease_until` | `DATETIME(6)` | — | 허용 | — | 작업 처리권 임대 만료 시각 UTC |
| `last_error` | `TEXT` | — | 허용 | — | 마지막 작업 오류 내용 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `completed_at` | `DATETIME(6)` | — | 허용 | — | 완료 시각 UTC |
| `attempt_base` | `INT` | — | 불가 | `0` | 현재 수동 복구 구간의 시작 선점 차수 |

고유 제약: (`occurrence_key`)

<details>
<summary>CHECK 제약</summary>

- `chk_notification_attempt_base`: ``((`attempt_base` >= 0) and (`attempt_base` <= `attempt_count`))``
- `chk_notification_attempts`: ``(`attempt_count` >= 0)``

</details>

### notifications

사용자별 알림·읽음·전달 상태 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/notification/V010__create_notification_tables.sql#L28)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 개인 알림 ID |
| `job_id` | `BINARY(16)` | FK | 불가 | — | 알림 생성 작업 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `event_id` | `BINARY(16)` | FK | 허용 | — | 연결 이벤트 ID |
| `title` | `VARCHAR(200)` | — | 불가 | — | 알림 제목 |
| `body` | `TEXT` | — | 불가 | — | 알림 본문 |
| `link_url` | `VARCHAR(500)` | — | 허용 | — | 알림 선택 시 이동 URL |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `is_read` | `TINYINT(1)` | — | 불가 | `0` | 읽음 여부 |
| `mock_delivery_status` | `ENUM` | — | 불가 | — | PENDING=발송 대기<br>물리 허용값: `PENDING`, `SENT`, `FAILED` |
| `mock_sent_at` | `DATETIME(6)` | — | 허용 | — | 모의 발송 완료 시각 UTC |
| `delivery_attempt_count` | `INT` | — | 불가 | `0` | 모의 발송 시도 횟수 |
| `next_delivery_attempt_at` | `DATETIME(6)` | — | 허용 | — | 다음 모의 발송 재시도 예정 시각 UTC |
| `last_delivery_error` | `TEXT` | — | 허용 | — | 마지막 모의 발송 오류 내용 |
| `delivery_attempt_base` | `INT` | — | 불가 | `0` | 현재 수동 발송 복구 구간의 시작 선점 차수 |

고유 제약: (`job_id`, `user_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_delivery_attempt_base`: ``((`delivery_attempt_base` >= 0) and (`delivery_attempt_base` <= `delivery_attempt_count`))``
- `chk_delivery_attempts`: ``(`delivery_attempt_count` >= 0)``

</details>

[← 추첨·발표](ERD-drawing) · [ERD 목록](ERD) · [감사 로그 →](ERD-audit)
