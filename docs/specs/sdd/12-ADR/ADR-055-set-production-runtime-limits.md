### ADR-055 운영 수치 설정

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

이유: t3.micro 메모리 1GiB, 로그인마다 쓰기 잠금을 잡지 않음.

#### Decision

운영 수치를 gunicorn sync 워커 3개, 요청 시간 제한 30초, 스왑 1GiB로 하고, `last_login`은 갱신하지 않는다(11.2절, 4.1.2절).

#### Alternatives

기록 없음

#### Consequences

워커 메모리는 하나에 60 ~ 80MB로 추정했고 안 쟀다.

다시 정하는 신호: NFR-1 측정 때 메모리·응답 시간.
