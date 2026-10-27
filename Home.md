# GETDDO Backend 기술 기록

GETDDO 백엔드에서 마주한 문제, 검토한 선택지와 검증 결과를 기록합니다. 프로젝트는 출석·미션·게임 활동과 응모권·이벤트·추첨을 다룹니다. 구현된 기능과 후속 연결은 기준 dev를 명시한 멘토링 자료에서 구분합니다. 기능 범위와 도메인 정책은 [공용 명세](https://github.com/Uplus-GETDDO/getddo-spec)를 기준으로 확인합니다.

## 멘토링 자료

**소개 → ERD → 전체 아키텍처 → 기능별 설명·사용 이유 → 테스트 결과** 순서로 확인합니다.

- [멘토링 안내](Mentoring)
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

[ERD 자료](ERD)는 2026-10-16 ERDCloud 내보내기 원본과 도메인별 이미지·컬럼·관계 표로 갱신했습니다. 현재 정책과 DB 정의의 기준은 연결한 공용 spec과 Flyway입니다.

## 먼저 읽을 글

| 문서 | 확인할 수 있는 내용 |
| --- | --- |
| [MySQL에서 UUID v7을 선택한 이유와 삽입 성능 검증](MySQL-UUID-v4-v7) | v4/v7의 차이, 24회 실측, 그래프·원본 자료, 해석의 한계 |

## 기술 선택과 설계

문제와 제약, 실제로 검토한 대안, 선택 이유와 감수한 단점을 정리합니다.

- [정기 릴리스·서버 배포·버전 발행과 실패 대응](CI-CD-Release-Recovery)
- [Docker·Compose 선택과 트레이드오프](Docker-Compose-Choice)
- [MySQL에서 UUID v7을 선택한 이유와 삽입 성능 검증](MySQL-UUID-v4-v7)

## 성능 검증

같은 조건에서 무엇을 측정했는지, 어떤 결과를 얻었는지와 어디까지 해석할 수 있는지 정리합니다.

- [MySQL UUID v4/v7 삽입 비교](MySQL-UUID-v4-v7) — 10만·50만 행, 조건별 6회, MySQL 8.4.10.

## 문제 해결

실제로 발생한 문제의 증상, 원인 분석, 해결과 재발 방지를 기록합니다. 현재 등록된 글은 없습니다.

## ERD

[도메인별 ERD](ERD)에서 2026-10-16 전체 원본·도메인 이미지와 최신 Flyway 기준 컬럼·관계 표를 확인할 수 있습니다. 11개 도메인, 45개 테이블을 정리했습니다.

## 아키텍처

모듈의 책임과 의존 관계, 주요 데이터 흐름을 설명합니다. 현재 모듈·요청·워커 흐름은 [전체 아키텍처](Mentoring-Architecture), [백엔드 README](https://github.com/Uplus-GETDDO/getddo-be/blob/dev/README.md#전체-아키텍처)에서 확인할 수 있습니다.

## 문서 작성

- [Wiki 운영 가이드](Wiki-Guide)
- [기술 문서 템플릿](Article-Template)
- [백엔드 저장소](https://github.com/Uplus-GETDDO/getddo-be) · [공용 명세](https://github.com/Uplus-GETDDO/getddo-spec)

같은 글이 여러 분야에 해당하면 목차에서 함께 연결합니다. 문서에 기록된 검증 범위와 한계를 기준으로 해석합니다.
