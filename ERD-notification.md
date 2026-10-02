# 알림 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

알림 생성 작업과 사용자 알림에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![알림 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/notification.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/notification.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`notification_jobs`](#notification_jobs) | 알림 생성 작업과 재시도 상태 |
| [`notifications`](#notifications) | 사용자 알림과 읽음·모의 발송 상태 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/notification/V010__create_notification_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### notification_jobs

알림 생성 작업과 재시도 상태 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/notification/V010__create_notification_tables.sql#L4)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 알림 생성 작업 ID |
| `event_id` | `BINARY(16)` | FK | 허용 | — | 연결 이벤트 ID |
| `publication_id` | `BINARY(16)` | FK | 허용 | — | 관련 결과 발표 ID |
| `target_user_id` | `BINARY(16)` | FK | 허용 | — | 개별 알림 대상 사용자 ID |
| `payload` | `JSON` | — | 불가 | — | 알림 내용과 최초 생성 시점의 대상 스냅샷. target_user_ids·대상 확정 시각을 보존하고 재시도 때 자격을 재조회하지 않음. 예약 등록 시점에 대상을 미리 확정하지 않음 |
| `source_job_id` | `BINARY(16)` | FK | 허용 | — | 일정 변경 및 취소 시 기존 시작 알림 수신자를 찾는 원본 작업 ID |
| `occurrence_key` | `VARCHAR(160)` | UQ | 불가 | — | 작업별 고정 발생 키. 유형·업무 건 ID·변경 차수를 포함하고 개별 작업이면 대상 사용자도 포함. 재시도 시 유지 |
| `notification_type` | `ENUM` | — | 불가 | — | 시작·최초 발표·제외·회수·일정 변경·취소·결과 변경. 갱신 알림은 변경 당사자만<br>허용값: `EVENT_START`, `RESULT_PUBLISHED`, `ENTRY_EXCLUDED`, `TICKET_REVOKED`, `EVENT_SCHEDULE_CHANGED`, `EVENT_CANCELED`, `RESULT_CHANGED` |
| `status` | `ENUM` | — | 불가 | — | PENDING=대기 / PROCESSING=처리 중 / COMPLETED=완료 / FAILED=실패<br>허용값: `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `last_processed_user_id` | `BINARY(16)` | — | 허용 | — | 고정 대상 집합에서 UUID 바이트 순으로 마지막 처리한 사용자 ID |
| `attempt_count` | `INT` | — | 불가 | `0` | 작업 실행 시도 횟수 |
| `scheduled_at` | `DATETIME(6)` | — | 불가 | — | 알림 생성 예정 시각 UTC |
| `next_attempt_at` | `DATETIME(6)` | — | 허용 | — | 다음 재시도 예정 시각 UTC |
| `lease_until` | `DATETIME(6)` | — | 허용 | — | 작업 처리권 임대 만료 시각 UTC |
| `last_error` | `TEXT` | — | 허용 | — | 마지막 작업 오류 내용 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `completed_at` | `DATETIME(6)` | — | 허용 | — | 완료 시각 UTC |

고유 제약: (`occurrence_key`)

외래 키:

- (`event_id`) → [`events`](ERD-event#events) (`id`)
- (`publication_id`) → [`publications`](ERD-drawing#publications) (`id`)
- (`target_user_id`) → [`users`](ERD-user#users) (`id`)
- (`source_job_id`) → [`notification_jobs`](ERD-notification#notification_jobs) (`id`)

### notifications

사용자 알림과 읽음·모의 발송 상태 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/notification/V010__create_notification_tables.sql#L30)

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
| `is_read` | `BOOLEAN` | — | 불가 | `0` | 읽음 여부. 읽음 시각은 저장하지 않음 |
| `mock_delivery_status` | `ENUM` | — | 불가 | — | PENDING=발송 대기 / SENT=발송 완료 / FAILED=발송 실패<br>허용값: `PENDING`, `SENT`, `FAILED` |
| `mock_sent_at` | `DATETIME(6)` | — | 허용 | — | 모의 발송 완료 시각 UTC |
| `delivery_attempt_count` | `INT` | — | 불가 | `0` | 모의 발송 시도 횟수 |
| `next_delivery_attempt_at` | `DATETIME(6)` | — | 허용 | — | 다음 모의 발송 재시도 예정 시각 UTC |
| `last_delivery_error` | `TEXT` | — | 허용 | — | 마지막 모의 발송 오류 내용 |

고유 제약: (`job_id`, `user_id`)

외래 키:

- (`job_id`) → [`notification_jobs`](ERD-notification#notification_jobs) (`id`)
- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`event_id`) → [`events`](ERD-event#events) (`id`)

[← 추첨·발표](ERD-drawing) · [ERD 목록](ERD) · [감사 로그 →](ERD-audit)
