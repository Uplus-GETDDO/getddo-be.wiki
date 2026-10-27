# 미션 ERD

정리: Codex · 갱신일: 2026-10-16 · 담당자 확인 전

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/full.png) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

퀴즈·설문·제출·보상 청구에 해당하는 도메인 이미지와 10개 테이블의 컬럼·관계를 정리했습니다.

## 도메인 전체 ERD

[![미션 도메인 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/mission.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/domains/mission.png)

제공된 ERDCloud PNG를 원본 해상도로 잘라낸 이미지입니다. 겹치는 영역의 인접 도메인 표만 가렸으며, 도메인 내 테이블·문구·관계선은 다시 그리지 않았습니다. 이미지를 누르면 원본 크기로 열립니다. 아래 컬럼·관계 표는 전체 Flyway 적용 결과 기준이며, 캡처가 실제 DB 정의를 대체하지 않습니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`missions`](#missions) | 일회성 미션 기본 정보와 수행 조건 |
| [`mission_submissions`](#mission_submissions) | 사용자 미션 제출 결과와 요청 동일성 근거 |
| [`mission_quiz_questions`](#mission_quiz_questions) | 퀴즈 문항과 정답·진행 조건 |
| [`quiz_question_options`](#quiz_question_options) | 퀴즈 문항 선택지 |
| [`quiz_answers`](#quiz_answers) | 제출별 퀴즈 답변 |
| [`quiz_question_progress`](#quiz_question_progress) | 사용자별 퀴즈 문항 진행 기록 |
| [`survey_questions`](#survey_questions) | 설문 문항 |
| [`survey_question_options`](#survey_question_options) | 설문 선택지 |
| [`survey_answers`](#survey_answers) | 제출별 설문 답변 |
| [`mission_reward_claims`](#mission_reward_claims) | 미션 완료 보상 청구 |

## 테이블 관계

방향은 **부모 → 자식**입니다. `1:N`은 부모 1건에 자식 0..N건, `1:1`은 부모 1건에 자식 0..1건을 뜻합니다. 복합 FK는 구성 컬럼을 묶어 한 관계로 표시합니다. 자식 FK가 NULL 가능하면 부모 연결은 선택입니다. 사용자 관계선이 캡처에서 생략돼도 아래에는 실제 FK를 표시합니다. FK만으로 연쇄 삭제를 뜻하지 않습니다.

| 부모 → 자식 | 관계 | FK 컬럼: 자식 → 부모 | 자식에서 부모 연결 |
| --- | --- | --- | --- |
| [`reward_policies`](ERD-reward#reward_policies) → [`missions`](ERD-mission#missions) | 1:N | (`reward_policy_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`missions`](ERD-mission#missions) | 1:N | (`created_by`) → (`id`) | 필수 |
| [`missions`](ERD-mission#missions) → [`mission_submissions`](ERD-mission#mission_submissions) | 1:N | (`mission_id`) → (`id`) | 필수 |
| [`users`](ERD-user#users) → [`mission_submissions`](ERD-mission#mission_submissions) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`reward_policies`](ERD-reward#reward_policies) → [`mission_submissions`](ERD-mission#mission_submissions) | 1:N | (`reward_policy_id`) → (`id`) | 필수 |
| [`missions`](ERD-mission#missions) → [`mission_quiz_questions`](ERD-mission#mission_quiz_questions) | 1:N | (`mission_id`) → (`id`) | 필수 |
| [`mission_quiz_questions`](ERD-mission#mission_quiz_questions) → [`quiz_question_options`](ERD-mission#quiz_question_options) | 1:N | (`quiz_question_id`) → (`id`) | 필수 |
| [`mission_submissions`](ERD-mission#mission_submissions) → [`quiz_answers`](ERD-mission#quiz_answers) | 1:N | (`submission_id`, `mission_id`) → (`id`, `mission_id`) | 필수 |
| [`mission_quiz_questions`](ERD-mission#mission_quiz_questions) → [`quiz_answers`](ERD-mission#quiz_answers) | 1:N | (`quiz_question_id`, `mission_id`) → (`id`, `mission_id`) | 필수 |
| [`quiz_question_options`](ERD-mission#quiz_question_options) → [`quiz_answers`](ERD-mission#quiz_answers) | 1:N | (`selected_option_id`, `quiz_question_id`) → (`id`, `quiz_question_id`) | 선택 — NULL 가능: `selected_option_id` |
| [`users`](ERD-user#users) → [`quiz_question_progress`](ERD-mission#quiz_question_progress) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`mission_quiz_questions`](ERD-mission#mission_quiz_questions) → [`quiz_question_progress`](ERD-mission#quiz_question_progress) | 1:N | (`quiz_question_id`) → (`id`) | 필수 |
| [`quiz_answers`](ERD-mission#quiz_answers) → [`quiz_question_progress`](ERD-mission#quiz_question_progress) | 1:N | (`correct_answer_id`) → (`id`) | 필수 |
| [`missions`](ERD-mission#missions) → [`survey_questions`](ERD-mission#survey_questions) | 1:N | (`mission_id`) → (`id`) | 필수 |
| [`survey_questions`](ERD-mission#survey_questions) → [`survey_question_options`](ERD-mission#survey_question_options) | 1:N | (`survey_question_id`) → (`id`) | 필수 |
| [`mission_submissions`](ERD-mission#mission_submissions) → [`survey_answers`](ERD-mission#survey_answers) | 1:N | (`submission_id`, `mission_id`) → (`id`, `mission_id`) | 필수 |
| [`survey_questions`](ERD-mission#survey_questions) → [`survey_answers`](ERD-mission#survey_answers) | 1:N | (`survey_question_id`, `mission_id`) → (`id`, `mission_id`) | 필수 |
| [`survey_question_options`](ERD-mission#survey_question_options) → [`survey_answers`](ERD-mission#survey_answers) | 1:N | (`selected_option_id`, `survey_question_id`) → (`id`, `survey_question_id`) | 선택 — NULL 가능: `selected_option_id` |
| [`users`](ERD-user#users) → [`mission_reward_claims`](ERD-mission#mission_reward_claims) | 1:N | (`user_id`) → (`id`) | 필수 |
| [`reward_policies`](ERD-reward#reward_policies) → [`mission_reward_claims`](ERD-mission#mission_reward_claims) | 1:N | (`reward_policy_id`) → (`id`) | 필수 |
| [`missions`](ERD-mission#missions) → [`mission_reward_claims`](ERD-mission#mission_reward_claims) | 1:N | (`mission_id`) → (`id`) | 필수 |
| [`mission_submissions`](ERD-mission#mission_submissions) → [`mission_reward_claims`](ERD-mission#mission_reward_claims) | 1:N | (`mission_submission_id`) → (`id`) | 필수 |

다른 도메인에서 이 도메인을 참조하는 테이블: [`abuse_cases`](ERD-abuse#abuse_cases) · [`tickets`](ERD-ticket#tickets).

## 컬럼 설명

기준은 BE dev `88833cef`의 전체 Flyway 24개 적용 결과입니다. 기존 MySQL 메타데이터를 추출한 커밋 이후 마이그레이션 변경이 없음을 확인했습니다. 아래 SQL 링크는 해당 테이블의 최초 생성 위치이며, 후속 ALTER까지 적용한 최종 컬럼을 표에 적었습니다.

관련 마이그레이션: [V003__create_mission_tables.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql) · [V025__add_mission_submission_request_hash.sql](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V025__add_mission_submission_request_hash.sql)

[정의 원본 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/manifest.json)

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 표 아래에 표시합니다. 기본값 `—`는 별도의 비NULL 기본값이 없다는 뜻입니다. `TINYINT(1)`은 MySQL의 BOOLEAN 저장 타입이며 참/거짓은 1/0입니다. 물리 ENUM 허용값은 API에서 새로 사용할 상태를 확정하는 의미가 아닙니다.

### missions

일회성 미션 기본 정보와 수행 조건 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L5)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 미션 ID |
| `reward_policy_id` | `BINARY(16)` | FK | 불가 | — | 적용 보상 정책 ID |
| `created_by` | `BINARY(16)` | FK | 불가 | — | 등록 관리자 ID |
| `title` | `VARCHAR(200)` | — | 불가 | — | 미션 제목 |
| `description` | `TEXT` | — | 불가 | — | 상세 설명 |
| `mission_type` | `ENUM` | — | 불가 | — | SURVEY=설문 / QUIZ=퀴즈<br>물리 허용값: `SURVEY`, `QUIZ` |
| `starts_at` | `DATETIME(6)` | — | 불가 | — | 미션 운영 시작 시각 UTC |
| `ends_at` | `DATETIME(6)` | — | 불가 | — | 미션 운영 종료 시각 UTC |
| `status` | `ENUM` | — | 불가 | — | ACTIVE=운영 중 / ENDED=종료<br>물리 허용값: `ACTIVE`, `ENDED` |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `image_key` | `VARCHAR(500)` | — | 허용 | — | 미션 설명 이미지 한 개의 저장소 경로 |

<details>
<summary>CHECK 제약</summary>

- `chk_mission_dates`: ``(`ends_at` > `starts_at`)``

</details>

### mission_submissions

사용자 미션 제출 결과와 요청 동일성 근거 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L24)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 미션 제출 ID |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 미션 ID |
| `reward_policy_id` | `BINARY(16)` | FK | 불가 | — | 적용 보상 정책 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `is_completed` | `TINYINT(1)` | — | 불가 | — | true=완료 / false=미완료 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `request_hash` | `CHAR(64)` | — | 불가 | `` | 처음 요청(사용자·미션·답변)의 SHA-256 16진수. 재전송 본문 비교용 |

고유 제약: (`id`, `mission_id`)

### mission_quiz_questions

퀴즈 문항과 정답·진행 조건 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L38)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 퀴즈 문항 ID |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 퀴즈 미션 ID |
| `question_type` | `ENUM` | — | 불가 | — | OX / 단일 선택 / 단답형<br>물리 허용값: `OX`, `SINGLE_CHOICE`, `SHORT_ANSWER` |
| `question_text` | `TEXT` | — | 불가 | — | 문제 내용 |
| `display_order` | `INT` | — | 불가 | — | 문항 표시 순서 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `correct_answer` | `TEXT` | — | 허용 | — | 단답형 정답 하나 |

고유 제약: (`mission_id`, `display_order`) · (`id`, `mission_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_quiz_correct_answer`: ``(((`question_type` = _utf8mb4\'SHORT_ANSWER\') and (`correct_answer` is not null)) or ((`question_type` <> _utf8mb4\'SHORT_ANSWER\') and (`correct_answer` is null)))``

</details>

### quiz_question_options

퀴즈 문항 선택지 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L53)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 퀴즈 선택지 ID |
| `quiz_question_id` | `BINARY(16)` | FK | 불가 | — | 퀴즈 문항 ID |
| `option_text` | `TEXT` | — | 불가 | — | 선택지 내용 |
| `display_order` | `INT` | — | 불가 | — | 선택지 순서 |
| `is_correct` | `TINYINT(1)` | — | 불가 | — | 정답 여부 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`quiz_question_id`, `display_order`) · (`id`, `quiz_question_id`)

### quiz_answers

제출별 퀴즈 답변 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L66)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 문항 답변 및 채점 기록 ID |
| `submission_id` | `BINARY(16)` | FK | 불가 | — | 제출 요청 ID |
| `quiz_question_id` | `BINARY(16)` | FK | 불가 | — | 응답 문항 ID |
| `selected_option_id` | `BINARY(16)` | FK | 허용 | — | OX 및 단일 선택에서 필수, 단답형은 NULL |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 제출과 문항의 소속 미션 |
| `answer_text` | `TEXT` | — | 허용 | — | 단답형 입력, 선택형은 NULL |
| `is_correct` | `TINYINT(1)` | — | 불가 | — | 서버 채점 결과 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`submission_id`, `quiz_question_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_quiz_answer_shape`: ``((`selected_option_id` is not null) or (`answer_text` is not null))``

</details>

### quiz_question_progress

사용자별 퀴즈 문항 진행 기록 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L83)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 문항 정답 진행 ID |
| `quiz_question_id` | `BINARY(16)` | FK | 불가 | — | 정답으로 완료한 퀴즈 문항 ID |
| `correct_answer_id` | `BINARY(16)` | FK | 불가 | — | 정답 판정의 근거 답변 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`user_id`, `quiz_question_id`)

### survey_questions

설문 문항 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L96)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 설문 문항 ID |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 설문 미션 ID |
| `question_type` | `ENUM` | — | 불가 | — | 단일 선택 또는 자유 입력<br>물리 허용값: `SINGLE_CHOICE`, `FREE_TEXT` |
| `question_text` | `TEXT` | — | 불가 | — | 질문 내용 |
| `is_required` | `TINYINT(1)` | — | 불가 | — | 필수 응답 여부 |
| `display_order` | `INT` | — | 불가 | — | 문항 순서 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 마지막 수정 시각 UTC |

고유 제약: (`mission_id`, `display_order`) · (`id`, `mission_id`)

### survey_question_options

설문 선택지 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L111)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 설문 선택지 ID |
| `survey_question_id` | `BINARY(16)` | FK | 불가 | — | 단일 선택 설문 문항 ID |
| `option_text` | `TEXT` | — | 불가 | — | 선택지 내용 |
| `display_order` | `INT` | — | 불가 | — | 선택지 순서 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`survey_question_id`, `display_order`) · (`id`, `survey_question_id`)

### survey_answers

제출별 설문 답변 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L123)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 설문 응답 ID |
| `submission_id` | `BINARY(16)` | FK | 불가 | — | 최종 제출 ID |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 제출과 문항의 소속 미션 |
| `survey_question_id` | `BINARY(16)` | FK | 불가 | — | 설문 문항 ID |
| `selected_option_id` | `BINARY(16)` | FK | 허용 | — | 단일 선택 답변 |
| `answer_text` | `TEXT` | — | 허용 | — | 자유 입력 답변 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 응답 저장 시각 UTC |

고유 제약: (`submission_id`, `survey_question_id`)

### mission_reward_claims

미션 완료 보상 청구 · [SQL 생성 정의](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L138)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 미션 보상 지급 ID |
| `reward_policy_id` | `BINARY(16)` | FK | 불가 | — | 적용 미션 보상 정책 ID |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 완료 미션 ID |
| `mission_submission_id` | `BINARY(16)` | FK | 불가 | — | 최종 완료 근거 제출 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 보상 대상 사용자 ID |
| `source_key` | `VARCHAR(160)` | — | 불가 | — | 사용자별 미션 보상 식별 키 |
| `ticket_count` | `INT` | — | 불가 | — | 실제 지급 수량 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 보상 지급 이력 생성 시각 UTC |

고유 제약: (`id`, `user_id`) · (`user_id`, `mission_id`)

<details>
<summary>CHECK 제약</summary>

- `chk_mission_claim_ticket`: ``(`ticket_count` = 1)``

</details>

[← 출석](ERD-attendance) · [ERD 목록](ERD) · [게임 →](ERD-game)
