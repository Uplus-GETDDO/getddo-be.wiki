# 배너 등록·순서 변경·이미지 URL·감사 흐름

- 담당자 / 범위: 전민규 / 해당 기능의 BE 구현과 연동 경계
- 작성: Codex 보조, 사용자 요청에 따른 코드·명세 대조
- 작성일 / 확인일: 2026-10-17 KST
- 기준 코드: [PR #110](https://github.com/Uplus-GETDDO/getddo-be/pull/110) `b1b223a8715fee4e9127971a0f14d291c24c9419`. 확인 시 미병합이며 dev의 기존 URL 테이블과 구분
- 검토 상태: 담당자 확인 전. 설명 게시·CI 성공·병합·실제 운영 완료를 구분한다.

[멘토링 순서](Mentoring) · [기능별 요약](Mentoring-Features) · [알림](Mentoring-Notification-Flows) · [게임](Mentoring-Game-Flows) · [백오피스](Mentoring-Backoffice-Flows) · [배너](Mentoring-Banner-Flows)

## 개요

배너는 연결할 이벤트, 공개 이미지 키, 서비스 전체의 노출 순서를 관리한다. 최대 5개이며 관리자의 변경 결과는 감사 기록과 함께 확정한다. 이미지를 업로드하는 기능과 저장된 키를 공개 URL로 바꾸는 기능은 별개다.

아래 경로는 `/api/v1`을 생략했다.

| 사용자 API | 관리자 API |
| --- | --- |
| `GET /banners` 공개 목록 | `GET /admin/banners` 관리 목록<br>`POST /admin/banners` 등록<br>`PUT /admin/banners/{id}` 수정<br>`DELETE /admin/banners/{id}` 삭제<br>`PUT /admin/banners/order` 전체 순서 |

## 처리 흐름

### ① 누가 어떤 목록을 보는가?

```mermaid
flowchart LR
    R[목록 요청] --> A{공개 또는 관리자?}
    A -->|공개| B[활성 USER 또는 ADMIN]
    B --> C[이벤트 연결·미삭제·비취소 배너만 JOIN 조회]
    A -->|관리자| D[활성 ADMIN 검사]
    D --> E[미연결 이전 행을 포함한 전체 목록]
    C --> F[공개 imageUrl 변환·순서대로 응답]
    E --> F
```

공개 목록에서 숨겨도 저장 행을 자동 삭제하지 않는다. 숨김 배너도 최대 5개에 포함한다. 공개 목록의 순서 숫자는 숨김 때문에 연속이 아닐 수 있지만 상대 순서는 유지한다. 관리 목록은 연결이 없는 이전 URL 배너도 `eventId=null`로 보여준다.

### ② 등록·수정과 원자적 순서 반영

```mermaid
sequenceDiagram
    autonumber
    participant A as 관리자
    participant S as BannerService
    participant E as 이벤트 저장소
    participant B as 배너 저장소
    participant Audit as 감사 저장
    A->>S: 이벤트·imageKey·노출 위치
    S->>S: 활성 관리자·공개 이미지 설정 검사
    S->>E: 이벤트 행 잠금·미삭제/비취소 검사
    S->>B: 카탈로그 제어 행 잠금
    S->>B: 현재 전체 목록 읽기
    S->>S: 최대5개·삽입/이동 위치 검증
    S->>B: 등록 또는 설정 수정
    S->>B: 바뀐 순서 행 재배치
    S->>B: 변경 후 목록 읽기
    S->>Audit: 처리자·전후 목록 기록
    Note over S,Audit: 같은 트랜잭션에서 모두 확정하거나 모두 롤백
    S-->>A: 저장된 배너·서버 순서
```

전체 순서 변경 요청은 현재 배너 ID 전체를 중복 없이 보내야 한다. 누락·추가·중복·동시 목록 변경은 409로 처리하고 다시 조회한다. 삭제 뒤에는 빈자리를 당긴다. 같은 ID 순서를 보내도 이전 순서에 빈자리가 있으면 실제 순서 값을 정리하고 감사 기록을 남긴다.

### ③ 최대 5행의 CHECK·UNIQUE를 유지하면서 교환한다

기존 순서 컬럼은 1~5 CHECK와 UNIQUE를 함께 가진다. 5자리가 모두 찬 상황에서 1번과 2번을 바꾸려고 임시 0번·6번을 쓰면 CHECK를 위반하고, 한쪽을 먼저 덮으면 UNIQUE에 걸린다.

```mermaid
flowchart TD
    A[카탈로그 행 잠금] --> B[현재 ID 전체와 요청 집합 비교]
    B --> C[displayOrder가 실제 달라지는 행 선택]
    C --> D[선택 행만 트랜잭션 안에서 제거]
    D --> E[동일 ID·생성 시각·기존 정보로 새 순서 재삽입]
    E --> F[감사 기록까지 커밋]
    F --> G[최종 순서 공개]
```

이 저장 전략은 최대 5행이고 현재 배너를 참조하는 외부 FK가 없다는 조건에 의존한다. 중간 삭제 상태를 커밋하지 않으며 감사 실패도 재삽입과 함께 롤백한다. 배너 Entity만 1차 캐시에서 분리해 재삽입 전의 값을 다시 읽지 않도록 한다. 다른 업무 Entity 전체를 clear하지 않는다.

### ④ 이미지 키와 URL

```mermaid
flowchart LR
    A[등록·수정 imageKey] --> B[앞뒤 공백·필수·길이·점 세그먼트 검사]
    B --> C[키 저장]
    C --> D[기존 공개 base-url에 경로 인코딩 후 결합]
    D --> E[공개 imageUrl 응답]
```

- 키가 `../outside.png`, `banners/./one.png`처럼 `.`·`..` 경로 세그먼트를 가지면 거절한다. 브라우저의 경로 정규화로 공개 기준 경로 밖을 가리키는 것을 막는다.
- `.hidden.png`, `one..png` 같은 정상 파일명까지 일괄 거절하지 않는다.
- 한글·공백·쿼리 문자는 키의 경로 문자로 인코딩한다. 이미지 키를 URL로 해석해 기준 호스트를 바꾸지 않는다.
- 공개 기준 주소가 없거나 형식이 잘못되면 변경 저장 전에 실패한다. 가짜 이미지 주소를 만들어 저장 성공처럼 응답하지 않는다.
- 비공개 bucket·저장소 접근 주소를 응답하지 않는다. 이 구현만으로 실제 업로드·IAM·CDN 검증이 끝났다고 하지 않는다.

## 설계 선택

| 선택 | 이유 | 감수한 조건 |
| --- | --- | --- |
| 기존 이벤트 상태 조회·잠금 재사용 | 취소 이벤트에 신규 연결되는 경합을 줄임 | 현재 등록·수정의 이벤트→카탈로그 잠금 순서 개선은 후속 |
| 카탈로그 제어 행 | 빈 목록의 동시 첫 등록도 같은 잠금을 잡음 | 배너 쓰기를 직렬화하며 부하 성능은 별도 검증 |
| 변경 순서 행만 동일 ID 재삽입 | 기존 CHECK·UNIQUE와 생성 시각 보존 | 외부 FK·삭제 트리거 추가 시 저장 전략 재검토 |
| 기존 URL 행 보존 | 운영 데이터 유무를 모른 채 삭제·임의 연결하지 않음 | 미연결 행은 관리자에게만 노출하고 실제 DB 이전 확인 필요 |
| DTO·MapStruct·Service 트랜잭션 | HTTP·도메인·JPA 책임과 감사 원자성 유지 | 공용 정책은 spec을 원본으로 사용 |

## 겪은 문제와 수정

| 실제 코드·검증에서 확인한 문제 | 수정 |
| --- | --- |
| MySQL DATETIME 재삽입에서 JDBC/JVM 시간대 때문에 생성 시각이 9시간 이동 | UTC LocalDateTime으로 전달하고 반복 교환 회귀 테스트 |
| 점 세그먼트 키가 공개 기준 경로 밖의 URL이 됨 | 등록·수정 공통 설정 경계에서 `.`·`..` 세그먼트 거절 |
| ID 배열이 같다는 이유로 순서4→1 정리의 감사 기록 누락 | 실제 전후 스냅샷으로 변경 여부 비교 |
| 동일 순서 요청에도 불필요한 기록이 생길 수 있음 | 값이 바뀌지 않은 비어 있지 않은 목록의 감사 생략 회귀 테스트 |

현재 이벤트 잠금과 카탈로그·재삽입의 FK 잠금 경합 가능성은 정적 리뷰에서 확인했다. 사용자는 잠금 개선을 이번 PR의 추가 변경에서 제외하고 후속 검토로 남기도록 선택했다. 이 문서나 CI 성공을 교착 가능성 해결의 근거로 쓰지 않는다.

## 검증 근거와 한계

PR #110의 최신 리뷰 반영 head b1b223a8에서 GitHub Actions 빌드·테스트와 이미지 빌드가 성공했다. CI는 단위·MySQL 통합 테스트를 포함한다. 과거 사용자 로컬 실행과 최신 CI는 실행 시점이 다른 결과다. 이 위키 작성에서는 새 테스트·빌드를 실행하지 않았다.

- [BannerSettingsTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/core/src/test/java/com/getddo/core/banner/domain/BannerSettingsTest.java): 필수 값·순서·길이·점 세그먼트와 정상 파일명.
- [BannerServiceTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/core/src/test/java/com/getddo/core/banner/service/BannerServiceTest.java): 권한·이벤트 상태·순서 빈자리 감사·변경 없는 목록.
- [BannerApiIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/api/src/integrationTest/java/com/getddo/api/banner/BannerApiIntegrationTest.java): 실제 API·MySQL CRUD·순서 교환·동시 등록·감사 실패 롤백.
- [BannerMigrationIntegrationTest.java](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/storage/db/src/integrationTest/java/com/getddo/db/banner/BannerMigrationIntegrationTest.java): 이전 마이그레이션에서 V028로의 데이터 보존.

공유·운영 DB의 이전 데이터, 실제 이미지 업로드·CDN·FE 연결·부하 성능은 별도 확인이다. PR은 확인 시 미병합이므로 dev의 기존 ERD에 새 `event_id`·카탈로그 테이블이 아직 없다는 점을 구분한다. 기존 ERD 캡처를 PR 완료 후 DB에 적용됐다는 이미지로 교체하지 않는다.

## 관련 자료

- [BannerService.java](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/core/src/main/java/com/getddo/core/banner/service/BannerService.java)
- [BannerOrder.java](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/core/src/main/java/com/getddo/core/banner/domain/BannerOrder.java)
- [BannerRepositoryImpl.java](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/storage/db/src/main/java/com/getddo/db/banner/repository/BannerRepositoryImpl.java)
- [BannerImageUrls.java](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/api/src/main/java/com/getddo/api/banner/config/BannerImageUrls.java)
- [0008-banner-catalog-order-storage.md](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/docs/04-decisions/0008-banner-catalog-order-storage.md)
- [banners.md](https://github.com/Uplus-GETDDO/getddo-be/blob/b1b223a8715fee4e9127971a0f14d291c24c9419/docs/02-api/banners.md)
- [배너 API와 이전 행 예외](https://github.com/Uplus-GETDDO/getddo-spec/blob/bda7722f34474448a30f21d18dda2e1bc39d328a/05-api/banner.md) · [배너 규칙](https://github.com/Uplus-GETDDO/getddo-spec/blob/bda7722f34474448a30f21d18dda2e1bc39d328a/02-domain/banner.md)
