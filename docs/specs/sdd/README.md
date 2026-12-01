# coffee-shop 설계 명세서 (SDD)

작성일 2026-11-17. 커피 원두 쇼핑몰 시스템을 어떻게 만들지 정한다. 요구사항 명세서(SRS, `docs/specs/srs/`)의 DR·FR·NFR·UC ID를 절마다 달아, 각 설계가 어느 요구사항을 실현하는지 추적한다. 운영 환경은 AWS EC2 한 대와 Cloudflare 도메인이다. SRS와 같이 이번 학기 범위 전체를 1차로 두고 차수는 나누지 않는다. 코드는 이 문서를 따른다. 둘이 어긋나면 같은 PR에서 한쪽을 고친다. 이 문서가 확정되면 테스트 계획서(STP)와 구현으로 넘어간다.

Google Docs: https://docs.google.com/document/d/1PlaC-17Gyowrh1pv8trCXmzSOFiTax6zaEr2K5VWSrA/edit

| 파일 | 내용 | ID |
| --- | --- | --- |
| [1-architecture.md](1-architecture.md) | 아키텍처: 시스템 맥락, 배포 단위, 통신, 데이터 위치, 백엔드 논리 구조 | NFR-19 ~ NFR-21, NFR-28 |
| [2-directories.md](2-directories.md) | 디렉터리 구조와 폴더 규칙 | NFR-29, NFR-31, NFR-32 |
| [3-spikes.md](3-spikes.md) | 스파이크: SQLite 동시 주문, 토스페이먼츠 승인·취소 (둘 다 2026-11-19에 돌림, 3.2는 6단계만 못 잼) | NFR-15 |
| [4-components/](4-components/README.md) | 컴포넌트 설계: 부품 9개, 상태 기계, 시퀀스 | FR-1 ~ FR-58, FR-60 |
| [5-classes/](5-classes/README.md) | 클래스·모듈 명세: 백엔드 모델, 서비스 함수, 뷰, 시리얼라이저의 시그니처·반환·예외 | FR-1 ~ FR-9, FR-11 ~ FR-53, FR-55 ~ FR-58, FR-60, DR, NFR |
| [6-data-model.md](6-data-model.md) | 데이터 모델: ERD, 테이블 8개, 제약, 택배사 조회 주소 | DR-1 ~ DR-16, DR-18 ~ DR-20, DR-23, DR-24 |
| [7-screens.md](7-screens.md) | 화면 설계: 라우트, 레이아웃, 디자인 가이드, 화면 16개 | SCR-01 ~ SCR-15, NFR-30, NFR-33, NFR-34, NFR-36 |
| [8-api.md](8-api.md) | API 설계 규칙: 오류 형식, 경로 묶음별 인증, 페이지네이션 | NFR-9 ~ NFR-11, NFR-28 |
| [9-security.md](9-security.md) | 보안과 개인정보: 해시, 전송 암호화, 접근 통제, 시크릿, 로그, CSP | NFR-4 ~ NFR-11, NFR-13, NFR-18, NFR-35, NFR-42 |
| [10-environment.md](10-environment.md) | 환경과 시크릿: 변수 이름과 설정 위치 | NFR-13 |
| [11-deployment.md](11-deployment.md) | 배포: 브랜치 모델, 서버 배치, nginx, 배포 흐름, 백업·감시 | NFR-22 ~ NFR-25, NFR-39 ~ NFR-41, NFR-43, FR-61 ~ FR-63 |
| [12-ADR/](12-ADR/README.md) | 설계 근거: 확정한 기술 결정과 미결 | ADR-036 ~ ADR-068 |
