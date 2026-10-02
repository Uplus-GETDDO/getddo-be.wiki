# 응모권 ERD

정리: Codex (담당자 확인 전) · 작성일: 2026-10-02 · 상태: 검토 대기

[ERD 목록](ERD) · [전체 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/full.png) · [ERDCloud](https://www.erdcloud.com/d/vuDvgmGQcvHf6f6g9)

지갑·원장·배분·반환·회수에 해당하는 테이블입니다. 아래 이미지는 제공된 ERD에서 직접 캡처했으며, 누르면 원본 크기로 열립니다.

## 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| [`ticket_wallets`](#ticket_wallets) | 사용자별 만료월 지갑과 잔액 |
| [`ticket_ledger`](#ticket_ledger) | 응모권 거래 원장 |
| [`ticket_ledger_allocations`](#ticket_ledger_allocations) | 거래별 응모권 지급 출처와 배분 수량 |
| [`ticket_refund_jobs`](#ticket_refund_jobs) | 응모권 반환 작업과 재시도 상태 |
| [`ticket_recovery_targets`](#ticket_recovery_targets) | 부정 획득분 회수 결정과 근거 |

## ticket_wallets

[![ticket_wallets ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_wallets.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_wallets.png)

## ticket_ledger

[![ticket_ledger ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_ledger.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_ledger.png)

## ticket_ledger_allocations

[![ticket_ledger_allocations ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_ledger_allocations.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_ledger_allocations.png)

## ticket_refund_jobs

[![ticket_refund_jobs ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_refund_jobs.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_refund_jobs.png)

## ticket_recovery_targets

[![ticket_recovery_targets ERD 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_recovery_targets.png)](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/erd-2026-10-02/ticket_recovery_targets.png)

[← 보상 정책](ERD-reward) · [ERD 목록](ERD) · [어뷰징 검토 →](ERD-abuse)
