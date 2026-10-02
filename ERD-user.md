# 사용자 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

사용자 정보·역할·멤버십에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![사용자 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/user.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/user.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`users`](#users) | 사용자 정보, 역할, 멤버십 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/user/V001__create_user_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### users

사용자 정보, 역할, 멤버십 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/user/V001__create_user_tables.sql#L4)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 사용자 ID. 가상 사용자도 고정 ID 사용 |
| `name` | `VARCHAR(20)` | — | 불가 | — | 사용자 이름 |
| `role` | `ENUM` | — | 불가 | — | USER=일반 사용자 / ADMIN=관리자<br>허용값: `USER`, `ADMIN` |
| `status` | `ENUM` | — | 불가 | — | ACTIVE=활성 / INACTIVE=비활성<br>허용값: `ACTIVE`, `INACTIVE` |
| `membership` | `ENUM` | — | 허용 | — | EXCELLENT=우수 / VIP=VIP / VVIP=VVIP<br>허용값: `EXCELLENT`, `VIP`, `VVIP` |
| `phone_num` | `VARCHAR(11)` | UQ | 허용 | — | 핸드폰 번호 |
| `email` | `VARCHAR(255)` | UQ | 허용 | — | 이메일 |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `suspended_at` | `DATETIME(6)` | — | 허용 | — | 사용자 정지 시작 시각 UTC |
| `suspension_reason` | `TEXT` | — | 허용 | — | 사용자 정지 사유 |

고유 제약: (`email`) · (`phone_num`)

[ERD 목록](ERD) · [이벤트·응모 →](ERD-event)
