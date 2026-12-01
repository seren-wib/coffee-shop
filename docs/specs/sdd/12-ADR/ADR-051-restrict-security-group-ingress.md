### ADR-051 EC2 보안 그룹 ingress 제한

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

이유: 보안.

#### Decision

EC2 보안 그룹은 443을 Cloudflare 주소 대역에만, 22를 운영자 주소에만 연다. Cloudflare 대역이 바뀌면 보안 그룹과 nginx `cloudflare-real-ip.conf`를 함께 바꾼다(9.3절, SMP 1절).

#### Alternatives

버린 것: 443 전체 공개(Full strict여도 원 서버로 바로 오는 요청을 받음).

#### Consequences

기록 없음
