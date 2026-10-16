# Docker·Compose 선택과 트레이드오프

Docker로 Java 21과 앱을 이미지에 묶고, Compose로 실행 설정을 공유합니다. 서버에서는 CI 이미지를 받아 실행하므로 Java 설치와 앱 재빌드가 필요 없습니다.

## 구성

| 구분 | 로컬 · compose.yaml | 서버 · compose.deploy.yaml |
| --- | --- | --- |
| 앱 이미지 | Dockerfile로 빌드 | CI 이미지 사용 |
| DB | MySQL 컨테이너·named volume | 외부 RDS |
| 설정 | .env | 비공개 app.env·RDS 신뢰 저장소 |
| 실행 관리 | MySQL 준비 후 앱 시작 | 재시작 정책·로그 용량 제한 |

## 선택과 트레이드오프

| 방법 | 장점 | 부담 |
| --- | --- | --- |
| JAR + systemd | Docker 없이 실행·재시작·로그 관리 | 서버별 Java 설치와 서비스 설정 관리 |
| Docker + docker run | 앱과 Java를 이미지로 전달 | 실행 옵션을 명령·스크립트로 관리 |
| **Docker + Compose** | 실행 옵션과 기동 순서를 YAML로 공유 | Docker·Compose 설치와 버전 관리 |

로컬 앱·DB 기동과 서버 실행 옵션을 저장소에서 함께 관리하기 위해 Compose를 선택했습니다. 포트·환경변수·재시작·로그 설정을 파일 하나에서 수정하고 리뷰할 수 있습니다.

## 운영 시 고려사항

| 항목 | 관리 내용 |
| --- | --- |
| 실행 환경 | Docker·Compose 업데이트, 이미지·로그 디스크 사용량 관리 |
| 여러 EC2 배포 | 순차 배포·ALB 트래픽 전환은 별도 처리. 컨테이너 교체 중 요청 중단 가능 |
| 실패 복구 | 배포 스크립트가 이전 이미지·설정 복구 시도. DB 변경은 제외 |
