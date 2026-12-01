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
