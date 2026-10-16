# 정기 릴리스·서버 배포·버전 발행의 실패를 구분하는 방법

## 핵심 구분

**main에 코드를 반영하는 작업, 서버 앱을 교체하는 작업, 버전 태그·Release를 발행하는 작업은 서로 다른 성공 조건을 갖습니다.**

- 정기 병합이 성공해도 main Build·서버 배포는 실패할 수 있습니다.
- 서버 교체에 실패하면 이전 이미지·설정 복구를 시도합니다.
- 서버 교체가 성공한 뒤 Release 발행만 실패하면 서버를 롤백하지 않습니다.

정기 실행은 `DAILY_RELEASE_ENABLED`로 켜고 끕니다. CD는 `EC2_INSTANCE_ID`로 지정한 서버에 배포합니다.

## 1. dev → main 정기 반영

```mermaid
flowchart LR
    Time["08:00 KST · 예약"] --> CI{"최신 dev CI 성공?"}
    CI -->|"아니오"| Skip["병합 건너뜀"]
    CI -->|"예"| PR["dev → main PR 생성·재사용"]
    PR --> Check["대상·충돌·브랜치 재확인"]
    Check --> Merge["App 토큰 · merge commit"]
    Merge --> Main["main Build"]
```

변경 없음·CI 누락/미완료/실패·초안·충돌·검증 중 브랜치 변경이면 병합하지 않습니다. CI는 같은 dev SHA의 가장 최근 push Build와 빌드·테스트·이미지 작업 성공을 확인합니다. 수동 실행은 기본값이 dry-run이라 PR을 만들거나 병합하지 않습니다. DAILY_RELEASE_ENABLED=false는 새 정기 병합을 막는 설정이며, 이미 병합된 main의 Build·CD까지 자동 취소하지는 않습니다.

| 선택 | 얻는 점 | 트레이드오프 |
| --- | --- | --- |
| 매일 오전 8시 정기 반영 | dev 검증 결과를 확인하고 정해진 주기로 main 반영 | 다음 주기까지 반영이 늦어질 수 있고 예약 실행 지연·누락 가능 |
| 전용 GitHub App 토큰 | 자동 병합의 main push가 후속 Build를 실행 | App 설치·키·권한과 제한된 리뷰 예외 관리 필요 |
| merge commit | dev 조상을 보존해 다음 주기에 이미 반영한 변경을 구분 | squash 방식보다 병합 커밋이 남음 |
| main Build를 다시 검사 | 실제 병합 결과의 테스트·이미지 생성 성공을 배포 관문으로 사용 | dev 성공 뒤에도 main 검사 시간과 실패 가능성이 남음 |

정기 릴리스의 리뷰 예외는 dev → main에 한정한 운영 구성입니다. 일반 기능 PR → dev의 리뷰·병합 규칙을 대체하지 않습니다. GitHub 예약 실행은 정각 실행을 보장하지 않으며, 일반 GITHUB_TOKEN의 push는 후속 워크플로를 시작하지 않아 App 토큰을 사용합니다.

## 2. 서버 배포와 실패 복구

```mermaid
flowchart LR
    CI["main Build 성공"] --> Image["CI 이미지 확인"]
    Image --> Upload["OIDC · S3 전달"] --> SSM["SSM 배포 요청"]
    SSM --> Validate["파일·설정·이미지 검증"]
    Validate --> Replace["app.env·컨테이너 교체"]
    Replace --> Health{"실행 이미지·HTTP 정상?"}
    Health -->|"예"| Done["배포 확정 · SSM 성공"]
    Health -->|"아니오"| Restore["이전 설정·이미지 복구 시도"]
```

서버는 CI 이미지를 새로 빌드하지 않고 로드합니다. 배포 성공은 요청한 이미지가 실행 중이고 /v3/api-docs가 HTTP 200이며 SSM 최종 상태가 Success·종료 코드 0일 때입니다.

| 실패 위치 | 앱·설정에 미치는 영향 | 확인·대응 |
| --- | --- | --- |
| CI·아티팩트·OIDC·S3 전달 | 서버 교체 전이면 기존 앱 유지 | Actions에서 실패한 단계 확인 |
| 서버의 설정 조회·체크섬·이미지 검증 | 정식 app.env·앱 교체 전에 중단 | 누락 파라미터·권한·이미지 검증 원인 수정 |
| 설정 교체 후 앱 기동·상태 확인 | 이전 app.env를 먼저 복원하고 이전 Compose·이미지로 재생성 시도 | SSM 출력의 ROLLBACK_OK와 실제 이전 이미지·응답 확인. 복구 성공이어도 새 CD는 실패 |
| 복구 실패·기록 정리 실패 | 백업·진행 기록 보존, 다음 배포 차단 | ROLLBACK_FAILED·DEPLOY_INCOMPLETE 확인 후 운영자가 복구 |
| 이전 배포가 없는 첫 배포 | 돌아갈 이미지 없음 | 실패한 앱 중지·기존 설정 상태 복원 시도 |
| SIGKILL·호스트 장애·통신 단절 | 자동 복구·원격 명령 중단을 보장하지 않음 | SSM 명령 종료 여부, current·실행 이미지·설정 조합 확인 후 복구 |

복구 대상은 **해당 서버의 이전 이미지·Compose·app.env**입니다. main 병합 커밋, DB 마이그레이션·데이터, Parameter Store 원격 값은 자동으로 되돌리지 않습니다. 재시도하려고 진행 기록부터 삭제하지 않습니다.

## 3. 배포 성공 뒤 태그·Release 발행

```mermaid
flowchart LR
    Deployed["서버 배포 성공"] --> Tag["실제 SOURCE_SHA에 태그"]
    Tag --> Publish{"Release 발행 성공?"}
    Publish -->|"예"| Done["버전 기록 완료"]
    Publish -->|"아니오"| Retry["새 앱 유지 · 발행 재시도"]
```

첫 버전은 v0.1.0, 이후 기존 정식 버전의 패치를 증가시킵니다. 동일 커밋 재실행은 기존 태그·Release를 재사용합니다. 버전은 코드에 붙이는 기록이며 서버 이미지의 SHA 식별을 바꾸지 않습니다.

| 상태 | 처리 |
| --- | --- |
| 서버 배포 실패 | publish 작업을 실행하지 않음 |
| 태그 생성 실패·동명 충돌 | 발행 중단, 태그의 대상 커밋 확인 |
| 태그 생성 후 Release 발행 실패 | 태그 보존, 같은 SHA로 발행 재시도 |
| 같은 SHA의 정식 Release가 이미 있음 | 기존 버전 재사용 |
| 버전 발행만 실패 | CD 전체는 실패로 보일 수 있지만 **서버 앱은 새 버전 유지**. publish 작업 또는 같은 SHA 배포를 재실행 |

버전 발행 실패로 정상 서비스까지 롤백하면 불필요한 앱 교체가 생기므로, 서버 교체와 버전 기록을 별도 작업으로 분리합니다. 그 대신 Actions 상태만 보고 앱이 이전 버전으로 돌아갔다고 판단하면 안 됩니다. 실제 배포 SHA와 태그·Release의 SHA를 각각 확인해야 합니다. Contents 쓰기 권한도 publish 작업에만 부여합니다.
