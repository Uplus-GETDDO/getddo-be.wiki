# 출석 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

일일·연속 출석과 보상 기록에 해당하는 테이블입니다. 아래 이미지는 제공된 ERD에서 직접 캡처했으며, 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`attendances`](#attendances) | 사용자별 일일 출석 기록 |
| [`attendance_streaks`](#attendance_streaks) | 사용자별 월간 연속 출석 상태 |
| [`attendance_streak_policy_sets`](#attendance_streak_policy_sets) | 적용월별 연속 출석 정책 묶음 |
| [`attendance_streak_policies`](#attendance_streak_policies) | 연속 출석 단계와 보상 수량 |
| [`attendance_reward_claims`](#attendance_reward_claims) | 출석 보상 지급 기록 |

## attendances

[![attendances ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendances.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendances.png)

## attendance_streaks

[![attendance_streaks ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendance_streaks.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendance_streaks.png)

## attendance_streak_policy_sets

[![attendance_streak_policy_sets ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendance_streak_policy_sets.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendance_streak_policy_sets.png)

## attendance_streak_policies

[![attendance_streak_policies ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendance_streak_policies.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendance_streak_policies.png)

## attendance_reward_claims

[![attendance_reward_claims ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendance_reward_claims.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/attendance_reward_claims.png)

[← 이벤트·응모](ERD-event) · [ERD 목록](ERD) · [미션 →](ERD-mission)
