# GETDDO ERD

정리: Codex · 갱신일: 2026-10-23 · 담당자 확인 전

도메인을 선택하면 전체 ERD 이미지와 테이블별 컬럼·키·관계를 확인할 수 있습니다. **11개 도메인 · 45개 테이블 · 397개 컬럼 · 96개 FK 제약**은 2026-10-16 표의 집계입니다. 이번에는 전체 이미지와 이벤트·응모 이미지를 교체하고, 이벤트 표에 V031의 `detail_image_key`를 추가했습니다. 전체 메타데이터 집계는 재실행하지 않았습니다.

[백엔드 README](https://github.com/Uplus-GETDDO/getddo-be/tree/dev#erd) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9) · [전체 원본 이미지](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-23/full.png)

## 기준 자료

- 이미지: 2026-10-23에 제공된 ERDCloud 내보내기 PNG, **8030×4692**. 이벤트·응모 이미지는 이번 원본에서 분리했고, 다른 도메인 이미지는 기존 2026-10-16 자료를 유지합니다.
- 컬럼·제약: BE dev `88833cef`의 전체 Flyway 24개 적용 결과. 기존 메타데이터 스냅샷이며, 이벤트·응모 페이지의 V031 보완은 별도로 표시했습니다.
- 캡처는 배치·관계를 살펴보는 자료이며 실제 컬럼·키·NULL·기본값의 기준은 각 페이지의 Flyway 표입니다. DBML의 후속 변경 누락을 그대로 옮기지 않았습니다.
- 사용자 관계선은 캡처에서 생략될 수 있습니다. 컬럼·관계 표에는 실제 사용자 FK와 복합 FK를 모두 표시합니다.
- [기존 정의 스냅샷 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-16/schema.json) · [이미지·버전 정보](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-23/manifest.json)

## 도메인별 ERD

| 도메인 | 테이블 수 | 내용 |
| --- | ---: | --- |
| [사용자](ERD-user) | 1 | 사용자 정보·역할·멤버십 |
| [이벤트·응모](ERD-event) | 5 | 이벤트·경품·응모자·응모 요청·배너 |
| [출석](ERD-attendance) | 5 | 일일·연속 출석과 보상 청구 |
| [미션](ERD-mission) | 10 | 퀴즈·설문·제출·보상 청구 |
| [게임](ERD-game) | 6 | 게임·플레이·통계·보상·플레이 검증 근거 |
| [보상 정책](ERD-reward) | 1 | 출석·미션·게임 보상 정책과 적용 기간 |
| [응모권](ERD-ticket) | 2 | 응모권 한 장의 현재 상태와 처리 이력 |
| [어뷰징 검토](ERD-abuse) | 1 | 응모권 지급 전 차단·탐지 근거 |
| [추첨·발표](ERD-drawing) | 11 | 추첨 실행·후보·결과·확인·공개 버전과 실패 이력 |
| [알림](ERD-notification) | 2 | 알림 생성 작업과 사용자 알림 |
| [감사 로그](ERD-audit) | 1 | 변경 행위와 변경 전후 데이터 |

## 전체 ERD

[![GETDDO 전체 ERD](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-23/full.png)](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/erd-2026-10-23/full.png)

이미지를 누르면 원본 크기로 열립니다. 이전 2026-10-02 이미지 파일은 이력 자료로 보존합니다.
