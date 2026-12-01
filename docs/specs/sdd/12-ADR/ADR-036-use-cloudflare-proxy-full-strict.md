### ADR-036 Cloudflare 프록시와 Full (strict)

- Status: Accepted, 2026-11-17 (커피샵 Lead 결정, 팀장 위임)

#### Context

이유: 유지보수성(인증서 갱신 없음), 보안(공개 레포라 원 서버 주소를 숨기는 편이 낫다).

#### Decision

Cloudflare 프록시를 켜고 SSL/TLS 모드는 Full (strict)로 한다. 원 서버(EC2)에는 Cloudflare Origin CA 인증서를 둔다. HTTP → HTTPS 전환은 Cloudflare의 Always Use HTTPS로 한다(NFR-4, NFR-5).

#### Alternatives

버린 것: DNS only + 서버에서 Let's Encrypt(인증서 갱신 작업이 생기고 EC2 주소가 DNS로 그대로 드러남), Flexible 모드(Cloudflare와 EC2 사이가 평문).

#### Consequences

기록 없음
