# JAR 직접 실행 대신 Docker·Compose를 사용하는 이유

- 담당: 이경주 · 인프라·실행 환경
- 작성: Codex 초안 · 담당자 검토 대기
- 작성일: 2026-10-16
- 관련 작업: [GD-212 / PR #109](https://github.com/Uplus-GETDDO/getddo-be/pull/109)
- 기준 코드: [7e3b169c](https://github.com/Uplus-GETDDO/getddo-be/tree/7e3b169c)

## 선택 요약

**Docker로 앱과 Java 실행 환경을 이미지에 담고, Compose로 포트·환경변수·재시작·로그 설정을 관리합니다.** 로컬에서는 앱과 MySQL을 함께 실행하고, 서버에서는 앱만 실행해 외부 RDS에 연결합니다.

선택의 대가는 Docker Engine·Compose 관리와 이미지·로그의 디스크 사용입니다. 여러 EC2의 순차 배포와 트래픽 전환도 별도로 구현해야 합니다.

## 무엇을 해결하려 했나

| 필요한 조건 | 현재 구성에 연결되는 이유 |
| --- | --- |
| 개발자별 실행 설정 차이 줄이기 | 로컬 앱·MySQL 연결과 기동 순서를 저장소 파일로 공유 |
| 서버의 Java 설치와 앱 배포 분리 | 실행 이미지 안에 Java 21 JRE와 앱 JAR 포함 |
| CI 결과물을 서버에서 그대로 실행 | CI 이미지를 보관하고 서버에서는 다운로드·검증·로드 |
| 실행 옵션을 코드 리뷰에서 확인 | 포트·재시작·환경 파일·로그 설정을 Compose 파일로 관리 |
| 로컬과 서버의 DB 구분 | 로컬은 MySQL 컨테이너, 서버는 비공개 RDS 사용 |

아래는 **현재 구현을 설명하기 위해 정리한 대안 비교**입니다. 최초 선택 당시 세 방식을 모두 구축하거나 성능을 비교했다는 기록은 아닙니다.

## 실행 방법 비교

| 방법 | 장점 | 트레이드오프 | 적합한 조건 |
| --- | --- | --- | --- |
| **JAR + systemd** | 컨테이너 도구 없이 앱 실행·재시작·로그를 OS 서비스로 관리 | 호스트 Java 버전·설치와 서비스 설정을 관리해야 함. 로컬 DB 기동과 서버 배포 구성이 별도로 필요 | 서버 운영 방식과 Java 관리 절차가 이미 정해진 단순한 앱 |
| **Docker + docker run** | 앱과 Java를 이미지로 묶고, 단일 컨테이너를 바로 실행 | 포트·환경 파일·볼륨·재시작 옵션을 명령이나 별도 스크립트로 관리 | 컨테이너 수와 실행 옵션이 적은 구성 |
| **Docker + Compose — 현재 선택** | 실행 옵션과 서비스 관계를 YAML로 관리. 로컬 앱·DB를 함께 실행하고 서버 실행 설정도 리뷰 가능 | Docker Engine 외에 Compose 버전·설정을 관리. 여러 서버의 배포와 장애 전환은 별도 책임 | 로컬 앱·DB 실행과 EC2 앱 배포를 파일 기반으로 관리하는 현재 구성 |

JAR 실행도 systemd로 자동 재시작과 로그 관리가 가능합니다. `docker run`도 스크립트로 설정을 공유할 수 있습니다. **Compose의 선택 이유는 다른 방식으로 불가능해서가 아니라, 실행 구성을 읽고 변경·공유하기 편하기 때문입니다.** [Spring Boot 서비스 설치](https://docs.spring.io/spring-boot/how-to/deployment/installing.html), [Docker 실행 옵션](https://docs.docker.com/engine/containers/run/), [Compose 구성 관리](https://docs.docker.com/compose/).

## Docker와 Compose를 각각 선택한 이유

### Docker — 앱과 Java 실행 환경을 같은 이미지로 전달

[Dockerfile](https://github.com/Uplus-GETDDO/getddo-be/blob/7e3b169c/Dockerfile)은 JDK 21 단계에서 JAR을 만들고 JRE 21 실행 단계에 JAR을 복사합니다. 서버에 JDK와 Gradle을 설치해 다시 빌드하는 흐름을 줄이고, CD에서는 CI가 보관한 이미지를 실행합니다.

다만 이미지가 같아도 환경변수·DB·마운트 파일·호스트 설정까지 같아지는 것은 아닙니다. 현재 베이스 이미지도 digest로 고정한 구성이 아니므로, **다시 빌드할 때마다 완전히 같은 이미지가 만들어진다는 의미는 아닙니다.** 현재 배포는 CI에서 만들어진 한 이미지의 ID·체크섬·커밋 라벨을 확인해 전달합니다.

### Compose — 컨테이너 실행 옵션을 파일로 공유

`docker run`의 긴 실행 옵션을 사람이 매번 조합하는 대신, Compose 파일에서 포트·환경 파일·볼륨·재시작·로그 설정을 확인합니다. 코드 리뷰로 실행 설정의 변경도 함께 검토할 수 있습니다. [Docker Compose 공식 설명](https://docs.docker.com/compose/).

| 설정 | 로컬: compose.yaml | 서버: compose.deploy.yaml |
| --- | --- | --- |
| 실행 서비스 | 앱 + MySQL 8.4 | 앱만 실행, 외부 RDS 연결 |
| 앱 이미지 | 로컬 Dockerfile 빌드 | CI에서 받은 이미지 ID 주입 |
| DB 준비 | MySQL healthcheck 통과 후 앱 시작 | RDS 연결 정보·신뢰 저장소 사용 |
| 환경변수 | 로컬 .env에서 앱·DB에 전달 | 서버의 비공개 app.env 사용 |
| DB 데이터 | MySQL named volume | RDS에서 관리 |
| 운영 설정 | 개발용 앱·DB 포트와 연결 설정 | 재시작 정책·로그 용량 제한·종료 대기 |

두 파일은 동일한 설정을 그대로 복제한 것이 아니라 **개발과 서버의 차이를 명시한 실행 구성**입니다. 서버 앱이 하나여도 실행 옵션을 파일로 관리하려는 목적은 유지됩니다. Docker도 개발·운영 환경에 맞는 Compose 설정 분리를 안내합니다. [운영 환경에서 Compose 사용](https://docs.docker.com/compose/how-tos/production/).

## 감수한 비용과 한계

| 트레이드오프 | 현재 관리 방식·남는 책임 |
| --- | --- |
| Docker·Compose가 추가 운영 대상 | 호스트 설치·버전·보안 업데이트 관리 필요. JAR 실행보다 도구 계층이 늘어남 |
| 이미지·로그가 디스크를 사용 | 전달한 이미지의 다운로드·로드와 디스크 용량을 관리. 앱 로그는 파일당 10MB·최대 3개로 제한 |
| Compose가 여러 서버를 조율하지 않음 | EC2별 실행을 관리. 두 서버의 순차 배포·ALB 대상 전환은 별도 CD 구현 필요 |
| 컨테이너 교체 중 요청 중단 가능 | 현재 스크립트는 강제 재생성 후 정상 응답 확인. Compose 사용만으로 무중단 배포가 되지는 않음 |
| 실패 복구를 직접 관리 | 이전 배포가 있으면 이전 이미지·설정을 복구하는 스크립트를 사용. DB 변경까지 되돌리지는 않음 |
| 비밀값과 인증 파일은 이미지 밖에 필요 | 서버에서 app.env를 준비하고 RDS 신뢰 저장소를 읽기 전용 마운트. 이미지 전달만으로 서버 준비가 끝나지는 않음 |

## 언제 다시 비교할까

- 여러 서버의 순차 배포·트래픽 전환·자동 복구를 직접 관리하는 부담이 커질 때
- 앱·워커 등 독립적으로 배포해야 할 서비스가 늘어날 때
- 호스트와 컨테이너 실행 환경을 직접 관리하는 비용이 프로젝트의 운영 범위를 넘어설 때

현재 선택은 실행 설정 공유와 CI 이미지 전달에 맞춘 것입니다. 자동 확장이나 배포 중단 최소화가 더 중요해지면 여러 서버를 조율하는 실행 플랫폼까지 별도로 비교합니다.

## 확인한 코드

| 근거 | 확인할 내용 |
| --- | --- |
| [Dockerfile](https://github.com/Uplus-GETDDO/getddo-be/blob/7e3b169c/Dockerfile) | JDK 빌드 단계와 JRE 실행 단계 |
| [로컬 Compose](https://github.com/Uplus-GETDDO/getddo-be/blob/7e3b169c/compose.yaml) | 앱·MySQL·healthcheck·볼륨 |
| [서버 Compose](https://github.com/Uplus-GETDDO/getddo-be/blob/7e3b169c/compose.deploy.yaml) | CI 이미지·환경 파일·재시작·로그·인증 파일 |
| [이미지 CI](https://github.com/Uplus-GETDDO/getddo-be/blob/7e3b169c/.github/workflows/image.yml) | 이미지 생성·ID·체크섬·아티팩트 보관 |
| [배포 스크립트](https://github.com/Uplus-GETDDO/getddo-be/blob/7e3b169c/infra/scripts/deploy-container.sh) | 이미지 검증·컨테이너 교체·상태 확인·복구 |

이번 문서는 코드·공식 문서에 근거한 설계 비교이며, 세 방식의 성능이나 실제 장애 복구를 새로 실험한 결과는 포함하지 않습니다.

배포 실패·정기 릴리스·버전 발행의 처리 범위는 [CI/CD 실패 대응](CI-CD-Release-Recovery)에서 확인합니다.
