### ADR-040 운영에서 Django 관리 사이트 제외

- Status: Accepted, 2026-11-17 (커피샵 Lead 결정, 팀장 위임)

#### Context

이유: 보안, 테스트 용이성.

#### Decision

운영 환경에서는 Django 관리 사이트(`/admin/`)를 URL에서 빼고, 개발 환경에서만 연다. 관리자 업무는 FR-36 ~ FR-51, FR-56, FR-57 화면으로, 관리자 계정은 관리 명령(FR-53)으로 만든다.

#### Alternatives

버린 것: 운영에서도 `/admin/` 공개(공격 대상 경로가 하나 늘고, 화면과 별도로 권한을 두 번 관리해야 함).

#### Consequences

기록 없음
