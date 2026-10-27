# GETDDO ERD

정리: Codex · 갱신일: 2026-10-27 · 담당자 확인 전

README의 **11개 도메인·46개 테이블** 구성을 기준으로 정리했습니다. 테이블 수는 현재 Flyway의 `CREATE TABLE` 정의 46개와 대조했습니다. 과거 메타데이터의 397개 컬럼·96개 FK는 최신 전체 집계로 표시하지 않습니다. 이번 갱신에서는 MySQL을 새로 기동하거나 메타데이터를 재추출하지 않았습니다.

[백엔드 README](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/README.md#erd) · [전체 이미지](https://raw.githubusercontent.com/Uplus-GETDDO/getddo-be/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/assets/erd-2026-10-23.png) · [Flyway](https://github.com/Uplus-GETDDO/getddo-be/tree/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration/)

## 기준 자료

- 전체 이미지는 최신 README와 같은 `erd-2026-10-23.png`를 사용합니다. 이미지보다 이후의 변경은 현재 Flyway와 표 설명을 우선합니다.
- 도메인별 2026-10-16·23 캡처와 JSON은 과거 스냅샷으로 보존합니다. 현재 설명과 혼동하지 않게 각 페이지에 후속 변경을 표시합니다.
- V028의 배너 이벤트 연결·카탈로그 잠금, V029의 플래티넘, V030의 응모 차단 이력, V031의 상세 이미지와 V032~V036의 조회 인덱스를 반영했습니다.
- 이미지의 선·배치가 실제 FK·NULL·CHECK·인덱스를 대체하지 않습니다. 적용된 전체 Flyway가 물리 정의의 기준입니다.

## 도메인별 ERD

| 도메인 | 테이블 수 | 내용 |
| --- | ---: | --- |
| [사용자](ERD-user) | 1 | 사용자 정보·역할·멤버십 |
| [이벤트·응모](ERD-event) | 6 | 이벤트·경품·응모자·응모 요청·배너·배너 카탈로그 잠금 |
| [출석](ERD-attendance) | 5 | 일일·연속 출석과 보상 청구 |
| [미션](ERD-mission) | 10 | 퀴즈·설문·제출·보상 청구 |
| [게임](ERD-game) | 6 | 게임·플레이·통계·보상·플레이 검증 근거 |
| [보상 정책](ERD-reward) | 1 | 출석·미션·게임 보상 정책과 적용 기간 |
| [응모권](ERD-ticket) | 2 | 응모권 한 장의 현재 상태와 처리 이력 |
| [응모 차단 이력](ERD-abuse) | 1 | 자동 일시 차단의 최초 시각·종료 예정 시각·판정 근거 |
| [추첨·발표](ERD-drawing) | 11 | 추첨 실행·후보·결과·확인·공개 버전과 실패 이력 |
| [알림](ERD-notification) | 2 | 알림 생성 작업과 사용자 알림 |
| [감사 로그](ERD-audit) | 1 | 변경 행위와 변경 전후 데이터 |

## 전체 ERD

[![GETDDO 전체 ERD](https://raw.githubusercontent.com/Uplus-GETDDO/getddo-be/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/assets/erd-2026-10-23.png)](https://raw.githubusercontent.com/Uplus-GETDDO/getddo-be/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/assets/erd-2026-10-23.png)

이미지를 누르면 원본 크기로 열립니다. 도메인별 과거 캡처·JSON의 기준일과 현재 표의 후속 변경을 구분합니다.
