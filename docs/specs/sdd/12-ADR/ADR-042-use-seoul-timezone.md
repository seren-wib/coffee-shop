### ADR-042 Asia/Seoul 시간대

- Status: Accepted, 2026-11-17 (커피샵 Lead 결정, 팀장 위임)

#### Context

이유: DR-11.

#### Decision

`TIME_ZONE = "Asia/Seoul"`, `USE_TZ = True`로 하고, 주문번호 날짜(DR-11)는 `timezone.localdate()`로 정한다.

#### Alternatives

버린 것: UTC 유지(자정 전후 주문의 날짜가 한국 날짜와 하루 어긋남).

#### Consequences

기록 없음
