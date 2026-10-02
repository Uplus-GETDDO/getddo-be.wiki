# GETDDO ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

도메인을 선택하면 해당 도메인의 전체 ERD와 테이블별 컬럼 표를 볼 수 있습니다. 11개 도메인, 41개 테이블, 395개 컬럼을 정리했습니다.

[백엔드 README](https://github.com/GETDDO/getddo-be/tree/dev#erd) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9) · [전체 원본 이미지](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png)

## 도메인별 ERD

| 도메인 | 테이블 수 | 내용 |
| --- | ---: | --- |
| [사용자](ERD-user) | 1 | 사용자 정보·역할·멤버십 |
| [이벤트·응모](ERD-event) | 5 | 이벤트·경품·응모자·응모 요청·배너 |
| [출석](ERD-attendance) | 5 | 일일·연속 출석과 보상 기록 |
| [미션](ERD-mission) | 10 | 퀴즈·설문·제출·보상 기록 |
| [게임](ERD-game) | 4 | 게임·플레이·통계·보상 기록 |
| [보상 정책](ERD-reward) | 1 | 출석·미션·게임의 보상 정책 |
| [응모권](ERD-ticket) | 5 | 지갑·원장·배분·반환·회수 |
| [어뷰징 검토](ERD-abuse) | 1 | 의심 행위 탐지와 관리자 검토 |
| [추첨·발표](ERD-drawing) | 6 | 추첨 실행·후보·결과·당첨·발표 |
| [알림](ERD-notification) | 2 | 알림 생성 작업과 사용자 알림 |
| [감사 로그](ERD-audit) | 1 | 변경 행위와 변경 전후 데이터 |

## 전체 ERD

[![GETDDO 전체 ERD](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png)
