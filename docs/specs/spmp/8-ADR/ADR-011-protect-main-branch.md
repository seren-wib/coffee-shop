### ADR-011 main 브랜치 보호

- Status: Accepted, 2026-11-19 (레포 관리자 결정, STP 7.2절. 2026-11-19 [8.2 미결](README.md)에서 옮김)

#### Context

이유: 승인 0인 대신 자동 검사 통과를 머지 조건으로 지킨다.

#### Decision

`main` 브랜치 보호를 건다. 필수 검사는 `backend`, `frontend`이고, PR 없이 넣지 못하며 필수 승인 수는 0이다. 관리자에게도 적용하고 force push와 삭제는 막는다.

#### Alternatives

기록 없음

#### Consequences

기록 없음
