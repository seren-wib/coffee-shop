## 12. 설계 근거

기술 결정이다. 바뀌면 옛 항목은 두고 새 항목을 단다. 요구사항 수준 정책은 [SRS 7절](../../srs/7-ADR/README.md)에 있다.

| ADR | 결정 | 상태 | 날짜 |
| --- | --- | --- | --- |
| [ADR-036](ADR-036-use-cloudflare-proxy-full-strict.md) | Cloudflare 프록시와 Full (strict) | Accepted | 2026-11-17 |
| [ADR-037](ADR-037-run-on-single-ec2-with-nginx.md) | EC2 한 대와 nginx 배치 | Accepted | 2026-11-17 |
| [ADR-038](ADR-038-keep-sqlite-in-production.md) | 운영 DB로 SQLite 유지 | Accepted | 2026-11-17 |
| [ADR-039](ADR-039-use-custom-user-model-with-email.md) | 이메일 로그인 커스텀 사용자 모델 | Accepted | 2026-11-17 |
| [ADR-040](ADR-040-disable-django-admin-in-production.md) | 운영에서 Django 관리 사이트 제외 | Accepted | 2026-11-17 |
| [ADR-041](ADR-041-make-django-models-schema-source.md) | 테이블 정의 원본은 모델과 마이그레이션 | Accepted | 2026-11-17 |
| [ADR-042](ADR-042-use-seoul-timezone.md) | Asia/Seoul 시간대 | Accepted | 2026-11-17 |
| [ADR-043](ADR-043-store-weight-options-as-codes.md) | 옵션 용량 코드 저장 | Accepted | 2026-11-17 |
| [ADR-044](ADR-044-rename-order-time-column.md) | 주문 시각 열 이름 변경 | Accepted | 2026-11-17 |
| [ADR-045](ADR-045-store-courier-as-code.md) | 택배사 코드 저장 | Accepted | 2026-11-17 |
| [ADR-046](ADR-046-number-pg-order-id-per-attempt.md) | 결제 시도별 PG 주문 번호 | Accepted | 2026-11-17 |
| [ADR-047](ADR-047-cancel-at-pg-before-database.md) | 관리자 취소는 PG 먼저 | Accepted | 2026-11-17 |
| [ADR-048](ADR-048-store-tokens-in-local-storage.md) | 토큰을 localStorage에 저장 | Accepted | 2026-11-17 |
| [ADR-049](ADR-049-send-new-stock-quantity.md) | 재고 조정은 새 수량 전송 | Accepted | 2026-11-17 |
| [ADR-050](ADR-050-fix-origin-options-in-frontend.md) | 원산지 선택지 프론트엔드 고정 | Accepted | 2026-11-17 |
| [ADR-051](ADR-051-restrict-security-group-ingress.md) | EC2 보안 그룹 ingress 제한 | Accepted | 2026-11-17 |
| [ADR-052](ADR-052-order-whole-cart-or-reject.md) | 장바구니 전체 주문과 409 거절 | Accepted | 2026-11-17 |
| [ADR-053](ADR-053-rate-limit-login-and-signup.md) | 로그인과 가입 rate limit | Accepted | 2026-11-17 |
| [ADR-054](ADR-054-cancel-after-approval-on-amount-mismatch.md) | 금액 불일치 시 승인 후 취소 | Superseded by ADR-064 | 2026-11-17 |
| [ADR-055](ADR-055-set-production-runtime-limits.md) | 운영 수치 설정 | Accepted | 2026-11-17 |
| [ADR-056](ADR-056-add-three-helper-behaviors.md) | SRS 밖 보조 동작 셋 | Accepted | 2026-11-17 |
| [ADR-057](ADR-057-add-two-api-paths.md) | 설계에 필요한 API 경로 둘 | Accepted | 2026-11-17 |
| [ADR-058](ADR-058-deploy-manually-this-semester.md) | 이번 학기 수동 배포 | Superseded by ADR-067 | 2026-11-17 |
| [ADR-059](ADR-059-monitor-with-uptimerobot.md) | UptimeRobot 외부 감시 | Accepted | 2026-11-17 |
| [ADR-060](ADR-060-keep-backups-on-same-volume.md) | 백업을 같은 EBS 볼륨에 보관 | Accepted | 2026-11-17 |
| [ADR-061](ADR-061-keep-domain-only-in-server-config.md) | 운영 도메인은 서버 설정에만 | Accepted | 2026-11-17 |
| [ADR-062](ADR-062-record-privacy-consent-in-one-column.md) | 개인정보 동의 기록은 열 하나 | Accepted | 2026-11-19 |
| [ADR-063](ADR-063-keep-manual-deploy-after-ci.md) | CI 도입 뒤 수동 배포 유지 | Superseded by ADR-067 | 2026-11-19 |
| [ADR-064](ADR-064-close-payment-before-approval-on-amount-mismatch.md) | 금액 불일치 시 승인 전 결제 종료 | Accepted | 2026-11-19 |
| [ADR-065](ADR-065-disable-payments-without-secret-key.md) | 시크릿 키가 없으면 결제 끔 | Accepted | 2026-11-19 |
| [ADR-066](ADR-066-verify-release-by-health-and-version-file.md) | health와 version.txt로 릴리스 확인 | Accepted | 2026-11-19 |
| [ADR-067](ADR-067-deploy-automatically-with-oidc-and-ssm.md) | OIDC와 SSM으로 자동 배포 | Accepted | 2026-11-27 |
| [ADR-068](ADR-068-assume-toss-approval-expiry.md) | 10분 지난 토스 승인 응답 | Proposed | 기록 없음 |
