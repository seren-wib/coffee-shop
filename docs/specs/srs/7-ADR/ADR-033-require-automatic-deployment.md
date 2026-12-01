### ADR-033 자동 배포 요구사항

- Status: Accepted, 2026-11-27 (팀장 결정: 자동 배포까지 돼야 CD이고, 방식은 GitHub Actions 자동 배포. 세부 방식은 [SDD 12.1절](../../sdd/12-ADR/ADR-067-deploy-automatically-with-oidc-and-ssm.md))

#### Context

같은 날 [위 CI/CD 항목](ADR-028-require-cicd.md)의 "CD, 수동 실행"과 그 항목의 버린 것 "Actions 자동 배포"를 대신한다(그 항목은 그대로 둔다).

이유: 보안(장기 키 없음, 22번을 열지 않음), 유지보수성(배포 명령은 그대로, 실패와 로그가 Actions 실행에 남음), 비용 0.

#### Decision

배포를 자동으로 바꾼다(FR-61 변경, NFR-43 추가, UC-15 변경).

채택: `main` 커밋이 CI를 통과하면 GitHub Actions가 릴리스 태그를 달고, GitHub OIDC로 받은 최소 권한 AWS 역할로 SSM Run Command를 보내 서버에서 같은 배포 명령을 실행한다.

#### Alternatives

버린 것: 수동 배포 유지(사람이 태그와 명령을 쳐야 해서 지속적 배포라고 할 수 없고, 머지된 `main`과 운영이 어긋날 수 있음), Actions에서 SSH로 배포(장기 SSH 키를 시크릿에 두고 22번을 GitHub 주소 대역 전체에 열어야 함), 서버가 주기적으로 `main`을 확인해 스스로 배포(CI 결과를 서버가 따로 읽어야 하고 실패가 GitHub에 남지 않음).

#### Consequences

기록 없음

- (2026-12-01 추가) 지금은 꺼져 있다. CD 워크플로(`deploy.yml`, #127)는 머지됐지만 저장소 변수 `DEPLOY_ENABLED`가 `true`가 아니라 작업이 돌지 않고, 배포는 수동 태그 배포다. 켜려면 [SIP 3.6절](../../sip/3-installation.md) 설정(`DEPLOY_ENABLED`=`true` 포함)과 [SIP 2.3절](../../sip/2-deployment.md) 수동 배포 한 번이 먼저다. 위 결정은 그대로 둔다.
