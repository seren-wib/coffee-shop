### ADR-006 배포 스크립트 수동 실행

- Status: Superseded by [ADR-007](ADR-007-deploy-automatically-with-actions.md), 2026-11-17 ([SDD 12.1절](../../sdd/12-ADR/ADR-058-deploy-manually-this-semester.md))

#### Context

이유: 보안, 종속성.

#### Decision

배포는 운영자가 서버에서 배포 스크립트를 실행하는 수동 방식이다. 2026-11-19 CI가 들어온 뒤 다시 보고 그대로 둔다.

#### Alternatives

버린 것: GitHub Actions 자동 배포(SSH 키를 Actions 시크릿에 두고 22번을 열어야 함).

#### Consequences

기록 없음
