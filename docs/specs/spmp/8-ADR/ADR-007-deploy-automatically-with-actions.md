### ADR-007 GitHub Actions 자동 배포로 전환

- Status: Accepted, 2026-11-27 (팀장 결정, [SDD 12.1절](../../sdd/12-ADR/ADR-067-deploy-automatically-with-oidc-and-ssm.md))

#### Context

[2026-11-17 수동 배포 항목](ADR-006-deploy-manually-with-script.md)을 대신한다.

이유: 자동 배포까지 돼야 CD다, 비용 0.

#### Decision

배포를 자동으로 바꾼다. `main` 머지 뒤 CI가 통과하면 GitHub Actions가 태그를 달고 운영 서버에 배포한다(FR-61).

#### Alternatives

버린 것: 수동 배포 유지(지속적 배포가 아님).

#### Consequences

기록 없음

- (2026-12-01 추가) 지금은 꺼져 있다. CD 워크플로(`deploy.yml`, #127)는 머지됐지만 저장소 변수 `DEPLOY_ENABLED`가 `true`가 아니라 작업이 돌지 않고, 배포는 수동 태그 배포다. 켜려면 [SIP 3.6절](../../sip/3-installation.md) 설정(`DEPLOY_ENABLED`=`true` 포함)과 [SIP 2.3절](../../sip/2-deployment.md) 수동 배포 한 번이 먼저다. 위 결정은 그대로 둔다.
