# 미션 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

퀴즈·설문·제출·보상 기록에 해당하는 테이블입니다. 아래 이미지는 제공된 ERD에서 직접 캡처했으며, 누르면 원본 크기로 열립니다.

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

## missions

[![missions ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/missions.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/missions.png)

## mission_submissions

[![mission_submissions ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/mission_submissions.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/mission_submissions.png)

## mission_reward_claims

[![mission_reward_claims ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/mission_reward_claims.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/mission_reward_claims.png)

## mission_quiz_questions

[![mission_quiz_questions ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/mission_quiz_questions.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/mission_quiz_questions.png)

## quiz_question_options

[![quiz_question_options ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/quiz_question_options.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/quiz_question_options.png)

## quiz_answers

[![quiz_answers ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/quiz_answers.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/quiz_answers.png)

## quiz_question_progress

[![quiz_question_progress ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/quiz_question_progress.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/quiz_question_progress.png)

## survey_questions

[![survey_questions ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/survey_questions.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/survey_questions.png)

## survey_question_options

[![survey_question_options ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/survey_question_options.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/survey_question_options.png)

## survey_answers

[![survey_answers ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/survey_answers.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/survey_answers.png)

[← 출석](ERD-attendance) · [ERD 목록](ERD) · [게임 →](ERD-game)
