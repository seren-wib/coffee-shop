### ADR-044 주문 시각 열 이름 변경

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

이유: SRS FR-30, FR-44 검증 열과 다른 테이블 이름에 맞춤.

#### Decision

주문 시각 열 이름을 `ordered_at`에서 `created_at`으로 바꾼다(6.6절).

#### Alternatives

버린 것: 모델은 `ordered_at`, API만 `created_at`(모델과 API 이름이 갈라짐).

#### Consequences

기록 없음
