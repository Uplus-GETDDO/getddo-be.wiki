# 전체 아키텍처와 책임 경계

- 작성: Codex / 박지훈 검토용
- 기준: 2026-10-16 KST, dev `15f2d95c`
- 관련 작업: [GD-212](https://ureca4.atlassian.net/browse/GD-212)
- 검토 상태: 담당자 확인 전. 게시 여부와 기능 완료 여부는 구분한다.

[멘토링 순서](Mentoring) · [아키텍처](Mentoring-Architecture) · [기능별 설명](Mentoring-Features) · [테스트 결과](Mentoring-Tests)

## 1. 실행 구조

**하나의 Spring Boot 애플리케이션과 MySQL을 사용하는 멀티모듈 구조**다. api·core·storage:db는 빌드 모듈이며 각각 독립 서버나 마이크로서비스가 아니다. 각 모듈 안은 event·ticket·entry·mission 등 기능별 패키지로 나눈다.

```mermaid
flowchart LR
    Client["사용자·관리자 프론트"] --> Api["api: HTTP·DTO·사용자 문맥"]
    Api --> Core["core: 서비스·업무 규칙·저장 인터페이스"]
    Api --> Storage["storage:db: 저장 구현 조립"]
    Storage --> Core
    Storage --> MySQL[("MySQL 8.4")]
    Worker["같은 앱의 예약 워커"] --> Core
```

화살표 중 api → core, api → storage:db, storage:db → core는 빌드 의존 방향이다. 실제 호출은 core 서비스가 Repository 인터페이스를 호출하고 Spring이 주입한 storage 구현이 DB를 처리한다. core가 storage 구현을 import하는 구조가 아니다.

| 영역 | 책임 | 사용하는 이유 | 비용·경계 |
| --- | --- | --- | --- |
| api | 경로·헤더·DTO 형식 검증, 응답 변환 | HTTP 계약을 업무 규칙과 분리 | 업무 판정은 Service에 위임 |
| core | 업무 모델·서비스·트랜잭션·Repository 계약 | 사용자/관리자 API와 워커가 같은 규칙 재사용 | Spring Context·Transaction·로깅 의존성은 있다. 무의존 모듈이 아님 |
| storage:db | Entity·JPA/JDBC 조회·저장·Flyway | 잠금·인덱스·쿼리를 저장 책임에 모음 | 도메인/Entity 변환과 인터페이스 관리 비용 |

근거: [settings.gradle](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/settings.gradle), [build.gradle](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/build.gradle), [build.gradle](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/build.gradle), [build.gradle](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/build.gradle).

## 2. 요청 처리와 트랜잭션

```mermaid
sequenceDiagram
    participant F as 프론트
    participant A as Controller
    participant S as 업무 Service
    participant R as Repository 구현
    participant D as MySQL
    F->>A: 요청·사용자 선택 헤더
    A->>S: 검증·변환한 요청
    S->>R: 상태 조회·잠금·저장
    R->>D: JPA 또는 JDBC SQL
    D-->>R: 저장 결과
    R-->>S: 업무 모델
    S-->>A: 트랜잭션 결과
    A-->>F: ResponseEnvelope
```

`@CurrentUser`는 DB의 사용자·역할·멤버십과 요청 헤더를 대조하는 시연용 문맥이다. 로그인·서명 토큰 기반 인증을 구현했다는 의미가 아니다. 상태·기간·소유권은 서비스가 판단한다. 함께 성공해야 하는 변경은 서비스 트랜잭션으로 묶고, 공유 지급·반환·감사 서비스는 호출자 트랜잭션에 참여한다. 개별 워커 처리의 트랜잭션 범위는 각 기능에서 정한다.

JPA는 Entity 저장·잠금·변경 관리에, JDBC는 명시적 조건·집계·일부 잠금 SQL에 사용한다. 이벤트 목록·상세는 JDBC를 쓰며 응모권 등 다른 영역에는 JPA 네이티브 쿼리도 남아 있다. 전 프로젝트를 한 가지 조회 방식으로 통일했다고 설명하지 않는다.

근거: [CurrentUserArgumentResolver.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/main/java/com/getddo/api/common/context/CurrentUserArgumentResolver.java), [EventQueryRepositoryImpl.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/storage/db/src/main/java/com/getddo/db/event/repository/EventQueryRepositoryImpl.java), [EntryRecorder.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/entry/service/EntryRecorder.java), [AuditLogService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/core/src/main/java/com/getddo/core/audit/service/AuditLogService.java).

## 3. 예약 작업과 실패 복구

| 작업 | 실행·일관성 | 목적 |
| --- | --- | --- |
| 이벤트 시작·마감 | event-lifecycle- 전용 1스레드, 이벤트별 독립 트랜잭션·SKIP LOCKED | 공용 예약 작업 지연과 한 이벤트 실패의 후속 차단을 줄임 |
| 응모권 만료 | ticket-expiry- 전용 스레드, 묶음별 독립 트랜잭션·SKIP LOCKED | 잠긴 티켓을 기다리지 않고 다른 만료분 처리 |
| 알림 생성·모의 발송 | notification_jobs/notifications의 선점·만료·재시도 차수 | 중복 생성 방지와 처리 중단 복구 |
| 추첨 | 실행 ID·시도 ID·lease·실패 기록 | 같은 실행의 중복 선정과 중단된 시도 구분 |

전용 스레드 하나는 여러 이벤트를 순차 처리하며, 이벤트 진행 시간 전체를 점유하지 않는다. 모든 워커가 전용 스레드로 분리된 것은 아니다. 실제 각 설정은 [EventLifecycleWorker.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/main/java/com/getddo/api/event/config/EventLifecycleWorker.java), [TicketExpiryWorker.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/main/java/com/getddo/api/ticket/config/TicketExpiryWorker.java), [NotificationWorker.java](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/api/src/main/java/com/getddo/api/notification/config/NotificationWorker.java)와 추첨 config를 확인한다.

## 4. 클라우드 설계와 로컬 확인 범위

[![클라우드 설계도](https://raw.githubusercontent.com/Uplus-GETDDO/getddo-be/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/docs/assets/cloud-architecture.png)](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/docs/assets/cloud-architecture.drawio)

그림은 ALB·EC2·RDS·S3·ElastiCache·CloudWatch를 포함한 **설계 자료**다. 두 EC2의 실제 운영, Redis 캐시 사용, 실제 AWS 배포·이미지 업로드가 검증됐다는 증거로 사용하지 않는다. 현재 요청 빈도 제한 구현은 Redis가 아닌 JVM 메모리를 사용한다.

현재 소스에는 Docker/Compose와 CI/CD 코드가 있다. 배포 안내는 앱 컨테이너 하나의 교체를 설명하며 설계도의 2대 운영과 별개다. [배포 문서](https://github.com/Uplus-GETDDO/getddo-be/blob/15f2d95c0ddd26083b80149bfb5c9bd576fc67cc/docs/06-runbook/container-cd.md)는 실제 서버 배포가 미검증이라고 명시한다. 로컬 테스트는 Testcontainers MySQL을 사용하고, S3Mock의 객체 입출력 검증은 BE 업로드·CloudFront 연동 검증과 분리한다.

## 5. 설계의 검증 질문

- 단일 DB 트랜잭션을 유지하는 장점과 모듈 간 모델·Mapper 관리 비용은 적절한가?
- 요청 빈도 제한의 인스턴스별 상태와 실제 다중 서버 구성은 어떻게 연결할 것인가?
- 공용 워커 스케줄러·DB 폴링 비용과 전용 스레드·처리 한도는 현재 규모에 적절한가?
- 코드가 존재하는 것, 테스트 성공, 실제 클라우드 배포 완료를 각각 무엇으로 확인할 것인가?
