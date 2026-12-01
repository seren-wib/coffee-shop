### ADR-064 금액 불일치 시 승인 전 결제 종료

- Status: Accepted, 2026-11-19 (BE 세션 결정, 팀장 위임 2026-11-19)

#### Context

[2026-11-17 "승인한 뒤 PG 취소" 항목](ADR-054-cancel-after-approval-on-amount-mismatch.md)을 대신한다. 다시 정하는 신호가 왔기 때문이다: 3.2절 4단계에서 토스가 결제창과 다른 금액의 승인을 403 `FORBIDDEN_REQUEST`("허용되지 않은 요청입니다.")로 거절했고, 그 결제는 그대로 남아 맞는 금액으로 다시 승인됐다. 그래서 승인 뒤 취소 경로에는 실제로 닿지 않는다.

#### Decision

확인 요청의 `amount`가 결제 시작 때 금액과 다르면 PG를 부르지 않고 결제를 `CANCELLED`(사유 "결제 금액 불일치")로 닫고 409 `PAYMENT_MISMATCH`로 답한다(4.6.3절 3번).

승인 응답의 `totalAmount`가 다를 때의 PG 취소는 방어용으로 남긴다.

#### Alternatives

버린 것: 토스에 그대로 보내 403을 받기(7번 분기를 타서 결제가 `FAILED`가 되고 402 `PAYMENT_FAILED`라 FR-27 검증의 "결제 `CANCELLED`"와 다름).

#### Consequences

SRS FR-27 검증 문구("금액이 다른 확인 요청 후 결제 `CANCELLED`, 주문 `PENDING` 유지")는 그대로 맞으므로 SRS는 고치지 않는다(2026-11-27 SRS FR-27 문장을 이 동작대로 바꿨다).

다시 정하는 신호: 토스가 다른 금액의 승인을 받아들이는 경우가 나올 때.
