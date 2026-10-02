# 추첨·발표 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

추첨 실행·후보·결과·당첨·발표에 해당하는 테이블입니다. 아래 이미지는 제공된 ERD에서 직접 캡처했으며, 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`draw_runs`](#draw_runs) | 추첨 실행과 조건 스냅샷 |
| [`draw_candidates`](#draw_candidates) | 실행별 후보·가중치 스냅샷 |
| [`draw_results`](#draw_results) | 경품별 추첨 결과와 빈 자리 |
| [`current_awards`](#current_awards) | 현재 유효한 당첨 |
| [`award_cancellations`](#award_cancellations) | 당첨 취소와 대체 추첨 연결 |
| [`publications`](#publications) | 추첨 결과 발표 이력 |

## draw_runs

[![draw_runs ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/draw_runs.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/draw_runs.png)

## draw_candidates

[![draw_candidates ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/draw_candidates.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/draw_candidates.png)

## draw_results

[![draw_results ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/draw_results.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/draw_results.png)

## current_awards

[![current_awards ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/current_awards.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/current_awards.png)

## award_cancellations

[![award_cancellations ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/award_cancellations.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/award_cancellations.png)

## publications

[![publications ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/publications.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/publications.png)

[← 어뷰징 검토](ERD-abuse) · [ERD 목록](ERD) · [알림 →](ERD-notification)
