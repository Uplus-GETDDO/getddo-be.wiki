# 응모 자동 일시 차단 이력 ERD

정리: Codex · 갱신일: 2026-10-27 · 담당자 확인 전

[ERD 목록](ERD) · [README](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/README.md#erd)

응모 요청 한도 초과가 반복될 때 Redis가 판정한 최초 차단 근거를 MySQL의 `abuse_cases`에 보존합니다. 현재 업무는 응모 일시 차단 이력 조회이며, 관리자 참여 허용·추첨 제외·응모권 회수를 제공하지 않습니다.

## 관계와 저장 경계

```mermaid
erDiagram
    users ||--o{ abuse_cases : records
    events |o--o{ abuse_cases : relates
```

`event_id`는 관련 이벤트이며 NULL일 수 있습니다. 기존 출석·미션 제출·게임 플레이 FK도 물리적으로 남아 있지만, 현재 `source_type='ENTRY'` 행에서는 해당 세 원본 컬럼이 모두 NULL이어야 합니다. Redis가 발급한 최초 blockId를 `id`로 유지해 DB 저장·재전달에서 새 이력을 만들지 않습니다.

<a id="abuse_cases"></a>

## 컬럼

V009 생성 정의에 V030 전환을 적용한 현재 설명입니다. 이번 갱신에서 DB 메타데이터를 새로 추출하지는 않았습니다.

| 컬럼 | 타입 | 키 | NULL 허용 | 의미 |
| --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | Redis 생산자가 최초 발급한 차단 ID |
| `event_id` | `BINARY(16)` | FK | 허용 | 관련 이벤트 |
| `user_id` | `BINARY(16)` | FK | 불가 | 차단 대상 사용자 |
| `attendance_id` | `BINARY(16)` | FK | 허용 | 기존 원본 연결 컬럼. ENTRY에서는 NULL |
| `mission_submission_id` | `BINARY(16)` | FK | 허용 | 기존 원본 연결 컬럼. ENTRY에서는 NULL |
| `game_play_id` | `BINARY(16)` | FK | 허용 | 기존 원본 연결 컬럼. ENTRY에서는 NULL |
| `detection_type` | `VARCHAR(50)` | — | 불가 | ENTRY는 `REPEATED_RATE_LIMIT_EXCEEDED` |
| `detection_reason` | `TEXT` | — | 불가 | ENTRY의 고정 공개 차단 사유 |
| `evidence` | `JSON` | — | 불가 | 최초 판정 당시 근거 |
| `occurred_at` | `DATETIME(6)` | — | 불가 | 원본 행위 발생 시각 UTC |
| `detected_at` | `DATETIME(6)` | — | 불가 | 판정 시각 UTC |
| `source_type` | `VARCHAR(40)` | — | 불가 | 현재 기능은 `ENTRY` |
| `blocked_at` | `DATETIME(6)` | 복합 UQ 일부 | 불가 | 최초 차단 시작 시각 UTC |
| `blocked_until` | `DATETIME(6)` | — | 불가 | 최초 차단 종료 예정 시각 UTC |

## 제약과 인덱스

- 고유 제약: `uq_abuse_user_source_blocked(user_id,source_type,blocked_at)`.
- 조회 인덱스: `idx_abuse_blocked(blocked_at,id)`, `idx_abuse_user_blocked(user_id,blocked_at,id)`.
- `blocked_until > blocked_at`이어야 합니다.
- 출석·미션·게임 원본 연결은 최대 하나이며, ENTRY에서는 모두 NULL입니다.
- ENTRY의 탐지 유형과 사유는 V030의 CHECK에 정의된 값이어야 합니다.
- V030에서 검토자·검토 상태·검토 시각·검토 사유·request_id·detection_key 및 검토자 FK·이전 고유 키를 제거했습니다. 예전 검토 모델의 컬럼 표를 현재 정의로 사용하지 않습니다.

DB의 종료 예정 시각만으로 Redis의 실제 현재 차단 상태를 보장하지 않습니다. 관리자 API는 저장된 이력·근거를 조회하며 수동 해제·참여 허용 결정을 제공하지 않습니다.

## 근거

- [V009 생성](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/abuse/V009__create_abuse_tables.sql)
- [V030 전환·최종 제약](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/abuse/V030__convert_abuse_cases_to_entry_blocks.sql)
- [차단 구현](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/02-api/entry-auto-blocking.md) · [관리자 조회](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/02-api/abuse-cases.md) · [저장 워커](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/06-runbook/abuse-history-worker.md)

2026-10-16의 어뷰징 도메인 이미지·메타데이터는 이전 검토 모델의 스냅샷이므로 현재 도식·컬럼 표 대신 사용하지 않습니다.

[← 응모권](ERD-ticket) · [ERD 목록](ERD) · [추첨·발표 →](ERD-drawing)
