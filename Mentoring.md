<a id="getddo-멘토링-안내"></a>

# GETDDO 기술 문서 안내

- 작성: Codex
- 기준: 2026-10-27 KST, README·dev `c1da1bb7`
- 관련 작업: [GD-212](https://ureca4.atlassian.net/browse/GD-212)
- 검토 상태: 담당자 확인 전. 게시 여부와 기능 완료 여부는 구분한다.

[문서 안내](Mentoring) · [아키텍처](Mentoring-Architecture) · [기능별 설명](Mentoring-Features) · [테스트 결과](Mentoring-Tests)

<a id="설명-순서"></a>

## 문서 구성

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

최신 README를 기준으로 기능·아키텍처 설명을 맞췄다. 날짜·커밋이 명시된 과거 테스트 결과는 당시 실행 기록으로 보존하고, 최신 정합성 시험은 [정합성 검증](Consistency-Verification)에서 확인한다.

## 프로젝트 소개

GETDDO는 출석·퀴즈·설문·게임 활동에서 응모권을 모아 경품 이벤트에 응모하고 결과를 확인하는 플랫폼이다. 관리자는 이벤트·경품과 운영 상태를 관리한다. 동일 요청이 다시 오거나 여러 요청이 동시에 도착해도 보상 중복 지급·응모권 중복 사용·중복 반환이 생기지 않고, 처리 근거와 공개한 결과가 보존되는 것이 백엔드의 핵심 과제다.

```mermaid
flowchart LR
    Activity["출석·미션·게임 활동"] --> Claim["서버 검증·보상 청구"]
    Claim --> Ticket["응모권 지급·이력"]
    Ticket --> Entry["이벤트 응모·차감"]
    Entry --> Draw["마감 +1분부터 자동 추첨·결과 확정"]
    Draw --> Publication["관리자 확인·수동 공개 정책"]
    Publication --> Result["공개 명단·내 결과 조회"]
```

위 그림은 현재 README의 서비스 흐름이다. 네 게임의 결과·보상 연결과 관리자 단일 발표 요청을 제공한다. [기능별 구현 범위](Feature-Implementation-Overview)에서 상세를 확인한다. 로그인 없이 준비한 가상 사용자를 선택하며, 문자·이메일·외부 푸시는 실제 발송 대신 모의 처리한다.

## ERD 자료

README의 전체 ERD 이미지와 11개 도메인·46개 테이블 구성을 따른다. 과거 MySQL 메타데이터의 397개 컬럼·96개 FK 집계는 최신 전체 스키마 집계로 사용하지 않는다. 실제 정의는 최신 Flyway이며, 각 도메인 페이지에 후속 마이그레이션의 컬럼·관계·인덱스 변경을 표시한다.

[전체 ERD와 도메인별 설명](ERD) · [Flyway 목록](https://github.com/Uplus-GETDDO/getddo-be/tree/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/storage/db/src/main/resources/db/migration)

<a id="멘토링에서-확인할-부분"></a>

## 핵심 설계와 검증 항목

- 응모권 한 장의 현재 상태와 변경 이력을 분리한 이유, 중복·동시 사용 방지 방법.
- 응모·차감·이력, 이벤트 취소·반환, 업무 변경·감사가 함께 커밋되는 범위.
- 응모 명단과 추첨 스냅샷, 내부 당첨 결과와 사용자에게 공개한 버전을 구분한 이유.
- HTTP 검증·업무 규칙·DB 저장의 경계와 멀티모듈을 단일 애플리케이션으로 운영하는 비용·이점.
- 실제 MySQL 테스트의 증거와 부하 성능·AWS 배포·FE 연동 검증의 차이.

## 범위 기준

현재 코드의 설명과 공용 정책을 구분한다. [공용 구현 범위](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/00-requirements/scope.md)·[이벤트 규칙](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/02-domain/event.md)·[추첨 규칙](https://github.com/Uplus-GETDDO/getddo-spec/blob/main/02-domain/drawing.md)이 정책의 원본이며, 이 Wiki가 새 업무 규칙을 정하지 않는다. 업무별 상세 문서의 검토 상태와 실제 실행 검증 범위도 함께 확인한다.
