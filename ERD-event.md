# 이벤트·응모 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

이벤트·경품·응모자·응모 요청·배너에 해당하는 테이블입니다. 아래 이미지는 제공된 ERD에서 직접 캡처했으며, 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`events`](#events) | 이벤트 기본 정보와 응모 조건 |
| [`event_prizes`](#event_prizes) | 이벤트별 경품·등수·당첨 인원 |
| [`event_participants`](#event_participants) | 이벤트별 응모자와 자격 상태 |
| [`event_entries`](#event_entries) | 개별 응모 요청과 처리 결과 |
| [`banners`](#banners) | 이벤트 배너와 노출 순서 |

## events

[![events ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/events.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/events.png)

## event_prizes

[![event_prizes ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/event_prizes.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/event_prizes.png)

## event_participants

[![event_participants ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/event_participants.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/event_participants.png)

## event_entries

[![event_entries ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/event_entries.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/event_entries.png)

## banners

[![banners ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/banners.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/banners.png)

[← 사용자](ERD-user) · [ERD 목록](ERD) · [출석 →](ERD-attendance)
