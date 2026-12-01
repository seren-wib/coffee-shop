### ADR-022 비기능 수치 확정

- Status: Accepted, 2026-11-17 (커피샵 Lead 제안, 팀장 위임)

#### Context

이유: 시연 규모(NFR-3)에서 측정 가능하고, 테스트로 확인할 수 있는 값.

#### Decision

비기능 수치를 NFR-1 p95 500ms, NFR-3 주문 500건, NFR-8 액세스 토큰 30분·리프레시 토큰 7일, NFR-23 실패 비율 1%, NFR-25 백업 7개로 정한다.

#### Alternatives

버린 것: simplejwt 기본값 액세스 5분·리프레시 1일(시연 중 재로그인이 잦음), 백업 없음(EC2 디스크 하나에 데이터 전부).

#### Consequences

기록 없음
