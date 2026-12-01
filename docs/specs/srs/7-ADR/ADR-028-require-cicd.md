### ADR-028 CI/CD 요구사항

- Status: Accepted, 2026-11-27 (팀장 결정)
  일부("CD, 수동 실행"과 버린 것 "Actions 자동 배포")는 [ADR-033](ADR-033-require-automatic-deployment.md)이 대신한다.

#### Context

이유: 보안, 테스트 용이성. HW1이 실행 환경을 "로컬 PC에서만"으로 잡아 빠졌던 것을 정정한다.

#### Decision

CI/CD를 요구사항에 넣는다(NFR-37 ~ NFR-39, FR-61, FR-62, UC-15). 채택: GitHub Actions가 PR과 `main` push마다 검사하고(CI), 배포는 운영자가 CI를 통과한 `main` 커밋의 릴리스 태그로 서버에서 배포 명령을 실행한다(CD, 수동 실행).

#### Alternatives

버린 것: Actions 자동 배포(SSH 키를 Actions 시크릿에 두고 22번을 GitHub 주소 대역에 열어야 함), CI 없이 PR 작성자가 확인(깨진 `main`을 막을 수단이 없음), 검사·배포 조건을 STP·SDD에만 두기(HW1처럼 범위가 "로컬 시연"으로 읽히고 SRS에서 테스트·배포까지 추적이 끊김).

#### Consequences

기록 없음
