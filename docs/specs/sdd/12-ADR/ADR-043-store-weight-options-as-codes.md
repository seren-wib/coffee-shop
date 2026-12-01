### ADR-043 옵션 용량 코드 저장

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

이유: 유지보수성.

#### Decision

옵션 용량 저장값을 `200G`, `500G`, `1KG` 코드로 한다(6.0.2절).

#### Alternatives

버린 것: `'200g'` 문자열(다른 열거형과 규칙이 다르고, CHECK 값과 표시 문자열이 섞임).

#### Consequences

기록 없음
