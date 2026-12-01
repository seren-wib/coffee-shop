### ADR-059 UptimeRobot 외부 감시

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17)

#### Context

이유: 비용 0, 서버 밖에서 확인.

#### Decision

외부 감시(NFR-23)는 UptimeRobot 무료 요금제의 HTTP(S) 감시로 5분마다 `/api/health/`를 확인한다(11.5절).

감시 계정은 운영자가 만들고 레포에 적지 않는다.

#### Alternatives

버린 것: Cloudflare Health Checks(유료 요금제 기능), 직접 만든 cron 감시(감시 대상과 같은 서버라 서버가 죽으면 같이 죽음).

#### Consequences

기록 없음
