### ADR-061 운영 도메인은 서버 설정에만

- Status: Accepted, 2026-11-17 (팀장 결정)

#### Context

이유: 공개 레포에 운영 주소를 남기지 않음, 이름이 바뀌어도 문서를 고칠 필요 없음.

#### Decision

문서에는 운영 도메인 이름을 적지 않고 "도메인"(`<도메인>`)으로만 표기한다. 실제 이름은 운영자가 가진 Cloudflare 영역의 도메인으로, 서버 `.env`의 `ALLOWED_HOSTS`, nginx `server_name`, Origin CA 인증서에만 넣는다(10.1절, 11.3절, SIP 3절).

#### Alternatives

버린 것: EC2 기본 공개 DNS 이름(Cloudflare 프록시와 인증서를 쓸 수 없어 NFR-4, NFR-5를 못 지키고, 이름에 IP가 들어감).

#### Consequences

기록 없음
