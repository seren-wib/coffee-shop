## 1. 프로젝트 식별

커피 원두를 온라인으로 파는 쇼핑몰 시스템이다. 고객은 원두를 찾아보고 옵션을 골라 주문·결제하고 배송을 추적한다. 관리자는 원두와 재고, 주문, 배송, 취소를 처리한다. 프론트엔드는 React(Vite), 백엔드는 Django REST Framework, DB는 SQLite이고, AWS EC2 한 대에 배포해 Cloudflare에서 DNS를 관리하는 도메인으로 접속한다(SRS 1.1절, 1.4절).

| 항목 | 내용 |
| --- | --- |
| 이름 | coffee-shop. 레포 `seren-wib/coffee-shop`(공개). 운영 도메인 이름은 문서에 적지 않는다(SRS [ADR-026](../srs/7-ADR/ADR-026-write-domain-as-placeholder.md)) |
| 의뢰인 | 따로 없다. 소프트웨어공학 팀 프로젝트이고, 평가자는 담당 교수다(SRS 1.2절) |
| 개발 | 팀원 3명(SRS 1.2절). 역할은 5.1절(작성 예정) |
| 유형 | 웹 서비스(React 단일 페이지 앱 + REST API), DB(SQLite 파일 하나), 외부 연동(토스페이먼츠 테스트 모드 결제, 택배사 조회 페이지 링크), 운영 환경(AWS EC2, Cloudflare) |
| 마감 | 2026-11-30(월) 23:50, 텀프로젝트 마감(팀장 전달 2026-11-19, 2026-11-27 LMS "텀프로젝트 최종 개발문서" 마감으로 24:00 → 23:50). 시연·평가는 2026-12-09 수업 발표, 시각 미정(SRS [ADR-032](../srs/7-ADR/ADR-032-set-demo-and-availability-window.md), 2026-11-27 확정. 2026-12-01 변경. 이전에는 "2026-12-01 10:00 ~ 12:00") |
| 배경 | HW1: 요구사항과 화면 와이어프레임 제출(로컬 PC 시연 상정). 2026-11-17: 실행 환경을 AWS EC2와 Cloudflare 도메인으로 바꾸고(SRS [ADR-016](../srs/7-ADR/ADR-016-require-ec2-deployment-with-cloudflare-dns.md)) SRS(#60), SDD(#62), 단계 문서 Google Docs 동기화(#64)를 머지. 2026-11-19: SRS·SDD 정정과 개인정보 요구사항(#74), SQLite 동시 주문 스파이크(#73), STP와 일정(#75), CI(#77) 머지 |
