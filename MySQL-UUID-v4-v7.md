# MySQL에서 UUID v7을 선택한 이유와 삽입 성능 검증

- 담당자: 이경주
- 실험 코드 작성·실행·문서 초안: Codex, 사용자 요청에 따라 수행 (담당자 확인 전)
- 작성·검증일: 2026-09-24
- 상태: 검토 대기
- 관련 작업: [GD-22 공통 Entity](https://ureca4.atlassian.net/browse/GD-22)

## 요약

GETDDO의 공통 Entity는 UUID를 식별자로 사용하고 MySQL에 `BINARY(16)`으로 저장한다. 이 조건에서 UUID v4와 v7의 삽입 특성을 비교해 v7 선택의 근거를 확인했다.

MySQL 8.4.10에서 조건별 6회 측정한 삽입·commit 중앙값은 10만 행에서 **v4 5.121초 / v7 4.216초**, 50만 행에서 **v4 163.652초 / v7 19.856초**였다. v7은 페이지 분할과 PK의 통계상 크기도 더 작았다.

단일 작성자·1,000행 배치·128 MiB buffer pool에서 얻은 결과다. 특히 50만 행은 인덱스가 버퍼 풀보다 큰 조건이다. 이 글은 **UUID 선택을 위한 통제 실험**이며 실제 서비스의 성능 개선율을 측정한 기록은 아니다.

## 무엇을 결정하려 했나

GD-22에서 여러 JPA Entity가 공유할 UUID와 생성 시각을 `BaseEntity`로 묶었다. UUID 사용과 `BINARY(16)` 저장은 이미 선택한 조건이었으며, 이번 비교는 UUID의 버전에 집중했다.

UUID v4도 인덱스를 사용할 수 있다. 비교할 지점은 인덱스 사용 가능 여부가 아니라 **새 키가 들어가는 위치가 얼마나 분산되는가**였다. InnoDB는 PK를 클러스터 인덱스로 사용해 행 데이터를 구성하므로 이 특성이 삽입 작업에 영향을 줄 수 있다. [MySQL 공식 문서](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)

## v4와 v7을 비교한 이유

| 선택지 | 특성 | 이번 판단 |
| --- | --- | --- |
| UUID v4 | 무작위 값으로 생성되어 키의 삽입 위치가 흩어짐 | 같은 UUID 크기를 사용하는 비교 대상 |
| UUID v7 | 앞부분에 밀리초 단위 시각을 담아 시간순에 가까운 정렬이 가능함 | 삽입 위치의 분산을 줄일 수 있어 선택하고 실험으로 확인 |

v7의 시간 필드와 정렬 특성은 [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html#section-5.7)에 정의되어 있다. 다만 v7 자체가 여러 서버의 업무 처리 순서나 DB 도착 순서를 보장하지는 않는다.

정수형 ID와 문자열 저장 방식은 이번에 비교하지 않았다. UUID 생성기와 저장 크기 외의 차이가 결과에 섞이지 않도록 두 버전 모두 같은 16바이트 PK로 저장했다.

## 어떻게 측정했나

### 환경

| 항목 | 조건 |
| --- | --- |
| MySQL | Community 8.4.10, InnoDB, 이미지 digest 고정 |
| 실행 환경 | Docker Desktop 4.82.0 / Engine 29.6.1, WSL2 Linux amd64 |
| MySQL 자원 | CPU 2개, 메모리 1 GiB, buffer pool 128 MiB |
| 저장소 | Docker named volume, 공유 개발 PC |
| 클라이언트 | Java 21.0.7, Hibernate 7.4.5.Final, Connector/J 9.7.0 |
| 입력 | 단일 JDBC 연결·작성자, 동일한 256바이트 payload와 고정 시각 |
| 트랜잭션 | 1,000행마다 batch·commit, `rewriteBatchedStatements=true` |
| 내구성 | `innodb_flush_log_at_trx_commit=1`, `sync_binlog=1`, binlog·doublewrite 활성화 |
| 표본 | 버전별 2만 행 워밍업 후 10만·50만 행 각각 6회 |

```sql
CREATE TABLE sample_N_vX (
    id BINARY(16) NOT NULL PRIMARY KEY,
    payload VARBINARY(256) NOT NULL,
    created_at DATETIME(6) NOT NULL
) ENGINE=InnoDB ROW_FORMAT=DYNAMIC;
```

보조 인덱스는 두지 않았다. MySQL의 페이지 크기는 16 KiB다. 전체 설정은 [서버 설정 원본](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/uuid-insert-2026-09-24/mysql-environment.txt)에서 확인할 수 있다.

### 실행 순서와 측정 범위

1. Hibernate의 `StandardRandomStrategy`와 `UuidVersion7Strategy`로 UUID를 미리 생성한다. 기본 바이트 순서를 유지하고 별도로 정렬하거나 바이트를 교환하지 않는다.
2. 두 버전을 각각 워밍업한 뒤 홀수 회차는 v4→v7, 짝수 회차는 v7→v4 순서로 실행한다.
3. 매번 빈 새 테이블을 만들고 삽입한다. 같은 서버를 유지하며 이전 테이블은 보존한다. 회차 사이 캐시를 초기화하지 않는다.
4. JDBC 바인딩·전송·INSERT·commit에 걸린 시간을 측정한다. ID 생성·변환, DDL과 사후 검증은 삽입 타이머에서 제외한다.
5. 행 수, UUID 버전·길이, payload 길이를 검증하고 첫 번째·중간·마지막 ID를 조회해 원래 바이트와 비교한다.

시간 외에 `index_page_splits` 카운터의 전후 차이도 기록했다. 삽입 이후 `ANALYZE TABLE`을 실행하고 PRIMARY 인덱스의 통계 페이지 수를 조회했다. 아래의 PK 크기는 이 페이지 수에 16 KiB를 곱한 값으로, 볼륨의 실제 점유량과는 구분한다.

## 무엇이 관측됐나

2026-09-24 17:22:07–17:41:26 KST에 24회 본 측정과 2회 워밍업을 완료했다. 모든 행 수·UUID 버전/길이·payload 검증과 회차별 세 ID의 왕복 조회를 통과했다. 워밍업을 포함한 검증 행 수는 7,240,000행이다.

### 삽입 시간과 인덱스

아래 표의 중앙값은 조건별 6회에서 계산했으며 워밍업을 제외했다.

| 행 수 | UUID | 삽입·commit 중앙값(초) | 최솟값–최댓값(초) | 페이지 분할 중앙값 | PK 크기 중앙값(MiB) |
| --- | --- | --- | --- | --- | --- |
| 100,000 | v4 | 5.121 | 5.027–7.987 | 2,819.5 | 50.64 |
| 100,000 | v7 | 4.216 | 3.792–7.267 | 2,003.0 | 31.58 |
| 500,000 | v4 | 163.652 | 156.904–171.792 | 14,113.0 | 253.50 |
| 500,000 | v7 | 19.856 | 17.816–25.708 | 10,016.0 | 156.78 |

중앙값끼리 비교하면 삽입 시간은 10만 행에서 **17.7%**, 50만 행에서 **87.9%** 줄었다. 이는 이 실험 조건의 비교값이다.

![UUID v4/v7 삽입 시간, 페이지 분할과 PK 크기](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/uuid-insert-2026-09-24/comparison.png)

점은 전체 6회 표본이고 좌우 위치는 회차 순서다. 굵은 선과 숫자는 중앙값이다. 10만 행과 50만 행의 시간 그래프는 세로축 범위가 다르다.

### 느린 회차도 포함한 전체 결과

| 회차 | 10만 v4(초) | 10만 v7(초) | 50만 v4(초) | 50만 v7(초) |
| --- | --- | --- | --- | --- |
| 1 | 5.027 | 7.267 | 162.742 | 17.816 |
| 2 | 5.070 | 4.134 | 168.686 | 25.708 |
| 3 | 5.488 | 4.044 | 156.904 | 21.559 |
| 4 | 5.172 | 3.792 | 164.562 | 19.939 |
| 5 | 7.987 | 4.378 | 160.695 | 19.620 |
| 6 | 5.033 | 4.298 | 171.792 | 19.774 |

10만 행 첫 회차는 v7이 더 느렸다. 이 값을 제외하지 않았으며 원인도 임의로 확정하지 않았다. v7이 모든 실행에서 더 빠르다는 결론은 낼 수 없다.

UUID 생성·바이트 변환 등의 사전 준비 시간 중앙값은 10만 행에서 v4 25.472 ms / v7 28.136 ms, 50만 행에서 v4 150.629 ms / v7 166.807 ms였다. 삽입 시간이 줄었다는 결과와 생성 비용은 구분한다. 이 생성기·단일 작성자 조건에서 v7의 인접 입력 바이트 순서 역전은 모두 0건이었다.

### 원본 로그 화면

![측정 로그와 서버 설정을 표시한 화면 캡처](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/uuid-insert-2026-09-24/evidence-capture.png)

이 이미지는 저장된 원본 로그·서버 설정·집계값을 표시한 HTML의 브라우저 캡처다. 실제 터미널이나 실시간 모니터링 대시보드 캡처가 아니다. 화면에는 CSV·로그의 SHA-256도 표시했다. 그래프와 캡처는 측정 종료 후 생성했다.

별도 모니터링 서버는 사용하지 않았다. MySQL 카운터를 수집하고 실행 도중 Docker 상태를 한 번 저장했다. 당시 CPU 39.66%, 메모리 573.1 MiB / 1 GiB였으며 최대·평균값을 뜻하지 않는다.

## 결과를 어떻게 해석했나

이번 조건에서는 v7의 삽입 시간, 페이지 분할과 PK 통계 크기가 모두 더 작았다. 시간순에 가까운 입력이 삽입 위치의 분산을 줄일 것이라는 선택 근거를 뒷받침하는 결과로 판단했다.

50만 행의 PK 크기는 v4 253.50 MiB, v7 156.78 MiB로 모두 128 MiB buffer pool을 넘었다. 버전별 시간 차이는 이러한 메모리 조건과 함께 읽어야 한다. 더 큰 버퍼 풀과 같은 다른 조건을 대조하지 않았으므로, 차이의 원인별 기여도를 분리해 입증한 것은 아니다.

다음 한계가 남는다.

- 단일 작성자가 생성 순서대로 입력해 v7에 유리하다. 여러 작성자, DB 도착 순서 역전과 시계 차이를 시험하지 않았다.
- 공유 PC에서 측정했으며 서버·OS 캐시와 백그라운드 flush를 완전히 통제하지 않았다. 실행 순서 교대가 이를 모두 제거하지는 못한다.
- 서버 전체 I/O 증분에는 이전 회차의 백그라운드 쓰기가 섞일 수 있다. Docker BlockIO·NetIO도 컨테이너 누적값이므로 UUID별 I/O로 해석하지 않는다.
- 보조 인덱스, 다른 데이터 크기·분포, 조회·수정과 동시 요청을 비교하지 않았다. 표본 6회로 통계적 유의성을 확정하지 않는다.
- 독립 JDBC 실험이므로 JPA·Auditing·FK 매핑·시각 정밀도·API 처리량의 검증 결과가 아니다. 이 실험의 배치 설정을 애플리케이션에 적용하지 않았다.

## 현재 선택과 재검토 조건

UUID와 `BINARY(16)`이라는 조건을 유지하면서 삽입 위치의 분산을 줄이기 위해 공통 Entity에 v7을 사용한다. 이 실험은 그 선택을 검증하는 자료이며, 관련 ADR의 상태는 여전히 `제안`이다.

실제 MySQL JPA 매핑·시각 정밀도는 별도 통합 검증이 필요하다. 쓰기 동시성, 입력 순서, 행 크기·인덱스 또는 버퍼 풀 구성이 달라지면 같은 기준으로 재측정한다. UUID 정렬값을 업무 처리 순서의 보장으로 사용하지 않는다.

`updated_at`을 `BaseUpdatableEntity`로 분리한 결정은 별개다. 이번 실험으로 감사 필드 분리의 성능 효과를 검증했다고 해석하지 않는다.

## 원본 자료와 재현

| 자료 | 링크 |
| --- | --- |
| 전체 표본 | [results.csv](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/uuid-insert-2026-09-24/results.csv) |
| 집계 결과 | [summary.json](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/uuid-insert-2026-09-24/summary.json) |
| 실행 환경·이미지 digest·소스 해시 | [environment.json](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/uuid-insert-2026-09-24/environment.json) |
| 실행 로그 | [run.log](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/uuid-insert-2026-09-24/run.log) |
| Docker의 한 시점 관측 | [docker-stats-snapshot.json](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/uuid-insert-2026-09-24/docker-stats-snapshot.json) |
| 실행 코드·원본 결과·실패 기록 묶음 | [reproduce.zip](https://raw.githubusercontent.com/wiki/GETDDO/getddo-be/assets/uuid-insert-2026-09-24/reproduce.zip) |

Docker 접근 권한, JDK 21과 Python 3.8 이상이 필요하다. 재현 ZIP을 풀어 다음 명령을 실행한다. 결과 디렉터리는 존재하지 않는 새 경로를 사용한다.

```bash
python3 uuid-insert/run.py --output /tmp/getddo-uuid-new-run
python3 uuid-insert/summarize.py /tmp/getddo-uuid-new-run
```

실행기는 고정한 의존성을 로컬 Gradle 캐시에서 찾고 없으면 Maven Central에서 받는다. 전용 MySQL 컨테이너·볼륨을 만들고 종료 시 컨테이너를 중지한다. 생성된 볼륨과 컨테이너는 결과 확인을 위해 보존한다.

최초 준비 실행에서는 payload를 `BINARY(256)`으로 선언해 테이블 생성이 실패했다. payload만 `VARBINARY(256)`으로 고친 뒤 새 컨테이너에서 전체 실험을 실행했다. 실패는 삽입 측정 전이었으며 측정 표본에 포함하지 않았다. 재현 묶음에 실패 로그도 보존했다.

백엔드 저장소에서의 원본 위치는 `docs/03-database/experiments/uuid-insert/`다. 관련 ADR은 `docs/04-decisions/0001-common-entity-uuid-auditing.md`, 작업 일지는 `docs/05-worklogs/이경주/2026-09-24.md`다. 작성 시점에는 이 자료의 게시된 커밋·PR 링크가 없으므로, Wiki 첨부 스냅샷과 실행 소스 해시로 근거를 연결했다.
