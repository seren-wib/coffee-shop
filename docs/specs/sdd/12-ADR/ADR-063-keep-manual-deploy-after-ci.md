### ADR-063 CI 도입 뒤 수동 배포 유지

- Status: Superseded by [ADR-067](ADR-067-deploy-automatically-with-oidc-and-ssm.md), 2026-11-19 (Docs 세션 결정, 팀장 위임 2026-11-19. 2026-11-27 SRS NFR-37 ~ NFR-39, [7.1절](../../srs/7-ADR/ADR-028-require-cicd.md)에서 요구사항이 됨)

#### Context

CI(`ci.yml`, STP 7절)가 들어와 [2026-11-17 수동 배포 항목](ADR-058-deploy-manually-this-semester.md)의 "다시 정하는 신호"가 왔다.

이유: 보안, 종속성.

#### Decision

다시 보고 수동 배포를 그대로 둔다(11.4절). CI는 검사만 하고 배포하지 않는다.

운영 배포 태그는 두 CI 작업이 통과한 커밋에만 단다(STP 7절)는 규칙으로 검사 결과를 배포에 잇는다.

#### Alternatives

버린 것: CI 통과 뒤 Actions에서 SSH로 배포(Actions 시크릿에 SSH 키를 두고 22번을 GitHub 주소 대역에 여는 문제는 CI가 생겨도 그대로 남음).

#### Consequences

다시 정하는 신호: 시연·평가 기간 뒤에도 운영을 이어갈 때.
