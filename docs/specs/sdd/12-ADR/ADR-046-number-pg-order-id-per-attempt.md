### ADR-046 결제 시도별 PG 주문 번호

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

이유: DR-24 재결제, NFR-17과 같은 보존 원칙.

#### Decision

결제 시도마다 PG 주문 번호 `pg_order_id = <주문번호>-P<n>`을 두고, `payment_method`는 NULL 허용, `payments.order_id`는 PROTECT로 한다(4.6.1절, 6.8절).

#### Alternatives

버린 것: 주문번호를 그대로 토스 `orderId`로 쓰기(토스 오류 코드 `DUPLICATED_ORDER_ID` 때문에 재결제가 막힘), CASCADE(환불 근거인 결제 기록이 주문과 함께 지워짐).

#### Consequences

기록 없음
