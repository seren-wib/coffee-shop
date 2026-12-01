### ADR-057 설계에 필요한 API 경로 둘

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

기록 없음

#### Decision

설계에 필요한 경로 두 개 `POST /api/payments/fail/`(4.6.4절), `GET /api/admin/products/{id}/`(4.7.12절)를 둔다(8.7절).

#### Alternatives

버린 것: 결제창 실패를 기록하지 않음(FR-28 검증을 결제창 실패에서 만족 못 함), 관리자 수정 화면을 목록 응답으로 채우기(목록 형식이 커짐).

#### Consequences

남은 일: SRS 6.2에 두 경로를 더하는 SRS PR(FR-23 본문 수정과 함께, 2026-11-19 반영).
