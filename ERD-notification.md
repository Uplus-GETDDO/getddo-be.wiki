# 알림 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

알림 생성 작업과 사용자 알림에 해당하는 테이블입니다. 아래 이미지는 제공된 ERD에서 직접 캡처했으며, 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`notification_jobs`](#notification_jobs) | 알림 생성 작업과 재시도 상태 |
| [`notifications`](#notifications) | 사용자 알림과 읽음·모의 발송 상태 |

## notification_jobs

[![notification_jobs ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/notification_jobs.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/notification_jobs.png)

## notifications

[![notifications ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/notifications.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/notifications.png)

[← 추첨·발표](ERD-drawing) · [ERD 목록](ERD) · [감사 로그 →](ERD-audit)
