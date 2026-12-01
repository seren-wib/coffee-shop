### ADR-038 운영 DB로 SQLite 유지

- Status: Accepted, 2026-11-17 (커피샵 Lead 결정, 팀장 위임)

#### Context

이유: 비용, 종속성.

#### Decision

운영 DB는 SQLite를 그대로 쓴다. WAL 모드를 켜고, 하루 한 번 `sqlite3 .backup`으로 백업 파일을 만들어 7개를 남긴다(NFR-25).

#### Alternatives

버린 것: RDS(비용과 설정이 늘고, 시연 규모에선 동시 쓰기 부하가 작음).

#### Consequences

NFR-15 동시 주문 테스트에서 잠금 오류가 나면 다시 정한다.
