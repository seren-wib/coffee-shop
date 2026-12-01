### ADR-054 금액 불일치 시 승인 후 취소

- Status: Superseded by [ADR-064](ADR-064-close-payment-before-approval-on-amount-mismatch.md), 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17. [2026-11-19 항목](ADR-064-close-payment-before-approval-on-amount-mismatch.md)이 대신한다)

#### Context

기록 없음

#### Decision

결제 금액이 다르면 SRS FR-27 검증대로 승인한 뒤 PG에 취소를 요청한다(4.6.3절).

#### Alternatives

버린 것: 승인 전에 서버 저장 금액과 비교해 막기(토스 가이드가 권하지만 SRS FR-27 검증 "금액이 다른 확인 요청 후 결제 `CANCELLED`"와 결과 상태가 다름).

#### Consequences

다시 정하는 신호: 3.2절 스파이크 4단계에서 토스가 다른 금액의 승인을 거절하면, 승인 전 비교로 바꾸고 SRS FR-27 검증을 고친다.
