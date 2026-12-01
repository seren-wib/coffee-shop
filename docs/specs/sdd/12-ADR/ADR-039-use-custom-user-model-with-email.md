### ADR-039 이메일 로그인 커스텀 사용자 모델

- Status: Accepted, 2026-11-17 (커피샵 Lead 결정, 팀장 위임)

#### Context

이유: 유지보수성, 테스트 용이성. 아직 마이그레이션이 없어서 지금 바꾸는 비용이 가장 작다.

#### Decision

`users.User`를 Django 커스텀 사용자 모델(`AbstractBaseUser` + `PermissionsMixin`, `AUTH_USER_MODEL = "users.User"`)로 바꾸고 이메일을 로그인 ID로 쓴다. 비밀번호 열은 Django 규칙대로 `password`가 된다(SRS NFR-6 측정 열 이름도 같이 고친다).

#### Alternatives

버린 것: 지금 모델을 두고 로그인 처리를 직접 작성(토큰 발급, 해시 확인, 권한 확인을 따로 만들어야 하고 simplejwt와 어긋남).

#### Consequences

기록 없음
