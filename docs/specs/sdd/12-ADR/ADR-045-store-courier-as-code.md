### ADR-045 택배사 코드 저장

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

이유: 테스트 용이성.

#### Decision

택배사는 코드 `courier_code`(5개)로 저장하고, API는 한국어 이름 `courier_name`과 서버가 만든 `tracking_url`을 내보낸다(6.6절, 6.10절).

#### Alternatives

버린 것: 자유 문자열(조회 링크를 만들 수 없음, [SRS 7.1](../../srs/7-ADR/ADR-024-fix-courier-list.md) 고정 목록과 어긋남).

#### Consequences

기록 없음
