# GETDDO 멘토링 안내

- 작성: Codex / 박지훈 검토용
- 기준: 2026-10-16 KST, dev `15f2d95c`
- 관련 작업: [GD-212](https://ureca4.atlassian.net/browse/GD-212)
- 검토 상태: 담당자 확인 전. 게시 여부와 기능 완료 여부는 구분한다.

[멘토링 순서](Mentoring) · [아키텍처](Mentoring-Architecture) · [기능별 설명](Mentoring-Features) · [테스트 결과](Mentoring-Tests)

## 설명 순서

| 순서 | 주제 | 설명할 질문 | 자료 |
| --- | --- | --- | --- |
| 1 | 소개 | 어떤 서비스를 만들며 무엇의 정합성을 보장하는가? | 아래 서비스 흐름 |
| 2 | ERD | 응모권·참여자·응모 시도·추첨·공개 기록은 어떻게 연결되는가? | [전체·도메인별 ERD](ERD), 원격 Flyway |
| 3 | 전체 아키텍처 | 어떤 단위로 실행하며 모듈·DB·워커가 어떤 책임을 갖는가? | [아키텍처](Mentoring-Architecture) |
| 4 | 기능과 사용 이유 | 중복 요청·동시성·실패를 어떤 방식으로 처리하는가? | [기능별 설명](Mentoring-Features) |
| 5 | 테스트 결과 | 무엇을 실제 검증했고 어디까지 확인하지 못했는가? | [검증 결과와 원본 요약](Mentoring-Tests) |

### 전민규 담당 상세 설명

- [알림 생성·모의 발송·읽음·복구 흐름](Mentoring-Notification-Flows)
- [게임 시작·서버 판정·결과·보상 흐름](Mentoring-Game-Flows)
- [백오피스 조회·권한·운영 경계](Mentoring-Backoffice-Flows)
- [배너 등록·순서·이미지·감사 흐름](Mentoring-Banner-Flows)

2026-10-17 코드와 PR 상태로 보완했다. 각 문서에 dev·미병합 PR 기준과 검증 한계를 별도로 표시한다. 기존 발표 자료 전체의 기준 커밋을 일괄 변경한 것은 아니다.

## 프로젝트 소개

GETDDO는 출석·퀴즈·설문·게임 활동에서 응모권을 모아 경품 이벤트에 응모하고 결과를 확인하는 플랫폼이다. 관리자는 이벤트·경품과 운영 상태를 관리한다. 동일 요청이 다시 오거나 여러 요청이 동시에 도착해도 보상 중복 지급·응모권 중복 사용·중복 반환이 생기지 않고, 처리 근거와 공개한 결과가 보존되는 것이 백엔드의 핵심 과제다.

```mermaid
flowchart LR
    Activity["출석·미션·게임 활동"] --> Claim["서버 검증·보상 청구"]
    Claim --> Ticket["응모권 지급·이력"]
    Ticket --> Entry["이벤트 응모·차감"]
    Entry --> Draw["마감 후 추첨·결과 확정"]
    Draw --> Publication["관리자 확인·수동 공개 정책"]
    Publication --> Result["공개 명단·내 결과 조회"]
```

위 그림은 서비스 목표 흐름이다. 게임 결과 제출·보상 연결과 최초 수동 공개 연결 등 기준 dev에 아직 없는 작업은 [기능별 구현 범위](Mentoring-Features#remaining)에서 구분한다. 로그인 없이 준비한 가상 사용자를 선택하며, 문자·이메일·외부 푸시는 실제 발송 대신 모의 처리한다.

## ERD 자료

2026-10-16에 제공된 **ERDCloud 내보내기 원본 PNG(8030×4692)**로 전체·도메인별 이미지를 갱신했다. 컬럼·관계 표는 dev `88833cef`의 전체 Flyway 적용 결과를 기준으로 45개 테이블·397개 컬럼·96개 FK 제약을 정리했다. 이미지가 물리 정의를 대체하지 않으며 실제 스키마는 [V026 응모 거절 확장](https://github.com/Uplus-GETDDO/getddo-be/blob/88833cef9971068d8042bb4fd7078db3da65f381/storage/db/src/main/resources/db/migration/event/V026__add_entry_rejection_columns.sql) 등을 포함한 전체 Flyway가 기준이다. DBML의 후속 변경 누락은 그대로 옮기지 않았다. 이전 2026-10-02 이미지 파일은 이력 자료로 보존했다.

[전체 ERD와 도메인별 이미지](ERD) · [원격 DBML](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/docs/03-database/schema.dbml) · [Flyway 목록](https://github.com/Uplus-GETDDO/getddo-be/tree/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/src/main/resources/db/migration) · [ERDCloud](https://www.erdcloud.com/d/TD6HcLSupbKDD9Z2E)

## 멘토링에서 확인할 부분

- 응모권 한 장의 현재 상태와 변경 이력을 분리한 이유, 중복·동시 사용 방지 방법.
- 응모·차감·이력, 이벤트 취소·반환, 업무 변경·감사가 함께 커밋되는 범위.
- 응모 명단과 추첨 스냅샷, 내부 당첨 결과와 사용자에게 공개한 버전을 구분한 이유.
- HTTP 검증·업무 규칙·DB 저장의 경계와 멀티모듈을 단일 애플리케이션으로 운영하는 비용·이점.
- 실제 MySQL 테스트의 증거와 부하 성능·AWS 배포·FE 연동 검증의 차이.

## 범위 기준

현재 코드의 설명과 공용 정책을 구분한다. [공용 구현 범위](https://github.com/Uplus-GETDDO/getddo-spec/blob/8666b4e/00-requirements/scope.md)·[이벤트 규칙](https://github.com/Uplus-GETDDO/getddo-spec/blob/8666b4e/02-domain/event.md)·[추첨 규칙](https://github.com/Uplus-GETDDO/getddo-spec/blob/8666b4e/02-domain/drawing.md)이 정책의 원본이며, 이 Wiki가 새 업무 규칙을 정하지 않는다. 업무별 상세 구현 문서의 검토 상태와 미구현 연결도 함께 확인한다.
