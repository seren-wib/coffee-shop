### ADR-058 이번 학기 수동 배포

- Status: Superseded by [ADR-067](ADR-067-deploy-automatically-with-oidc-and-ssm.md), 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

이유: 보안, 종속성.

#### Decision

이번 학기 배포는 운영자가 서버에서 `deploy/deploy.sh <태그>`를 실행하는 수동 배포다(11.4절).

#### Alternatives

버린 것: GitHub Actions에서 빌드 후 SSH로 올리기(Actions 시크릿에 SSH 키를 두고 22번을 GitHub 주소 대역에 열어야 함, CI가 아직 없음).

#### Consequences

다시 정하는 신호: STP 7절 CI가 들어올 때.
