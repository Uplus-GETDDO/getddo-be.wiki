<a id="getddo-backend-기술-기록"></a>

# GETDDO Backend 기술 문서

GETDDO 백엔드에서 마주한 문제, 검토한 선택지와 검증 결과를 기록합니다. 프로젝트는 출석·미션·게임 활동과 응모권·이벤트·추첨을 다룹니다. 구현된 기능과 후속 연결은 기준 dev를 명시한 기술 문서에서 구분합니다. 기능 범위와 도메인 정책은 [공용 명세](https://github.com/Uplus-GETDDO/getddo-spec)를 기준으로 확인합니다.

<a id="멘토링-자료"></a>

## 기술 문서

**소개 → ERD → 전체 아키텍처 → 기능별 설명·사용 이유 → 테스트 결과** 순서로 확인합니다.

- [기술 문서 안내](Mentoring)
- [기능별 구현 상세 모아보기](Feature-Implementation-Overview)
- [전체 아키텍처와 책임 경계](Mentoring-Architecture)
- [기능별 구현·사용 이유·대표 테스트](Mentoring-Features)
- [이벤트·경품 관리와 취소·모집 상태 전환](Mentoring-Event-Flows)
- [알림 생성·모의 발송·읽음·복구 흐름](Mentoring-Notification-Flows)
- [게임 시작·서버 판정·결과·보상 흐름](Mentoring-Game-Flows)
- [백오피스 조회·권한·운영 경계](Mentoring-Backoffice-Flows)
- [배너 등록·순서·이미지·감사 흐름](Mentoring-Banner-Flows)
- [추첨·결과 공개 상세 시퀀스](Mentoring-Drawing-Sequences)
- [실제 테스트 결과와 확인 범위](Mentoring-Tests)

[ERD 자료](ERD)는 README의 전체 이미지와 46개 테이블 구성을 기준으로 안내합니다. 도메인별 과거 캡처와 최신 Flyway 보완 사항을 구분하며, 정책·물리 정의의 기준은 공용 명세와 마이그레이션입니다.

## 문제 해결

실제로 발생한 문제의 증상, 원인 분석, 해결과 재발 방지를 기록합니다. 현재 등록된 글은 없습니다.

## ERD

[도메인별 ERD](ERD)에서 11개 도메인, 46개 테이블의 구성과 관계를 확인할 수 있습니다. V028 이후 배너·플래티넘·응모 차단 이력 변경과 관리자 조회 인덱스를 각 페이지에 보완했습니다.

## 아키텍처

모듈의 책임과 의존 관계, 주요 데이터 흐름을 설명합니다. 현재 모듈·요청·워커 흐름은 [전체 아키텍처](Mentoring-Architecture), [백엔드 README](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/README.md#아키텍처)에서 확인할 수 있습니다.

## 문서 작성

- [Wiki 운영 가이드](Wiki-Guide)
- [기술 문서 템플릿](Article-Template)
- [백엔드 저장소](https://github.com/Uplus-GETDDO/getddo-be) · [공용 명세](https://github.com/Uplus-GETDDO/getddo-spec)

같은 글이 여러 분야에 해당하면 목차에서 함께 연결합니다. 문서에 기록된 검증 범위와 한계를 기준으로 해석합니다.
