# 전체 아키텍처와 책임 경계

- 갱신: 2026-10-27 / Codex, 담당자 확인 전
- 기준: [최신 README](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/README.md#아키텍처), 백엔드 dev `c1da1bb7`

[기술 문서 안내](Mentoring) · [기능별 설명](Mentoring-Features) · [정합성 검증](Consistency-Verification)

## 1. 시스템 구성

[![GETDDO 시스템 아키텍처](https://raw.githubusercontent.com/Uplus-GETDDO/getddo-be/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/assets/cloud-architecture.png)](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/assets/cloud-architecture.png)

README와 같은 아키텍처 이미지를 사용한다.

| 구간 | 구성과 책임 |
| --- | --- |
| 프론트·API 진입 | Vercel의 API 프록시 → CloudFront·WAF → VPC origin의 내부 ALB |
| API | 서울 리전 2a·2c의 API A/C. Public subnet에 배치하며 앱 접근은 보안 그룹으로 제한 |
| 업무 DB | RDS MySQL 주 DB와 다른 AZ의 동기 대기 DB. 대기 DB는 평소 조회 분산에 사용하지 않음 |
| 요청 제한·자동 차단 | Redis 주 노드와 다른 AZ의 비동기 복제본. 두 API가 같은 주 노드를 사용 |
| 이미지 | 앱의 업로드는 비공개 S3로 저장하고, 이미지 조회는 CloudFront의 `/images/*` 경로로 전달 |
| 관측 | 별도 모니터링 EC2의 Prometheus·Grafana, CloudWatch 로그·AWS 지표 |
| 배포 | GitHub Actions의 이미지 빌드·ECR 게시와 SSM 명령을 연결하고 API A→C를 순차 교체 |

Redis는 응모권 잔액이나 당첨 결과를 저장하는 원장이 아니다. 요청 제한·일시 차단을 담당하며 응모권·응모·추첨의 정합성은 MySQL의 트랜잭션·잠금·제약으로 보호한다. Redis 판정 장애 시 요청 제한은 통과시키되 업무 검증은 계속한다.

## 2. 실행 단위와 모듈 의존 관계

`api`를 하나의 Spring Boot 애플리케이션으로 실행한다. 아래 다섯 모듈은 각각 별도 서버나 마이크로서비스가 아니다. API A/C는 이 애플리케이션의 두 인스턴스다.

```mermaid
flowchart LR
    API["api"] --> DB["storage:db"]
    API --> S3["storage:s3"]
    API --> Redis["storage:redis"]
    API --> Core["core"]
    DB --> Core
    S3 --> Core
    Redis --> Core
```

| 모듈 | 책임 |
| --- | --- |
| api | HTTP 요청·헤더·DTO·입력 검증·응답 변환·애플리케이션 조립 |
| core | 업무 모델·Service·트랜잭션·Repository 계약·공통 규칙 |
| storage:db | JPA·JDBC·Entity·Mapper·Flyway·DB 잠금과 조회 구현 |
| storage:s3 | 이미지 저장 어댑터와 AWS SDK 연동 |
| storage:redis | 공유 요청 제한·응모 자동 차단·Lua 실행 |

화살표는 빌드 의존 방향이다. 업무 서비스는 Repository 계약을 호출하고 Spring이 주입한 저장소 구현이 실제 저장을 수행한다. `core`는 HTTP DTO와 저장소 구현을 참조하지 않는다.

근거: [settings.gradle](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/settings.gradle) · [README 모듈 설명](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/README.md#모듈-의존-관계)

## 3. 요청 처리와 트랜잭션

```mermaid
sequenceDiagram
    participant F as 프론트
    participant A as Controller
    participant S as 업무 Service
    participant R as 저장소 구현
    participant D as MySQL
    F->>A: 요청·사용자 선택 헤더
    A->>S: 검증·변환한 요청
    S->>R: 조건 확인·잠금·저장
    R->>D: JPA 또는 JDBC SQL
    D-->>R: 처리 결과
    R-->>S: 업무 모델
    S-->>A: 트랜잭션 결과
    A-->>F: ResponseEnvelope
```

`@CurrentUser`는 DB의 사용자·역할·멤버십과 요청 헤더를 대조하는 시연용 문맥이다. 로그인·서명 토큰 인증을 의미하지 않는다. 업무 상태·기간·소유권과 활성 관리자 권한은 해당 서비스가 확인한다.

응모 접수·차감·이력, 이벤트 취소·반환·안내 작업 등록·감사는 각각 함께 확정되는 업무 단위다. 사용자별 알림 생성·모의 발송 등 비동기 후속 처리는 별도 워커가 이어서 처리한다. JPA와 JDBC는 처리 목적에 따라 함께 사용한다.

## 4. 예약 작업과 실패 복구

| 작업 | 실행·일관성 |
| --- | --- |
| 이벤트 시작·마감 | 전용 워커, 이벤트별 상태 전환·감사 기록 |
| 응모권 만료 | 묶음 처리·잠긴 대상 건너뛰기, 응모권 상태·만료 이력 일치 |
| 미션 종료 | 종료 대상 미션의 상태 전환 |
| 알림 생성·모의 발송 | DB 작업·진행 위치·선점 차수·재시도·관리자 복구 |
| 최초 추첨·실패 복구 | 마감 +1분부터 최초 실행 등록, 실행 ID·시도 ID·임대·실패 기록으로 중복·중단 복구 |
| 응모 차단 이력 저장 | Redis 저널을 MySQL에 저장하고 실패한 이력을 재처리 |

모든 워커가 같은 스레드 설정이나 같은 트랜잭션 범위를 사용하는 것은 아니다. 상세는 [백엔드 런북](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/06-runbook/README.md)을 따른다.

## 5. 배포·운영 검증의 근거

운영 배포는 검증한 ECR 이미지의 출처·digest를 확인하고, A/C의 후보·복구 이미지를 준비한 뒤 SSM으로 순차 교체한다. 컨테이너 교체 실패 시 이전 이미지·Compose·설정 복구를 시도한다. 이 복구가 DB 마이그레이션까지 되돌리는 것은 아니다.

운영 구성과 실제 시험은 [인프라 README](https://github.com/Uplus-GETDDO/getddo-infra/blob/dca9d35b7643eb77f0c8ff88b2bebdfedbf74c11/README.md)의 기록을 참고한다. RDS·Redis 장애 전환, ECR 배포 실패 복구, WAF 차단·해제, 모니터링 수집·복구 시험의 조건과 결과가 각각 분리되어 있다. 이 Wiki 갱신 중 새로운 AWS 시험을 실행한 것은 아니다.

[운영 ECR 배포](https://github.com/Uplus-GETDDO/getddo-be/blob/c1da1bb74e4ef366e8bf9dbd2831072ff7d40f68/docs/ecr-deployment.md) · [정합성 검증](Consistency-Verification) · [과거 기능 테스트 결과](Mentoring-Tests)
