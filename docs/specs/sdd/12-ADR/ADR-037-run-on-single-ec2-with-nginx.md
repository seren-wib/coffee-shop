### ADR-037 EC2 한 대와 nginx 배치

- Status: Accepted, 2026-11-17 (커피샵 Lead 결정, 팀장 위임)

#### Context

이유: 종속성(서비스 하나), 유지보수성(SIP 절차가 짧음).

#### Decision

운영 환경은 서울 리전(ap-northeast-2)의 EC2 t3.micro 한 대, Ubuntu 24.04 LTS, Elastic IP 하나다. 인스턴스 안에서 nginx가 프론트엔드 빌드 결과(정적 파일)를 `/`로, `/api/`는 gunicorn(Django)으로 넘긴다.

#### Alternatives

버린 것: 프론트엔드를 S3·CloudFront로 따로 배포(서비스가 둘로 늘고 도메인 라우팅이 복잡해짐), Vite 개발 서버 그대로 운영(개발용이라 운영에 맞지 않음), Elastic IP 없이 자동 공인 IP(인스턴스를 멈췄다 켜면 주소가 바뀌어 DNS를 다시 고쳐야 함).

#### Consequences

비용은 SPMP 4절.
