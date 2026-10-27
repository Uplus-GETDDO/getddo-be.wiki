# 보상 정책 ERD

정리: Codex · 갱신일: 2026-10-27 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

출석·미션·게임 보상 정책과 적용 기간에 해당하는 도메인 이미지와 1개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![보상 정책 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/reward.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/reward.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처는 과거 배치 자료이며 아래 후속 변경을 포함한 현재 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`reward_policies`](#reward_policies) | 보상 조건·수량·등급·적용 기간 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`games`](ERD-game#games) → [`reward_policies`](ERD-reward#reward_policies) | 1:N | (`game_id`) → (`id`) | 선택 — NULL 가능: `game_id` |
| [`users`](ERD-user#users) → [`reward_policies`](ERD-reward#reward_policies) | 1:N | (`created_by`) → (`id`) | 필수 |

다른 도메인에서 이 도메인을 참조하는 테이블: [`attendance_reward_claims`](ERD-attendance#attendance_reward_claims) · [`game_reward_claims`](ERD-game#game_reward_claims) · [`mission_reward_claims`](ERD-mission#mission_reward_claims) · [`mission_submissions`](ERD-mission#mission_submissions) · [`missions`](ERD-mission#missions).

## 후속 마이그레이션 반영 — 2026-10-27

- V029: `reward_policies.reward_ticket_type`에 `PLATINUM`을 추가합니다. 게임·미션의 무작위 등급 지급을 고정 등급 설정으로 해석하지 않습니다.

[V029__add_platinum_ticket_grade.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/ticket/V029__add_platinum_ticket_grade.sql)

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 과거 MySQL 메타데이터에 후속 마이그레이션 변경을 아래와 같이 보완했습니다. 이번에는 DB 메타데이터를 다시 추출하지 않았습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V002__create_reward_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/reward/V002__create_reward_tables.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### reward_policies

보상 조건·수량·등급·적용 기간 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/reward/V002__create_reward_tables.sql#L8)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 보상 정책 ID |
| `created_by` | `BINARY(16)` | FK | 불가 | — | 등록 관리자 ID |
| `reward_type` | `ENUM` | — | 불가 | — | ATTENDANCE=출석 / MISSION=미션 / GAME=게임<br>물리 허용값: `ATTENDANCE`, `MISSION`, `GAME` |
| `game_id` | `BINARY(16)` | FK | 허용 | — | GAME 정책일 때 필수 |
| `reward_ticket_count` | `INT` | — | 불가 | — | 보상으로 지급할 응모권 수 |
| `effective_from` | `DATETIME(6)` | — | 불가 | — | 정책 적용 시작 시각 UTC |
| `effective_until` | `DATETIME(6)` | — | 허용 | — | 정책 적용 종료 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `open_guard` | `BINARY(16)` | — | 허용 | — | —<br>생성식: ``(case when ((`effective_until` is null) and (`reward_type` = _utf8mb4\'ATTENDANCE\')) then unhex(repeat(_utf8mb4\'00\',16)) when ((`effective_until` is null) and (`reward_type` = _utf8mb4\'GAME\')) then `game_id` else NULL end)`` (VIRTUAL GENERATED) |
| `reward_ticket_type` | `ENUM` | — | 허용 | — | 보상 등급 설정의 역할은 보완 필요. 출석 BRONZE 고정, 게임·미션은 무작위 지급이므로 고정 결과로 해석하지 않음<br>물리 허용값: `PLATINUM`, `GOLD`, `SILVER`, `BRONZE` |

고유 제약: (`reward_type`, `open_guard`) · (`game_id`, `effective_from`)

<details>
<summary>CHECK 제약</summary>

- `chk_reward_current_quantity`: ``(((`reward_type` = _utf8mb4\'ATTENDANCE\') and (`reward_ticket_count` >= 1)) or ((`reward_type` in (_utf8mb4\'MISSION\',_utf8mb4\'GAME\')) and (`reward_ticket_count` = 1)))``
- `chk_reward_policy_game`: ``(((`reward_type` = _utf8mb4\'GAME\') and (`game_id` is not null)) or ((`reward_type` <> _utf8mb4\'GAME\') and (`game_id` is null)))``
- `chk_reward_policy_period`: ``((`effective_until` is null) or (`effective_until` > `effective_from`))``
- `chk_reward_policy_quantity`: ``(`reward_ticket_count` >= 1)``

</details>

[← 게임](ERD-game) · [ERD 목록](ERD) · [응모권 →](ERD-ticket)
