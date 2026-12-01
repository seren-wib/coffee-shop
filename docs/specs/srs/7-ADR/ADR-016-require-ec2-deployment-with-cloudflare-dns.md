### ADR-016 EC2 배포와 Cloudflare DNS 요구사항

- Status: Accepted, 2026-11-17 (팀장 결정)

#### Context

이유: 설치·유지보수 계획서(SIP, SMP)까지 실제 환경으로 검증할 수 있다.

#### Decision

실행 환경을 로컬 PC 시연에서 AWS EC2 배포로 바꾸고, 도메인 DNS는 Cloudflare에서 관리한다(NFR-20, NFR-21).

#### Alternatives

버린 것: 로컬 PC 시연(HW1 상정. 평가자가 직접 접속해 볼 수 없고 배포·운영 요구사항을 다룰 수 없음).

#### Consequences

기록 없음
