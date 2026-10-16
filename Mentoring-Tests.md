# 테스트 결과와 검증 범위

- 실행일: 2026-10-16 KST / 작성: Codex, 박지훈 검토용
- 기준 코드: dev `15f2d95c0ddd26083b80149bfb5c9bd576fc67cc`. GD-212에서는 README·Wiki만 변경했다.
- 관련 작업: [GD-212](https://ureca4.atlassian.net/browse/GD-212)
- 전체 결과: **BUILD SUCCESSFUL**, 테스트 **2,204개**, 실패 0·오류 0·건너뜀 0.

[멘토링 순서](Mentoring) · [아키텍처](Mentoring-Architecture) · [기능별 설명](Mentoring-Features)

## 실행 조건과 명령

Windows PowerShell, JDK 21, Gradle Wrapper 9.7.1, Spring Boot 4.1.1과 Testcontainers MySQL 8.4로 실행했다. 테스트 자원 제한 init script로 Gradle worker를 1개로 제한하고 병렬 실행을 끈 로컬 실행이다. 기존 개발 MySQL의 데이터는 테스트 대상으로 사용하지 않았다. 이 결과는 로컬 실행이며 원격 CI 성공을 대신하지 않는다.

```powershell
.\gradlew.bat test build --continue --offline --no-daemon --init-script gradle/test-limits.init.gradle --max-workers=1 --no-parallel
```

test는 DB 없는 단위·MVC·설정 검증, integrationTest는 실제 MySQL·서비스/API 연결 검증이다. Gradle build의 check가 두 통합 테스트 작업에 의존하므로 위 명령은 둘 다 포함한다. 테스트 결과는 아래 5개 작업의 JUnit XML testsuite 수치를 합산했다.

## 모듈·작업별 결과

| 모듈 | 작업 | 실행 수 | 실패 | 오류 | 건너뜀 |
| --- | --- | ---: | ---: | ---: | ---: |
| api | test | 325 | 0 | 0 | 0 |
| api | integrationTest | 216 | 0 | 0 | 0 |
| core | test | 820 | 0 | 0 | 0 |
| storage/db | test | 50 | 0 | 0 | 0 |
| storage/db | integrationTest | 793 | 0 | 0 | 0 |
| **합계** | | **2,204** | **0** | **0** | **0** |

## 기능별 실행 수

패키지의 기능명으로 분류한 집계다. 공통/지원 테스트는 common으로 묶고, 다른 기능과 함께 검증하는 테스트도 선언된 패키지에 한 번만 집계했다. 파라미터 테스트의 각 입력 실행은 별도 건수다. 테스트 개수가 기능 수·커버리지·처리량이나 성능 향상을 의미하지 않는다.

| 기능 패키지 | 단위·MVC 등 | MySQL 통합 | 합계 | 결과 |
| --- | ---: | ---: | ---: | --- |
| attendance | 55 | 47 | 102 | 성공 |
| audit | 22 | 8 | 30 | 성공 |
| common | 137 | 17 | 154 | 성공 |
| drawing | 300 | 107 | 407 | 성공 |
| entry | 77 | 210 | 287 | 성공 |
| event | 131 | 124 | 255 | 성공 |
| game | 80 | 22 | 102 | 성공 |
| mission | 89 | 117 | 206 | 성공 |
| notification | 104 | 88 | 192 | 성공 |
| ticket | 135 | 231 | 366 | 성공 |
| user | 65 | 38 | 103 | 성공 |

구체적으로 어떤 문제를 검증하는지는 [기능별 대표 테스트와 코드](Mentoring-Features)를 따른다. 전체 클래스별 건수는 [CSV](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/mentoring-2026-10-16/test-classes.csv), 기준 커밋·명령·집계는 [JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/mentoring-2026-10-16/test-summary.json)에 보존했다. 숫자는 이 기준 코드의 실행 결과이며 앞으로 추가되는 테스트를 자동 반영하는 배지가 아니다.

## S3Mock 별도 검증

같은 날 공식 Adobe S3Mock Docker를 localhost 전용으로 실행한 **객체 입출력 17개 확인**은 위 Gradle 집계에 포함하지 않는다. 원격 AWS가 아닌 독립 모의 서버의 테스트다.

| 범위 | 실제 확인 |
| --- | --- |
| 준비 | 서버 health 200·UP, 최초 버킷 생성 200 및 재실행 시 BucketAlreadyOwnedByYou 409, 버킷 HEAD 200 |
| 이벤트·경품 이미지 | PUT/GET 200, 두 파일 각각 원본과 SHA-256 일치 |
| 메타데이터·목록 | image/png 유지, 목록에 이벤트·경품 이미지 포함 |
| 삭제 | 검증 객체 삭제 204, 이후 GET 404 |
| HTTPS | 요청에만 자체 서명 인증서 허용 옵션을 적용해 다운로드 200·해시 일치 |

[S3Mock 결과 JSON](https://raw.githubusercontent.com/wiki/Uplus-GETDDO/getddo-be/assets/mentoring-2026-10-16/s3mock-summary.json). 응답·해시 비교를 포함한 확인 항목 수이며 JUnit 테스트 17개를 추가했다는 뜻은 아니다. S3Mock 자체 동작은 실제 AWS IAM·서명/만료·CloudFront 검증을 대체하지 않는다.

## 이번 결과로 확인하지 않은 것

- 실제 AWS의 ALB·EC2·RDS·SSM 배포 및 다중 서버 운영.
- 이미지 업로드 API와 이벤트/경품 imageUrl 연결, 실제 S3/IAM·CloudFront·FE 표시.
- 미병합 게임 결과·배너·최초 수동 공개 작업의 종합 흐름.
- 서비스 부하 테스트의 TPS·p95 지연·최대 동시 사용자 수. 기능 동시성 테스트는 잠금·원자성 검증이며 부하 성능 실험과 다르다.

기존 [UUID v4/v7 삽입 실험](MySQL-UUID-v4-v7)은 별도 조건의 실험이다. 그 수치를 이 서비스의 운영 처리량이나 이번 변경의 성능 개선으로 바꾸어 설명하지 않는다.
