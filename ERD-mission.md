# 미션 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

퀴즈·설문·제출·보상 기록에 해당하는 전체 ERD와 테이블별 컬럼을 정리했습니다.

## 도메인 전체 ERD

[![미션 도메인 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/mission.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/domains/mission.png)

제공된 ERD의 도메인 영역입니다. 인접한 다른 도메인의 표는 제외했으며, 이미지를 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`missions`](#missions) | 퀴즈·설문 미션과 운영 기간 |
| [`mission_submissions`](#mission_submissions) | 미션 제출과 완료 판정 |
| [`mission_reward_claims`](#mission_reward_claims) | 미션 보상 지급 기록 |
| [`mission_quiz_questions`](#mission_quiz_questions) | 퀴즈 문항과 정답 |
| [`quiz_question_options`](#quiz_question_options) | 퀴즈 선택지 |
| [`quiz_answers`](#quiz_answers) | 제출별 퀴즈 답변과 채점 결과 |
| [`quiz_question_progress`](#quiz_question_progress) | 사용자별 퀴즈 문항 완료 상태 |
| [`survey_questions`](#survey_questions) | 설문 문항 |
| [`survey_question_options`](#survey_question_options) | 설문 선택지 |
| [`survey_answers`](#survey_answers) | 제출별 설문 답변 |

## 컬럼 설명

컬럼·키·NULL·기본값은 [Flyway SQL](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql)과 [DBML](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/docs/03-database/schema.dbml) 기준입니다. 기준 커밋: `ff7e31b`.

`PK`는 기본 키, `FK`는 외래 키, `UQ`는 단일 컬럼 고유 키입니다. 복합 고유 키는 각 표 아래에 따로 표시합니다. 기본값의 `—`는 명시된 기본값이 없다는 뜻입니다.

### missions

퀴즈·설문 미션과 운영 기간 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L4)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 미션 ID |
| `reward_policy_id` | `BINARY(16)` | FK | 불가 | — | 적용 보상 정책 ID |
| `created_by` | `BINARY(16)` | FK | 불가 | — | 등록 관리자 ID |
| `title` | `VARCHAR(200)` | — | 불가 | — | 미션 제목 |
| `description` | `TEXT` | — | 불가 | — | 상세 설명 |
| `mission_type` | `ENUM` | — | 불가 | — | SURVEY=설문 / QUIZ=퀴즈<br>허용값: `SURVEY`, `QUIZ` |
| `starts_at` | `DATETIME(6)` | — | 불가 | — | 미션 운영 시작 시각 UTC |
| `ends_at` | `DATETIME(6)` | — | 불가 | — | 미션 운영 종료 시각 UTC |
| `status` | `ENUM` | — | 불가 | — | DRAFT=작성 중 / ACTIVE=운영 중 / ENDED=종료<br>허용값: `DRAFT`, `ACTIVE`, `ENDED` |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 수정 시각 UTC |
| `image_key` | `VARCHAR(500)` | — | 허용 | — | 미션 설명 이미지 한 개의 저장소 경로 |

외래 키:

- (`reward_policy_id`) → [`reward_policies`](ERD-reward#reward_policies) (`id`)
- (`created_by`) → [`users`](ERD-user#users) (`id`)

### mission_submissions

미션 제출과 완료 판정 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L23)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 미션 제출 ID |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 미션 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `reward_policy_id` | `BINARY(16)` | FK | 불가 | — | 적용 보상 정책 ID |
| `idempotency_key` | `VARCHAR(100)` | — | 불가 | — | 동일 요청 중복 처리 방지 키 |
| `received_at` | `DATETIME(6)` | — | 불가 | — | 서버 수신 시각 UTC. 시작 이상 종료 미만 인정 |
| `is_completed` | `BOOLEAN` | — | 불가 | — | true=완료 / false=미완료 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`user_id`, `mission_id`, `idempotency_key`) · (`id`, `mission_id`)

외래 키:

- (`mission_id`) → [`missions`](ERD-mission#missions) (`id`)
- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`reward_policy_id`) → [`reward_policies`](ERD-reward#reward_policies) (`id`)

### mission_reward_claims

미션 보상 지급 기록 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L40)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 미션 보상 지급 ID |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 보상 대상 사용자 ID |
| `reward_policy_id` | `BINARY(16)` | FK | 불가 | — | 적용 미션 보상 정책 ID |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 완료 미션 ID |
| `mission_submission_id` | `BINARY(16)` | FK | 불가 | — | 최종 완료 근거 제출 ID |
| `source_key` | `VARCHAR(160)` | — | 불가 | — | 사용자별 미션 보상 식별 키. 정책 변경으로 보상 재지급 안 함 |
| `ticket_count` | `INT` | — | 불가 | — | 실제 지급 수량 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 보상 지급 이력 생성 시각 UTC |

고유 제약: (`user_id`, `mission_id`)

외래 키:

- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`reward_policy_id`) → [`reward_policies`](ERD-reward#reward_policies) (`id`)
- (`mission_id`) → [`missions`](ERD-mission#missions) (`id`)
- (`mission_submission_id`) → [`mission_submissions`](ERD-mission#mission_submissions) (`id`)

### mission_quiz_questions

퀴즈 문항과 정답 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L58)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 퀴즈 문항 ID. 기존 임시 Key 교체 |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 퀴즈 미션 ID. 한 미션에 여러 문항 |
| `question_type` | `ENUM` | — | 불가 | — | OX / 단일 선택 / 단답형<br>허용값: `OX`, `SINGLE_CHOICE`, `SHORT_ANSWER` |
| `question_text` | `TEXT` | — | 불가 | — | 문제 내용 |
| `display_order` | `INT` | — | 불가 | — | 문항 표시 순서 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `correct_answer` | `TEXT` | — | 허용 | — | 단답형 정답 하나. 단답형 필수, OX·단일 선택 NULL. 앞뒤 공백 제거·영문 대소문자 무시·내부 공백 유지 |

고유 제약: (`mission_id`, `display_order`) · (`id`, `mission_id`)

외래 키:

- (`mission_id`) → [`missions`](ERD-mission#missions) (`id`)

### quiz_question_options

퀴즈 선택지 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L76)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 퀴즈 선택지 ID |
| `quiz_question_id` | `BINARY(16)` | FK | 불가 | — | 퀴즈 문항 ID |
| `option_text` | `TEXT` | — | 불가 | — | 선택지 내용. OX는 O와 X 두 행 |
| `display_order` | `INT` | — | 불가 | — | 선택지 순서 |
| `is_correct` | `BOOLEAN` | — | 불가 | — | 정답 여부. OX 및 단일 선택은 정답 한 개. 공개 API에서 제외 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`quiz_question_id`, `display_order`) · (`id`, `quiz_question_id`)

외래 키:

- (`quiz_question_id`) → [`mission_quiz_questions`](ERD-mission#mission_quiz_questions) (`id`)

### quiz_answers

제출별 퀴즈 답변과 채점 결과 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L89)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 문항 답변 및 채점 기록 ID |
| `submission_id` | `BINARY(16)` | FK | 불가 | — | 제출 요청 ID. 서버 수신 시각과 멱등 키는 제출에 보존 |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 제출과 문항의 소속 미션 |
| `quiz_question_id` | `BINARY(16)` | FK | 불가 | — | 응답 문항 ID |
| `selected_option_id` | `BINARY(16)` | FK | 허용 | — | OX 및 단일 선택에서 필수, 단답형은 NULL |
| `answer_text` | `TEXT` | — | 허용 | — | 단답형 입력, 선택형은 NULL |
| `is_correct` | `BOOLEAN` | — | 불가 | — | 서버 채점 결과. 오답은 재도전 가능 |
| `graded_at` | `DATETIME(6)` | — | 불가 | — | 서버 채점 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`submission_id`, `quiz_question_id`)

외래 키:

- (`submission_id`, `mission_id`) → [`mission_submissions`](ERD-mission#mission_submissions) (`id`, `mission_id`)
- (`quiz_question_id`, `mission_id`) → [`mission_quiz_questions`](ERD-mission#mission_quiz_questions) (`id`, `mission_id`)
- (`selected_option_id`, `quiz_question_id`) → [`quiz_question_options`](ERD-mission#quiz_question_options) (`id`, `quiz_question_id`)

### quiz_question_progress

사용자별 퀴즈 문항 완료 상태 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L109)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `user_id` | `BINARY(16)` | FK | 불가 | — | 사용자 ID |
| `quiz_question_id` | `BINARY(16)` | FK | 불가 | — | 정답으로 완료한 퀴즈 문항 ID |
| `correct_answer_id` | `BINARY(16)` | FK | 불가 | — | 정답 판정의 근거 답변 ID |
| `completed_at` | `DATETIME(6)` | — | 불가 | — | 문항 정답 확정 시각 UTC |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `id` | `BINARY(16)` | PK | 불가 | — | 문항 정답 진행 ID |

고유 제약: (`user_id`, `quiz_question_id`)

외래 키:

- (`user_id`) → [`users`](ERD-user#users) (`id`)
- (`quiz_question_id`) → [`mission_quiz_questions`](ERD-mission#mission_quiz_questions) (`id`)
- (`correct_answer_id`) → [`quiz_answers`](ERD-mission#quiz_answers) (`id`)

### survey_questions

설문 문항 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L123)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 설문 문항 ID |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 설문 미션 ID |
| `question_type` | `ENUM` | — | 불가 | — | 단일 선택 또는 자유 입력<br>허용값: `SINGLE_CHOICE`, `FREE_TEXT` |
| `question_text` | `TEXT` | — | 불가 | — | 질문 내용 |
| `is_required` | `BOOLEAN` | — | 불가 | — | 필수 응답 여부 |
| `display_order` | `INT` | — | 불가 | — | 문항 순서 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |
| `updated_at` | `DATETIME(6)` | — | 불가 | — | 마지막 수정 시각 UTC |

고유 제약: (`mission_id`, `display_order`) · (`id`, `mission_id`)

외래 키:

- (`mission_id`) → [`missions`](ERD-mission#missions) (`id`)

### survey_question_options

설문 선택지 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L138)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 설문 선택지 ID |
| `survey_question_id` | `BINARY(16)` | FK | 불가 | — | 단일 선택 설문 문항 ID |
| `option_text` | `TEXT` | — | 불가 | — | 선택지 내용 |
| `display_order` | `INT` | — | 불가 | — | 선택지 순서 |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 생성 시각 UTC |

고유 제약: (`survey_question_id`, `display_order`) · (`id`, `survey_question_id`)

외래 키:

- (`survey_question_id`) → [`survey_questions`](ERD-mission#survey_questions) (`id`)

### survey_answers

제출별 설문 답변 · [SQL 정의](https://github.com/GETDDO/getddo-be/blob/ff7e31b38afd0ce2708b078bfaa42c0e5f2e9ae2/storage/db/src/main/resources/db/migration/mission/V003__create_mission_tables.sql#L150)

| 컬럼 | 타입 | 키 | NULL 허용 | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BINARY(16)` | PK | 불가 | — | 설문 응답 ID |
| `submission_id` | `BINARY(16)` | FK | 불가 | — | 최종 제출 ID |
| `mission_id` | `BINARY(16)` | FK | 불가 | — | 제출과 문항의 소속 미션 |
| `survey_question_id` | `BINARY(16)` | FK | 불가 | — | 설문 문항 ID |
| `selected_option_id` | `BINARY(16)` | FK | 허용 | — | 단일 선택 답변. 자유 입력이면 NULL |
| `answer_text` | `TEXT` | — | 허용 | — | 자유 입력 답변. 단일 선택이면 NULL |
| `created_at` | `DATETIME(6)` | — | 불가 | — | 응답 저장 시각 UTC |

고유 제약: (`submission_id`, `survey_question_id`)

외래 키:

- (`submission_id`, `mission_id`) → [`mission_submissions`](ERD-mission#mission_submissions) (`id`, `mission_id`)
- (`survey_question_id`, `mission_id`) → [`survey_questions`](ERD-mission#survey_questions) (`id`, `mission_id`)
- (`selected_option_id`, `survey_question_id`) → [`survey_question_options`](ERD-mission#survey_question_options) (`id`, `survey_question_id`)

[← 출석](ERD-attendance) · [ERD 목록](ERD) · [게임 →](ERD-game)
