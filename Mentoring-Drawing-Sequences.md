# 추첨 확정과 공개를 분리한 상세 처리 흐름

- 담당자 / 범위: 석종수 / 추첨·결과 공개
- 작성: Codex 보조 — README에 게시된 시퀀스 다이어그램 이동, 검토 대기
- 작성일: 2026-10-16
- 관련 작업: [README 멘토링 구성 PR #109](https://github.com/Uplus-GETDDO/getddo-be/pull/109)
- 이동 원본: [README 기준 커밋 25754f8e](https://github.com/Uplus-GETDDO/getddo-be/blob/25754f8eeb7f33365311f3da319664e1f7faa8a5/README.md)
- 단일 발표 요청의 구현 기준: [GD-199 PR #108](https://github.com/Uplus-GETDDO/getddo-be/pull/108), `65889fc`. 작성 시점 미병합이며 README 브랜치의 구현 완료와 구분한다.

## 요약

README에는 발표용 큰 흐름을 두고, 이 문서는 자동 추첨의 입력 고정·결과 확정과 관리자 검토·재추첨·최초 공개의 상세 호출을 설명한다. 실행 소유권 관리 등 일부 중간 호출은 생략한 설명용 시퀀스다.

마감 5분 후 자동으로 진행하는 추첨과 관리자의 명시적인 결과 공개는 서로 다른 단계다. 정합성 검사 API는 검토를 돕는 별도 기능이며, 단일 발표 요청 전에 반드시 호출해야 하는 사전 확인 API를 뜻하지 않는다.

공용 정책은 [getddo-spec의 추첨 규칙](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/02-domain/drawing.md)을 원본으로 사용한다. 이 문서는 구현 설명을 이동한 것으로 공용 정책을 새로 확정하거나 테스트·배포 완료를 추가로 주장하지 않는다.

[README의 도메인별 수행 경과](https://github.com/Uplus-GETDDO/getddo-be/blob/docs/GD-212/README.md#프로젝트-수행-경과) · [멘토링 안내](Mentoring) · [전체 아키텍처](Mentoring-Architecture)

## 자동 추첨과 결과 확정

아래는 주요 호출과 저장 경계를 나타낸 그림이다. 실행 소유권 관리 등 일부 중간 호출은 생략했다.

```mermaid
sequenceDiagram
    autonumber
    participant W as 자동 추첨 워커
    participant S as DrawSnapshotService
    participant E as DrawExecutionService
    participant P as 입력 준비 서비스
    participant C as DrawConfirmationService
    participant A as DrawingSelectionService
    participant DB as MySQL

    W->>S: 마감 5분이 지난 이벤트의 최초 실행 등록
    S->>DB: 이벤트 FOR UPDATE
    S->>DB: 기존 최초 실행 조회 또는 PREPARING 등록
    S-->>W: 등록 커밋 후 runId 반환

    W->>E: execute(runId)
    E->>E: 실행 소유권 확보
    E->>P: 입력 준비
    P->>DB: 이벤트·실행 잠금 후 응모·USE 이력 조회
    P->>P: 실제 장수·등급·소유자·중복 검증

    alt 응모자 없음
        P->>DB: NO_ENTRIES와 이벤트 종료 상태 저장
        P-->>E: 정상 종료
    else 후보 있음
        P->>DB: 후보·실행별 연결·조건 저장, READY 커밋
        E->>C: 고정 입력으로 결과 확정
        C->>DB: 이벤트·실행 잠금 및 기존 결과 확인
        alt 이미 CONFIRMED
            DB-->>C: 저장된 결과
        else 미확정
            C->>A: 후보·가중치·경품 자리 전달
            A->>A: 상위 등수부터 선정하고 당첨 후보 제거
            A-->>C: 당첨·미충원 결과
            C->>C: 자리·인원·후보·선정 순서 검증
            C->>DB: 결과·CONFIRMED·최초 이벤트 상태 함께 저장
        end
    end
```

## 관리자 검토와 재추첨 및 최초 공개

```mermaid
sequenceDiagram
    autonumber
    participant A as 관리자
    participant I as 조회·검증 서비스
    participant R as 취소·재추첨 서비스
    participant P as 결과 공개 서비스
    participant DB as MySQL
    participant U as 사용자

    A->>I: 후보·가중치·조건·결과 조회
    I->>DB: 저장된 스냅샷과 결과 조회
    I-->>A: 검토 자료

    opt 정합성 검사 요청
        A->>I: POST /draws/{drawId}/checks
        I->>DB: 항목별 검사 후 draw_checks 추가
        I-->>A: 전체·항목별 통과 여부
    end

    opt 개별 당첨 취소
        A->>R: 당첨 결과 ID·사유·멱등 키
        R->>DB: 취소 이력과 연결 재추첨 실행 함께 등록
        R->>R: 최초 후보·가중치로 빈 자리만 재추첨
        R->>DB: 새 실행 결과 저장, 기존 결과 유지
        R-->>A: 재추첨 결과
    end

    A->>P: 검토한 최신 runId로 발표 요청
    P->>DB: 이벤트 잠금 후 최신 명단·확정 상태 검증
    alt 검토 이후 명단 변경 또는 미확정 실행 존재
        P-->>A: 발표 거절
    else 공개 가능
        P->>DB: 실행별 확인·전체 공개 명단·상태·알림 작업 함께 저장
        P-->>A: 공개 결과
    end

    U->>P: 공개 명단·본인 결과 조회
    P->>DB: 실제 공개 버전 조회
    P-->>U: 마스킹한 명단·본인 당첨 여부
```

## 검증 범위

이번 작업에서는 README의 시퀀스 두 개를 내용 변경 없이 이동하고 README를 간단한 흐름도로 교체했다. 다이어그램 이동 전후 동일성, Mermaid 분기·참여자 구조와 문서 링크를 검사하며 백엔드 테스트·빌드는 재실행하지 않는다. 기능 검증 기록과 기준 코드는 README의 테스트 결과와 연결한 PR을 따른다.

## 관련 자료

- [후보·결과 저장](https://github.com/Uplus-GETDDO/getddo-be/blob/65889fc6e76d0ed090e05324d81c90be431c0176/docs/03-database/drawing-selection-storage.md)
- [관리자 조회·정합성 검증](https://github.com/Uplus-GETDDO/getddo-be/blob/65889fc6e76d0ed090e05324d81c90be431c0176/docs/02-api/admin-draw-inspection.md)
- [공개 버전과 확인 근거 저장](https://github.com/Uplus-GETDDO/getddo-be/blob/65889fc6e76d0ed090e05324d81c90be431c0176/docs/03-database/draw-publication-storage.md)
- [추첨 실패 복구](https://github.com/Uplus-GETDDO/getddo-be/blob/65889fc6e76d0ed090e05324d81c90be431c0176/docs/06-runbook/draw-execution-recovery.md)
