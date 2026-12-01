### ADR-048 토큰을 localStorage에 저장

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

이유: 종속성, 테스트 용이성.

#### Decision

토큰은 `localStorage`에 두고, 리프레시 토큰 돌려쓰기·폐기 목록은 쓰지 않는다(4.1.3절, 4.1.5절). XSS는 CSP로 막는다(9.6절).

#### Alternatives

버린 것: httpOnly 쿠키(CSRF 대책과 쿠키 설정이 새로 필요하고, SRS FR-54가 브라우저 저장소의 토큰 삭제를 검증함), simplejwt blacklist(로그아웃마다 DB 쓰기, 테이블 둘 추가).

#### Consequences

다시 정하는 신호: 실제 사용자 운영으로 넘어갈 때.
