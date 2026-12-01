### ADR-066 health와 version.txt로 릴리스 확인

- Status: Accepted, 2026-11-19 (BE 세션 결정, 2026-11-19)

#### Context

기록 없음

#### Decision

배포 스크립트의 새 릴리스 확인은 `/api/health/` 200과 nginx가 내주는 `dist/version.txt` = 태그 커밋이다(11.4절).

화면 푸터 버전은 SIP 4.2절에서 사람이 본다.

#### Alternatives

버린 것: 빌드 결과 JS에서 커밋 문자열 찾기(화면 푸터가 아직 없어 늘 실패, 화면 코드 형태에 묶임).

#### Consequences

기록 없음
