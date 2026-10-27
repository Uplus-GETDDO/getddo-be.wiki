# 감사 로그 ERD

정리: Codex · 갱신일: 2026-10-16 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

변경 행위와 변경 전후 데이터에 해당하는 도메인 이미지와 1개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![감사 로그 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/audit.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/audit.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처가 실제 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`audit_logs`](#audit_logs) | 처리자·대상·행위와 변경 전후 데이터 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`users`](ERD-user#users) → [`audit_logs`](ERD-audit#audit_logs) | 1:N | (`actor_id`) → (`id`) | 선택 — NULL 가능: `actor_id` |

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 기존 MySQL 메타데이터를 추출한 커밋 이후 마이그레이션 변경이 없음을 확인했습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V011__create_audit_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/audit/V011__create_audit_tables.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### audit_logs

처리자·대상·행위와 변경 전후 데이터 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/audit/V011__create_audit_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 운영 감사 로그 ID |
| `actor_id` | `BINARY(16)` | FK | 허용 | — | 처리자 사용자 ID |
| `action` | `VARCHAR(60)` | — | 불가 | — | 감사 대상 작업 코드 |
| `target_type` | `VARCHAR(60)` | — | 불가 | — | 감사 대상 테이블 또는 업무 객체 종류 |
| `target_id` | `BINARY(16)` | — | 불가 | — | 감사 대상 객체 UUID |
| `reason` | `TEXT` | — | 허용 | — | 처리 사유 |
| `before_data` | `JSON` | — | 허용 | — | 변경 전 데이터 |
| `after_data` | `JSON` | — | 허용 | — | 변경 후 데이터 |
| `request_id` | `VARCHAR(100)` | — | 허용 | — | 관련 HTTP 요청 추적 ID |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

[← 알림](ERD-notification) · [ERD 목록](ERD)
