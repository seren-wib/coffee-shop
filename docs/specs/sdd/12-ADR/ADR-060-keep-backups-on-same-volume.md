### ADR-060 백업을 같은 EBS 볼륨에 보관

- Status: Accepted, 2026-11-17 (SDD 세션 결정, 팀장 위임 2026-11-17. 2026-11-19 변경: 출처 없는 기간 "2주(2026-11-22 ~ 2026-12-06)"를 지움)

#### Context

이유: 운영 기간이 시연·평가 기간(2026-12-01 발표까지, [SRS 7.1절](../../srs/7-ADR/ADR-032-set-demo-and-availability-window.md). 2026-11-27 변경: 이전에는 "날짜는 SRS 7.2 미결")뿐이고 데이터는 시드 명령(NFR-3)으로 다시 만들 수 있음.

#### Decision

백업은 같은 EBS 볼륨에 7개만 두고 인스턴스 밖으로 복사하지 않는다(11.5절).

#### Alternatives

버린 것: S3 복사(IAM 역할과 버킷 설정이 늘어남), EBS 스냅샷 정책(Data Lifecycle Manager 설정과 스냅샷 비용).

#### Consequences

다시 정하는 신호: 실제 주문 데이터를 받게 될 때.
