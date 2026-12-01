## 8. 확정 사항과 미결

범위, 제품, 진행 방식 결정이다. 요구사항 수준 정책은 [SRS 7절](../../srs/7-ADR/README.md), 기술 결정은 [SDD 12절](../../sdd/12-ADR/README.md)에 원문이 있고, 여기에는 계획에 걸리는 것만 요약한다.

| ADR | 결정 | 상태 | 날짜 |
| --- | --- | --- | --- |
| [ADR-001](ADR-001-move-runtime-to-ec2-cloudflare.md) | 실행 환경을 EC2 배포와 Cloudflare 도메인으로 변경 | Accepted | 2026-11-17 |
| [ADR-002](ADR-002-use-toss-test-mode-only.md) | 토스페이먼츠 테스트 모드만 사용 | Accepted | 2026-11-17 |
| [ADR-003](ADR-003-single-release-without-phases.md) | 차수를 나누지 않는 1차 범위 | Accepted | 2026-11-17 |
| [ADR-004](ADR-004-omit-production-domain-from-docs.md) | 문서에 운영 도메인 이름 비표기 | Accepted | 2026-11-17 |
| [ADR-005](ADR-005-keep-doc-sources-in-repo.md) | 단계 문서 원본은 레포에 보관 | Accepted | 2026-11-17 |
| [ADR-006](ADR-006-deploy-manually-with-script.md) | 배포 스크립트 수동 실행 | Superseded by ADR-007 | 2026-11-17 |
| [ADR-007](ADR-007-deploy-automatically-with-actions.md) | GitHub Actions 자동 배포로 전환 | Accepted | 2026-11-27 |
| [ADR-008](ADR-008-add-privacy-consent-without-terms.md) | 개인정보 동의 추가, 이용약관 제외 | Accepted | 2026-11-19 |
| [ADR-009](ADR-009-follow-github-flow.md) | GitHub Flow 진행 방식 | Accepted | 2026-09-15 |
| [ADR-010](ADR-010-require-tdd-and-ci-to-merge.md) | TDD 구현과 CI 통과 머지 조건 | Accepted | 2026-11-19 |
| [ADR-011](ADR-011-protect-main-branch.md) | main 브랜치 보호 | Accepted | 2026-11-19 |
| [ADR-012](ADR-012-plan-schedule-to-deadline.md) | 마감 기준 일정 | Accepted | 2026-11-19 |
| [ADR-013](ADR-013-fix-demo-period.md) | 시연·평가 기간과 운영 유지 기간 | Accepted | 2026-11-27 |
| [ADR-014](ADR-014-choose-what-to-cut-on-delay.md) | 일정이 밀릴 때 줄일 대상 | Proposed | 기록 없음 |
| [ADR-015](ADR-015-describe-organization-in-public-repo.md) | 공개 레포의 조직 표기 방식 | Proposed | 기록 없음 |

### 닫은 미결

- (2026-11-27 닫음) 시연·평가 기간. [ADR-013](ADR-013-fix-demo-period.md)로 옮겼다.
