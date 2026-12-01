### ADR-067 OIDC와 SSM으로 자동 배포

- Status: Accepted, 2026-11-27 (팀장 결정, 세부 방식은 Infra 세션, 팀장 위임 2026-11-27)

#### Context

[2026-11-17 수동 배포 항목](ADR-058-deploy-manually-this-semester.md)과 [2026-11-19 "수동 배포를 그대로 둔다" 항목](ADR-063-keep-manual-deploy-after-ci.md)을 대신한다(두 항목은 그대로 둔다). 다시 정한 이유: 자동 배포까지 돼야 CD라고 팀장이 정했다([SRS 7.1절](../../srs/7-ADR/ADR-033-require-automatic-deployment.md)).

이유: 보안(장기 키 0개, 22번을 열지 않음, 역할 권한은 인스턴스 하나의 `AWS-RunShellScript`), 유지보수성(손으로 하던 것과 같은 `deploy.sh`라 실패·롤백 동작이 그대로이고 로그가 Actions 실행에 남음), 종속성(AWS 기본 기능과 공식 `aws-actions/configure-aws-credentials`만 씀), 비용(SSM Run Command, IAM, OIDC 추가 요금 없음, SPMP 4절).

#### Decision

배포를 자동으로 바꾼다(11.4절, SIP 2절, SRS FR-61, NFR-43).

채택: `ci`가 `main` push에서 성공하면 `deploy.yml`(`workflow_run`)이 태그를 달고, GitHub OIDC로 배포 역할을 받아 SSM Run Command로 서버의 `deploy.sh`를 실행한다.

#### Alternatives

버린 것: Actions에서 SSH로 배포(장기 SSH 키를 시크릿에 두고 22번을 GitHub 실행기 주소 대역 전체에 열어야 함. [2026-11-19 항목](ADR-063-keep-manual-deploy-after-ci.md)의 이유가 그대로 남음), 장기 AWS 액세스 키를 시크릿에 두기(유출되면 회전 전까지 계속 쓸 수 있음. OIDC는 실행마다 임시 자격 증명), CodeDeploy(에이전트, 애플리케이션, 배포 그룹, S3 번들이 늘고 `deploy.sh`의 롤백과 겹침), 서버 cron이 `main`을 당겨 배포(CI 결과를 서버가 GitHub API로 따로 읽어야 하고 실패 로그가 서버에만 남음), `ci.yml` 끝에 배포 작업 붙이기(PR 실행에도 `id-token`, `contents: write` 권한이 걸리고, 같은 브랜치에 새 커밋이 오면 `cancel-in-progress`가 배포를 중간에 끊음).

#### Consequences

받아들인 한계: SSM이 root로 실행해 `deploy.sh`에 빌드 계정 변수 `DEPLOY_BUILDER`를 더했다. 코드가 바뀐 머지마다 재시작으로 수십 초 502가 생기므로 시연 중에는 `DEPLOY_ENABLED`를 끈다. 배포 로그가 공개 실행 로그에 남는다. 빌드 시간은 첫 자동 배포에서 잰다(SIP 5절).

- (2026-12-01 추가) 지금은 꺼져 있다. CD 워크플로(`deploy.yml`, #127)는 머지됐지만 저장소 변수 `DEPLOY_ENABLED`가 `true`가 아니라 작업이 돌지 않고, 배포는 수동 태그 배포다. 켜려면 [SIP 3.6절](../../sip/3-installation.md) 설정(`DEPLOY_ENABLED`=`true` 포함)과 [SIP 2.3절](../../sip/2-deployment.md) 수동 배포 한 번이 먼저다. 위 결정은 그대로 둔다.
