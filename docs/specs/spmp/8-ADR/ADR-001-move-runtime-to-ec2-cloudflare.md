### ADR-001 실행 환경을 EC2 배포와 Cloudflare 도메인으로 변경

- Status: Accepted, 2026-11-17 (팀장 결정, [SRS 7.1절](../../srs/7-ADR/ADR-016-require-ec2-deployment-with-cloudflare-dns.md))

#### Context

이유: SIP, SMP까지 실제 환경으로 검증한다.

#### Decision

실행 환경을 로컬 PC 시연에서 AWS EC2 배포와 Cloudflare 도메인으로 바꾼다.

#### Alternatives

버린 것: 로컬 PC 시연(평가자가 직접 접속할 수 없고 배포·운영 요구사항을 다룰 수 없음).

#### Consequences

기록 없음
