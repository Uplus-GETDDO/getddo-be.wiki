# 알림 생성·모의 발송·읽음·실패 복구 흐름

- 담당자 / 범위: 전민규 / 해당 기능의 BE 구현과 연동 경계
- 작성: Codex 보조, 사용자 요청에 따른 코드·명세 대조
- 작성일 / 확인일: 2026-10-17 KST
- 기준 코드: dev `6daa51196d24cce298d2824cdeae0ef883fa4408`
- 검토 상태: 담당자 확인 전. 설명 게시·CI 성공·병합·실제 운영 완료를 구분한다.

[멘토링 순서](Mentoring) · [기능별 요약](Mentoring-Features) · [알림](Mentoring-Notification-Flows) · [게임](Mentoring-Game-Flows) · [백오피스](Mentoring-Backoffice-Flows) · [배너](Mentoring-Banner-Flows)

## 개요

알림은 사이트 안의 개인 알림함에 저장한다. 실제 문자·이메일·외부 푸시는 발송하지 않는다. 원본 업무가 발생한 사실을 작업으로 저장한 뒤, 워커가 사용자 알림을 만들고 모의 발송한다.

| 저장 위치 | 한 행이 뜻하는 것 | 저장 이유 |
| --- | --- | --- |
| `notification_jobs` | 특정 발생 건의 생성 작업 | 대상·내용·예약·처리 상태와 실패 후 재개 지점을 보존 |
| `notifications` | 사용자 한 명에게 생성한 알림 | 제목·본문·링크, 읽음 여부, 개인별 모의 발송 상태·재시도 정보 보존 |

같은 안내를 1,000명에게 생성하면 사용자 알림도 1,000행이다. 현재 공통 내용과 사용자 수신 이력을 별도 테이블로 분리한 구조가 아니다. 읽음 상태와 모의 발송 성공도 서로 다른 값이다.

아래 경로는 `/api/v1`을 생략했다.

| 사용자 API | 관리자 API |
| --- | --- |
| `GET /notifications/me` 내 알림<br>`PUT /notifications/{id}/read` 개별 읽음<br>`PUT /notifications/me/read-all` 전체 읽음 | `GET /admin/notification-jobs` 작업 목록<br>`GET /admin/notification-jobs/{id}` 작업 상세<br>`GET /admin/notifications` 사용자별 발송 이력<br>`POST /admin/notification-jobs/{id}/retry` 생성 복구<br>`POST /admin/notifications/{id}/delivery-retries` 모의 발송 복구 |

## 처리 흐름

### ① 어떤 일이 생겼을 때 누구에게 생성하나?

| 발생 건 | 수신 대상 | 시점과 경계 |
| --- | --- | --- |
| 이벤트 시작 사전 안내 | 생성 시점에 활성 일반 사용자이며 이벤트 최소 멤버십 이상 | 시작 10분 전, 별도 구독 신청 없음 |
| 시작 전 허용된 일정 변경·취소 | 해당 이벤트의 시작 알림을 이미 받은 사용자 | 기존 알림을 덮지 않고 별도 변경 건으로 저장 |
| 최초 결과 공개 | 해당 이벤트의 접수된 응모자 | 시간 경과나 추첨 완료가 아닌 실제 최초 공개에 연결 |
| 공개 명단 변경 | 이전·새 공개 명단에서 교체된 당첨자 | 유지된 당첨자와 다른 응모자에게 중복 안내하지 않음 |

시작 대상 선정은 `users.membership`을 DB에서 비교한다. 반면 이미 받은 알림의 조회·읽음은 멤버십 자격을 요구하지 않는다. 공통 사용자 문맥은 DB 사용자·역할을 확인하고, 선택 멤버십 헤더를 보내면 DB 값과 비교한다. `membershipRequired=false`가 모든 사용자 확인을 생략한다는 뜻은 아니다.

최초 수동 공개 전체 연결은 B의 GD-199 작업과 구분한다. 알림 쪽에는 실제 공개된 버전으로 작업을 등록하는 연결이 있다. 마감 5분 뒤 자동 추첨한다는 사실만으로 알림을 생성하지 않는다.

### ② 업무 변경과 알림 작업 등록

```mermaid
sequenceDiagram
    autonumber
    participant B as 원본 업무 서비스
    participant N as NotificationJobService
    participant DB as MySQL
    participant W as 알림 워커
    B->>DB: 원본 업무 변경 저장
    B->>N: 발생 키·대상·제목·본문·링크 등록
    N->>DB: notification_jobs 저장 또는 동일 입력 확인
    Note over B,DB: 같은 업무 트랜잭션에서 함께 커밋하거나 함께 롤백
    W->>DB: 커밋된 미완료 작업 조회·선점
    W->>DB: 사용자별 notifications 생성
    W->>DB: 생성 작업 완료
    W->>DB: 발송 대기 알림 선점
    W->>W: 모의 발송
    W->>DB: 발송 결과 저장
```

원본 서비스가 1,000명의 사용자 알림 생성과 발송을 전부 기다리지 않도록 작업 등록과 실제 처리를 나눴다. 워커 처리는 별도 트랜잭션들로 진행한다. 중간에 실패해도 앞서 확정한 사용자 알림은 보존하며, 이미 완료된 원본 업무를 다시 롤백하지 않는다.

### ③ 실패·중복·늦은 처리자의 결과

```mermaid
flowchart TD
    A[작업 또는 모의 발송 선점] --> B{처리 성공?}
    B -->|성공| C[현재 선점·차수를 확인하고 완료 저장]
    B -->|실패| D{일시적 오류이며 재시도 횟수 남음?}
    D -->|예| E[다음 시각 예약 후 재처리]
    D -->|아니오| F[최종 실패로 보존]
    F --> G[관리자 복구 접수·감사 기록]
    G --> H[최초 대상·내용 유지한 새 복구 구간]
    H --> A
```

- 동일 발생 키는 같은 입력일 때만 재사용한다. 사용자별 생성도 중복 방지 조건을 사용해 같은 작업 재처리로 알림을 복제하지 않는다.
- 자동 처리는 최초 1회와 최대 3회 재시도다. 현재 구현의 일시 오류 재시도 간격은 10·30·60초이며, 입력·제약 오류는 무작정 반복하지 않는다.
- 현재 구현의 선점 임대는 60초다. 완료·실패 저장 시 작업 ID뿐 아니라 시도 차수·복구 기준 차수·진행 상태를 확인한다. 임대가 만료된 이전 처리자가 새 복구 상태를 덮어쓰지 못하게 한다.
- 생성 복구는 아직 생성하지 못한 사용자 알림을 이어서 만든다. 발송 복구는 이미 생성된 같은 알림의 발송만 다시 처리한다. 둘 다 읽음 상태를 초기화하지 않는다.
- 관리자 복구 접수와 감사 저장은 같은 트랜잭션이다. 감사 저장 실패 시 복구 접수도 롤백한다. 정상 완료·자동 재시도 대기·진행 중인 건을 수동 재발송 기능으로 사용하지 않는다.

### ④ 내 알림 조회와 읽음

생성 시각 내림차순, 같은 시각이면 ID 내림차순으로 읽는다. 커서는 마지막 행의 시각과 ID로 다음 위치를 지정한다. 요청 크기보다 한 건 더 읽어 다음 페이지 유무를 판단하고, 전체 건수는 커서 위치를 제외한 사용자·읽음 필터 기준으로 센다.

```sql
-- 실제 JPQL의 조건을 풀어 쓴 개념 SQL이다.
SELECT * FROM notifications
WHERE user_id = :currentUserId
  AND (:isRead IS NULL OR is_read = :isRead)
  AND (:cursorAt IS NULL OR created_at < :cursorAt
       OR (created_at = :cursorAt AND id < :cursorId))
ORDER BY created_at DESC, id DESC
LIMIT :sizePlusOne;
```

조회만으로 읽음 처리하지 않는다. 개별 읽음은 본인 미읽음 행만 갱신하고, 이미 읽은 본인 알림의 재요청은 성공으로 유지한다. 타인 알림과 없는 알림은 같은 404로 구분하지 못하게 한다. 읽음 시각은 저장하지 않는다.

## 설계 선택

- 메모리 큐만 쓰지 않고 DB에 작업·대상을 남겼다. 프로세스 재시작 뒤 미완료 작업을 다시 찾기 위해서다.
- 생성과 모의 발송을 나눴다. 사용자 알림함 저장 실패와 발송 실패는 복구 대상이 다르기 때문이다.
- 읽음과 발송을 분리했다. 모의 발송 성공이 사용자가 내용을 확인했다는 뜻은 아니기 때문이다.
- 저장소에서 선점과 갱신 조건을 확인한다. 같은 서버 안의 실행 순서만으로 여러 처리자의 경합을 막는다고 가정하지 않는다.

## 겪은 문제·방지하는 문제

| 문제 | 코드의 대응 | 설명의 한계 |
| --- | --- | --- |
| 실패한 작업을 처음부터 처리하면 중복 생성 가능 | 발생 키·사용자별 중복 방지와 진행 위치 보존 | 모든 상황에서 실제 외부 발송 1회를 보장한다는 뜻은 아님 |
| 예전 worker 응답이 관리자 복구 상태를 덮을 수 있음 | 임대·시도/복구 차수 조건부 갱신 | 실제 다중 서버 부하 성능 측정과 구분 |
| 발송 실패 복구가 읽음까지 초기화할 수 있음 | 같은 알림의 발송 상태만 변경 | 읽음·발송 상태는 별개 |
| 필요 없는 멤버십 헤더가 DB와 다르면 조회도 실패 | 선택 헤더도 전달하면 대조. FE 전송 정책 조정 필요 | BE가 헤더를 무조건 신뢰하거나 오류 검사를 제거하지 않음 |

## 검증 근거와 남은 한계

이 문서를 작성하면서 새 테스트·서버·DB를 실행하지 않았다. 아래는 현재 제공되는 테스트 소스와 검증 대상이며, 테스트 파일 존재를 운영 검증 성공으로 바꾸지 않는다.

- [NotificationJobIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/storage/db/src/integrationTest/java/com/getddo/db/notification/NotificationJobIntegrationTest.java): 실제 MySQL 작업 등록·중복 생성·처리 상태.
- [NotificationAdminIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/storage/db/src/integrationTest/java/com/getddo/db/notification/NotificationAdminIntegrationTest.java): 관리자 실패 복구·차수·감사와 상태 경계.
- [NotificationApiIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/api/src/integrationTest/java/com/getddo/api/notification/NotificationApiIntegrationTest.java): 본인 조회·커서·읽음·사용자 문맥.
- [NotificationWorkerIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/api/src/integrationTest/java/com/getddo/api/notification/NotificationWorkerIntegrationTest.java): worker와 DB 처리 연결.
- [DrawPublicationNotificationServiceTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/test/java/com/getddo/core/drawing/service/DrawPublicationNotificationServiceTest.java): 공개 명단·최초/변경 수신자 연결.

FE의 `/events/{id}/results` 호환 경로, 실제 개발 DB·배포, 많은 수신자에서의 처리 지연은 별도 확인이다. 현재 사용자별 테이블 구조를 공통 알림·수신 이력 분리 설계로 바꿨다고 설명하지 않는다.

## 관련 자료

- [NotificationJobService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/notification/service/NotificationJobService.java)
- [NotificationAdminService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/notification/service/NotificationAdminService.java)
- [NotificationJobRepositoryImpl.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/storage/db/src/main/java/com/getddo/db/notification/repository/NotificationJobRepositoryImpl.java)
- [NotificationJpaRepository.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/storage/db/src/main/java/com/getddo/db/notification/repository/NotificationJpaRepository.java)
- [EventStartNotificationRepositoryImpl.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/storage/db/src/main/java/com/getddo/db/notification/repository/EventStartNotificationRepositoryImpl.java)
- [DrawPublicationNotificationService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/core/src/main/java/com/getddo/core/drawing/service/DrawPublicationNotificationService.java)
- [notification-worker.md](https://github.com/Uplus-GETDDO/getddo-be/blob/6daa51196d24cce298d2824cdeae0ef883fa4408/docs/06-runbook/notification-worker.md)
- [알림 API](https://github.com/Uplus-GETDDO/getddo-spec/blob/bda7722f34474448a30f21d18dda2e1bc39d328a/05-api/notification.md) · [실제 결과 공개 기준](https://github.com/Uplus-GETDDO/getddo-spec/blob/bda7722f34474448a30f21d18dda2e1bc39d328a/02-domain/drawing.md)
