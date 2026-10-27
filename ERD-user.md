# 사용자 ERD

정리: Codex · 갱신일: 2026-10-27 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

사용자 정보·역할·멤버십에 해당하는 도메인 이미지와 1개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![사용자 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/user.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/user.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처는 과거 배치 자료이며 아래 후속 변경을 포함한 현재 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`users`](#users) | 사용자 기본 정보·역할·멤버십 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

이 도메인 테이블이 보유한 직접 FK는 없습니다.

다른 도메인에서 이 도메인을 참조하는 테이블: [`abuse_cases`](ERD-abuse#abuse_cases) · [`attendance_reward_claims`](ERD-attendance#attendance_reward_claims) · [`attendance_streak_policy_sets`](ERD-attendance#attendance_streak_policy_sets) · [`attendance_streaks`](ERD-attendance#attendance_streaks) · [`attendances`](ERD-attendance#attendances) · [`audit_logs`](ERD-audit#audit_logs) · [`award_cancellations`](ERD-drawing#award_cancellations) · [`draw_checks`](ERD-drawing#draw_checks) · [`draw_publications`](ERD-drawing#draw_publications) · [`draw_result_confirmations`](ERD-drawing#draw_result_confirmations) · [`event_entries`](ERD-event#event_entries) · [`event_participants`](ERD-event#event_participants) · [`game_plays`](ERD-game#game_plays) · [`game_reward_claims`](ERD-game#game_reward_claims) · [`mission_reward_claims`](ERD-mission#mission_reward_claims) · [`mission_submissions`](ERD-mission#mission_submissions) · [`missions`](ERD-mission#missions) · [`notifications`](ERD-notification#notifications) · [`quiz_question_progress`](ERD-mission#quiz_question_progress) · [`reward_policies`](ERD-reward#reward_policies) · [`tickets`](ERD-ticket#tickets) · [`user_game_stats`](ERD-game#user_game_stats).

## 후속 마이그레이션 반영 — 2026-10-27

- V035: `ix_users_created_id(created_at DESC,id DESC)`와 `ix_users_role_status(role,status)`를 추가합니다. 컬럼은 기존 정의를 유지합니다.

[V035__add_admin_user_query_indexes.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/user/V035__add_admin_user_query_indexes.sql)

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 과거 MySQL 메타데이터에 후속 마이그레이션 변경을 아래와 같이 보완했습니다. 이번에는 DB 메타데이터를 다시 추출하지 않았습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V001__create_user_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/user/V001__create_user_tables.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### users

사용자 기본 정보·역할·멤버십 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/user/V001__create_user_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 사용자 ID |
| `name` | `VARCHAR(20)` | — | 불가 | — | 사용자 이름 |
| `role` | `ENUM` | — | 불가 | — | USER=일반 사용자 / ADMIN=관리자<br>물리 허용값: `USER`, `ADMIN` |
| `status` | `ENUM` | — | 불가 | — | ACTIVE=활성 / INACTIVE=비활성<br>물리 허용값: `ACTIVE`, `INACTIVE` |
| `membership` | `ENUM` | — | 허용 | — | EXCELLENT=우수 / VIP=VIP / VVIP=VVIP<br>물리 허용값: `EXCELLENT`, `VIP`, `VVIP` |
| `phone_num` | `VARCHAR(11)` | UQ | 허용 | — | 핸드폰 번호 |
| `email` | `VARCHAR(255)` | UQ | 허용 | — | 이메일 |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `suspended_at` | `DATETIME(6)` | — | 허용 | — | 사용자 정지 시작 시각 UTC |
| `suspension_reason` | `TEXT` | — | 허용 | — | 사용자 정지 사유 |

고유 제약: (`email`) · (`phone_num`)

[ERD 목록](ERD) · [이벤트·응모 →](ERD-event)
