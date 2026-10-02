# 감사 로그 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

변경 행위와 변경 전후 데이터에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![감사 로그 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/audit.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/audit.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`audit_logs`](#audit_logs) | 행위자·대상·변경 전후 감사 기록 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/audit/V011__create_audit_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### audit_logs

행위자·대상·변경 전후 감사 기록 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/audit/V011__create_audit_tables.sql#L4)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 운영 감사 로그 ID |
| `actor_id` | `BINARY(16)` | FK | 허용 | — | 처리자 사용자 ID. 시스템 처리이면 NULL |
| `action` | `VARCHAR(60)` | — | 불가 | — | 감사 대상 작업 코드. 구현 시 확정 |
| `target_type` | `VARCHAR(60)` | — | 불가 | — | 감사 대상 테이블 또는 업무 객체 종류 |
| `target_id` | `BINARY(16)` | — | 불가 | — | 감사 대상 객체 UUID |
| `reason` | `TEXT` | — | 허용 | — | 처리 사유 |
| `before_data` | `JSON` | — | 허용 | — | 변경 전 데이터 |
| `after_data` | `JSON` | — | 허용 | — | 변경 후 데이터 |
| `request_id` | `VARCHAR(100)` | — | 허용 | — | 관련 HTTP 요청 추적 ID |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

외래 키:

- (`actor_id`) → [`users`](ERD-user#users) (`id`)

[← 알림](ERD-notification) · [ERD 목록](ERD)
