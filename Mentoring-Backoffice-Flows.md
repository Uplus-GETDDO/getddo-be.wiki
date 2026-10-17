# 백오피스 조회·권한·업무별 운영 경계

- 담당자 / 범위: 전민규 / 해당 기능의 BE 구현과 연동 경계
- 작성: Codex 보조, 사용자 요청에 따른 코드·명세 대조
- 작성일 / 확인일: 2026-10-17 KST
- 기준 코드: dev `6daa51196d24cce298d2824cdeae0ef883fa4408`; 배너 PR #110, 감사 문서 PR #104의 미병합 상태는 각 절에서 구분
- 검토 상태: 담당자 확인 전. 설명 게시·CI 성공·병합·실제 운영 완료를 구분한다.

[멘토링 순서](Mentoring) · [기능별 요약](Mentoring-Features) · [알림](Mentoring-Notification-Flows) · [게임](Mentoring-Game-Flows) · [백오피스](Mentoring-Backoffice-Flows) · [배너](Mentoring-Banner-Flows)

## 개요

백오피스는 모든 업무를 한 서비스에 모은다는 뜻이 아니다. 관리자 화면에서 각 기능 담당자의 API를 연결한다. 전민규 담당의 관리자 사용자 조회·알림 운영·배너와, 다른 담당자의 추첨·응모권·이벤트 운영을 구분한다.

| 운영 기능 | 코드·정책 상태 | 담당 경계 |
| --- | --- | --- |
| 사용자 목록·상세 | dev에 제공, 조회 전용 | 전민규, 사용자·공통 문맥은 A 기반 재사용 |
| 알림 작업·발송 이력·실패 복구 | dev에 제공 | 전민규, 원본 발생 사실은 각 업무 담당자가 전달 |
| 배너 CRUD·순서 | PR #110에 구현, 확인 시 미병합 | 전민규, 이미지 기반 A·이벤트 상태 E·화면 FE 연동 |
| 공통 감사 기록 | 내부 기록 유지 | A 저장 기반, 각 업무의 기록 시점·내용은 소비 담당자 |
| 공통 감사 검색·목록·상세 AU01/AU02 | 이번 버전 제외 | 전용 조회 API·화면을 새로 구현하지 않음 |
| 응모권 운영 조회 | D의 업무 API 사용 | C가 지급·차감·반환을 복제하지 않음 |
| 추첨·명단 검토·결과 공개 | B의 업무 API 사용 | 현재 GD-199의 단일 발표 연결은 별도 PR |
| 이벤트 운영·취소 | E의 업무 API 사용 | D 반환·C 알림·공통 감사와 연결 |
| 관리자 게임·보상 정책 운영 | 상세 구현·담당 계약 선결 | 초안 경로가 있다는 이유로 완료 처리하지 않음 |

관리자 사용자 조회는 제공하지만 사용자 정보를 수정하는 API는 이번 범위에 없다. 응모권 수동 지급·회수와 공통 감사 조회도 이번 범위에 추가하지 않는다.

## 처리 흐름

### ① 공통 사용자 확인과 관리자 권한은 다른 단계다

```mermaid
sequenceDiagram
    autonumber
    participant FE as 관리자 화면
    participant U as CurrentUserArgumentResolver
    participant S as 업무 Service
    participant DB as MySQL
    FE->>U: X-User-ID·X-User-Role, 선택 멤버십
    U->>DB: 기존 사용자 조회
    U->>U: 헤더 형식과 DB 역할·선택 멤버십 대조
    U->>S: DB에서 확인한 User
    S->>S: ADMIN 및 ACTIVE 자격 확인
    S->>DB: 해당 업무의 조회 또는 변경
    S-->>FE: 업무 DTO·공통 봉투
```

`X-User-Role: ADMIN`만 보낸다고 권한이 올라가지 않는다. DB의 역할과 같아야 하며 실제 관리자 자격은 업무 서비스가 검사한다. 이 구조는 시연용 사용자 선택이고 로그인·서명 토큰 기반 인증을 구현했다는 뜻은 아니다.

관리자 조회·알림 등은 멤버십 헤더를 생략할 수 있다. 다만 보내면 DB 값과 비교한다. 불필요하게 붙인 오래된 등급 때문에 409가 날 수 있으므로 FE는 관리자 요청에 멤버십을 넣지 않도록 정리해야 한다. BE는 잘못 전달된 값을 무조건 신뢰하도록 바꾸지 않는다.

### ② 관리자 사용자 목록·상세

| API | 동작 |
| --- | --- |
| `GET /api/v1/admin/users` | 페이지, 사용자 ID·이름 키워드·역할·상태·멤버십 AND 검색 |
| `GET /api/v1/admin/users/{userId}` | 대상 사용자 상세, 없으면404 |

```mermaid
flowchart LR
    A[관리자 조회 요청] --> B[공통 사용자 문맥 확인]
    B --> C[활성 관리자 검사]
    C --> D[페이지·검색 조건 검증]
    D --> E[같은 조건으로 전체 건수와 목록 조회]
    E --> F[운영에 필요한 필드만 DTO 변환]
    F --> G[목록 또는 상세 응답]
```

- 페이지 크기는 1~100, 이름 키워드는 앞뒤 공백을 제거한 뒤 최대 20 Unicode 코드 포인트다.
- 저장소는 전체 건수와 목록에 같은 검색 조건을 적용한다. 정렬은 생성 시각 내림차순·ID 내림차순이다.
- 이름의 `%`, `_`, `!`는 LIKE 패턴으로 임의 확대되지 않도록 이스케이프한다.
- JPA int 오프셋 범위를 넘으면 전체 건수를 보존한 빈 페이지를 반환한다.
- 상세 대상은 역할이나 활성 여부만으로 숨기지 않는다. 조회를 요청한 사람의 활성 관리자 자격과 조회 대상의 상태는 구분한다.
- 응답은 ID·이름·역할·상태·멤버십·생성/수정 시각으로 제한한다. 연락처나 무관한 내부 정보를 Entity 그대로 노출하지 않는다.

### ③ 운영 조회와 복구는 분리한다

운영 화면에서 이력을 조회했다고 업무 상태가 바뀌면 안 된다. 사용자 조회는 읽기 전용이며, 알림 조회도 읽음·발송 상태를 변경하지 않는다. 복구를 누를 때만 별도 변경 API와 자격 검사를 거친다.

```mermaid
sequenceDiagram
    autonumber
    participant A as 관리자
    participant S as 알림 운영 서비스
    participant DB as MySQL
    participant Audit as AuditLogService
    A->>S: 최종 실패 복구 요청
    S->>S: 활성 관리자 검사
    S->>DB: 대상 잠금·현재 복구 가능 상태 검사
    S->>DB: 새 복구 차수 접수
    S->>Audit: 처리자·대상·변경 전후 기록
    Audit->>DB: audit_logs 저장
    Note over S,DB: 접수와 감사가 함께 성공하거나 함께 롤백
    S-->>A: 복구 접수 결과
```

복구 접수는 복구 처리 완료와 다르다. 실제 생성·발송은 워커가 이어서 수행한다. 자세한 수신자·상태 경계는 [알림 상세](Mentoring-Notification-Flows)를 따른다.

## 설계 선택

- 공통 문맥·응답·예외·페이지를 재사용하고 권한과 업무 규칙은 해당 서비스에 둔다. Controller에서 업무 판정을 중복 구현하지 않는다.
- 다른 담당자의 관리자 API를 새 백오피스 서비스로 복제하지 않는다. 원본 테이블과 처리 트랜잭션의 책임을 유지한다.
- 감사는 내부 기록으로 남긴다. 조회 기능을 제외했다고 이미 저장된 감사 테이블·데이터·서비스를 삭제하지 않는다.
- 운영 조회 DTO를 따로 둔다. 사용자용 응답과 관리자용 응답의 공개 필드가 같다고 가정하지 않는다.

## 겪은 문제·현재의 대응

| 확인한 문제 | 대응 |
| --- | --- |
| 공통 감사 조회 제외 후 BE README·담당 문서에는 구현 항목이 남음 | 내부 기록 유지와 AU01/AU02·전용 화면 제외를 구분해 문구 정리. PR #104 및 추가 문서 반영과 실제 병합은 별도 |
| 관리자 멤버십 헤더와 DB 값이 달라 조회 실패 | 공통 검증을 제거하지 않고 불필요한 FE 헤더 전송을 정리하도록 전달 |
| 관리자 화면의 200 응답을 DB 연동 성공으로 오해 | 응모권 화면은 확인 당시 MSW 응답이므로 실제 서버 요청과 구분 |
| 사용자 목록·건수의 조건 불일치 또는 큰 페이지 오프셋 | 같은 조건 생성 로직 재사용과 오프셋 범위 처리 |

위 문제는 백오피스 기능의 경계와 실제 확인 사례다. 이 문서 작성으로 FE 코드를 수정하거나 운영 데이터를 변경하지 않았다.

## 검증 근거와 한계

- [AdminUserIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/api/src/integrationTest/java/com/getddo/api/user/AdminUserIntegrationTest.java): 헤더·권한·필터·목록/상세 공개 필드.
- [NotificationAdminIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/storage/db/src/integrationTest/java/com/getddo/db/notification/NotificationAdminIntegrationTest.java): 최종 실패 복구·감사·상태 경쟁.
- [AdminNotificationControllerTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/api/src/test/java/com/getddo/api/notification/controller/AdminNotificationControllerTest.java): 관리자 요청·봉투·입력 해석.

이 페이지에서는 새 테스트·브라우저·서버를 실행하지 않았다. 위 테스트 소스와 코드 경계를 확인했으며, 기존 [테스트 결과](Mentoring-Tests)의 2,204개 수치를 현재 브랜치의 최신 합계로 바꾸지 않는다. 실제 FE 연결·배포, 관리자 게임과 보상 정책 운영의 상세 계약은 후속이다. 감사 조회 제외 PR #104는 확인 시 미병합이며 정책의 제외와 문서 반영 진행 상태를 구분한다.

## 관련 자료

- [CurrentUserArgumentResolver.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/api/src/main/java/com/getddo/api/common/context/CurrentUserArgumentResolver.java)
- [AdminUserQueryService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/user/service/AdminUserQueryService.java)
- [AdminUserQueryRepositoryImpl.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/storage/db/src/main/java/com/getddo/db/user/repository/AdminUserQueryRepositoryImpl.java)
- [AdminUserResponse.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/api/src/main/java/com/getddo/api/user/dto/response/AdminUserResponse.java)
- [NotificationAdminService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/notification/service/NotificationAdminService.java)
- [관리자 사용자 조회 API](https://github.com/Uplus-GETDDO/getddo-spec/blob/bda7722f34474448a30f21d18dda2e1bc39d328a/05-api/user.md) · [감사 기록 유지·조회 제외](https://github.com/Uplus-GETDDO/getddo-spec/blob/bda7722f34474448a30f21d18dda2e1bc39d328a/05-api/audit.md) · [구현·제외 범위](https://github.com/Uplus-GETDDO/getddo-spec/blob/bda7722f34474448a30f21d18dda2e1bc39d328a/00-requirements/scope.md)
