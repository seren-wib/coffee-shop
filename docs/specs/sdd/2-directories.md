## 2. 디렉터리 구조

구현이 끝났을 때의 레포 구조다. `(예정)`은 2026-12-01 현재 레포에 없는 것이다. (2026-12-01 변경. 이전에는 "2026-11-17 현재 레포에 없고 구현에서 만드는 것"이었고, 그 뒤 생긴 경로의 표시를 지우고 빠진 경로를 더했다) 텀프로젝트 마감은 2026-11-30 23:50이다. (2026-11-19 변경. 이전에는 출처 없는 날짜 2026-11-22. 2026-11-27 변경: 24:00 → 23:50, LMS 마감) 2026-11-19에 스파이크(#73)와 CI(#77)로 생긴 파일을 반영했다. 테이블 정의의 원본은 모델과 마이그레이션이고 `backend/schema.sql`은 지운다([ADR-041](12-ADR/ADR-041-make-django-models-schema-source.md)).

```
coffee-shop/
├── backend/
│   ├── manage.py
│   ├── requirements.txt          # 고정 버전 의존성 (NFR-19)
│   ├── requirements-dev.txt      # 개발·CI 전용(black). 운영 서버에는 설치하지 않음 (STP 1.3절)
│   ├── config/
│   │   ├── settings.py           # 환경 변수로 운영·개발을 가른다 (10절)
│   │   ├── test_settings.py      # 테스트 설정: 메모리 SQLite, 가짜 시크릿 (STP 1.2절)
│   │   ├── test_settings_file.py # 동시 주문 테스트용 파일 SQLite (NFR-15, STP 1.2절)
│   │   ├── checks.py             # 시작할 때 ALLOWED_HOSTS, 토스 키 검사 (NFR-12, NFR-42)
│   │   ├── urls.py               # /api/ 경로 묶음. /admin/은 DEBUG일 때만 (ADR-040)
│   │   ├── asgi.py               # ASGI 진입점 (운영은 쓰지 않음)
│   │   └── wsgi.py               # gunicorn 진입점
│   ├── common/                   # 앱 공통
│   │   ├── permissions.py        # IsAdminRole (NFR-10)
│   │   ├── pagination.py         # PageNumberPagination 20 (FR-1, 8.4절)
│   │   ├── exceptions.py         # 오류 응답 형식, 업무 예외 → 상태 코드 (8.2절)
│   │   ├── views.py              # GET /api/health/ (FR-52)
│   │   └── tests/                # 공통 모듈과 시작 검사 테스트
│   ├── users/
│   │   ├── apps.py               # 앱 등록 (products, orders에도 있다)
│   │   ├── models.py             # User(커스텀 사용자 모델), UserAddress
│   │   ├── migrations/           # 테이블 정의 원본
│   │   ├── serializers.py        # 가입, 내 정보, 비밀번호, 배송지
│   │   ├── services.py           # 기본 배송지 규칙 (DR-16, DR-17)
│   │   ├── views.py
│   │   ├── urls.py               # /api/auth/, /api/me/
│   │   ├── management/commands/
│   │   │   └── create_admin.py   # 관리자 계정 생성 (FR-53)
│   │   └── tests/                # 테스트 이름 앞에 FR·NFR ID
│   ├── products/
│   │   ├── models.py             # Product, ProductOption, 열거형
│   │   ├── migrations/           # 테이블 정의 원본
│   │   ├── serializers.py
│   │   ├── services.py           # 재고 증감, 판매 상태 전환 (DR-5 ~ DR-7)
│   │   ├── queries.py            # customer_products(), 검색·필터 함수 (FR-1 ~ FR-5, FR-56)
│   │   ├── origins.py            # 원산지 고정 목록 (4.3.7)
│   │   ├── views.py              # 고객용 (4.3)
│   │   ├── admin_views.py        # 관리자용 (4.7)
│   │   ├── urls.py               # /api/products/, /api/admin/products/
│   │   ├── management/commands/
│   │   │   └── seed_demo.py      # 시연 데이터 100·50·500 (NFR-3)
│   │   └── tests/
│   └── orders/
│       ├── models.py             # CartItem, Order, OrderItem, Payment, 열거형
│       ├── migrations/           # 테이블 정의 원본
│       ├── serializers.py
│       ├── services.py           # 장바구니, 주문 생성, 상태 전환 (DR-9 ~ DR-21)
│       ├── order_number.py       # ORD-YYYYMMDD-NNN 생성 (DR-11)
│       ├── payments.py           # 결제 시작·확인·취소 (DR-22 ~ DR-24)
│       ├── pg.py                 # TossPaymentsClient, 테스트용 FakePaymentsClient
│       ├── couriers.py           # 택배사 목록과 조회 주소 (FR-35, 6.10절)
│       ├── views.py              # 회원용 + 관리자용
│       ├── urls.py               # /api/cart/, /api/orders/, /api/payments/, /api/admin/orders/
│       └── tests/
├── frontend/
│   ├── index.html
│   ├── package.json              # npm 스크립트: dev, build, lint(oxlint), test(vitest)
│   ├── .oxlintrc.json            # oxlint 설정 (NFR-29)
│   ├── .env.example              # (예정) VITE_ 변수 이름만 (10.2절)
│   ├── vite.config.js            # 개발 서버의 /api 프록시
│   ├── public/default-bean.svg   # 원두 기본 이미지
│   └── src/
│       ├── main.jsx              # 라우터 장착
│       ├── App.jsx               # 라우트 표 (7.0절)
│       ├── api/
│       │   ├── client.js         # 하나뿐인 axios 인스턴스, 토큰 인터셉터 (NFR-31, FR-10)
│       │   ├── auth.js           # 경로 영역별 호출 함수. client.js만 쓴다
│       │   ├── products.js       # 4.3 원두 조회
│       │   ├── cart.js           # 4.4 장바구니
│       │   ├── orders.js         # 4.5 주문
│       │   ├── payments.js       # 4.6 결제 시작·확인·실패 기록
│       │   ├── addresses.js      # 4.2 배송지
│       │   └── admin.js          # 4.7 관리자 원두, 4.8 관리자 주문
│       ├── auth/                 # 토큰 저장소, RequireAuth·RequireAdmin 경로 보호
│       ├── components/           # layout, 헤더, 입력 칸, 상태 배지, 페이지 버튼, 알림
│       ├── pages/                # 화면 하나에 파일 하나, SCR ID 순서 (7절)
│       │   └── admin/            # SCR-11 ~ SCR-14, React.lazy로 따로 받는다
│       ├── lib/                  # 금액 형식(NFR-33), 상태 한국어 이름(NFR-30), 오류 문구
│       ├── test/                 # Vitest 설정(jsdom)과 테스트 도우미
│       └── index.css             # Tailwind 진입점, 디자인 토큰(@theme)
├── deploy/                       # 운영 설정 틀. 주소·키 값은 넣지 않는다 (SIP 3절)
│   ├── nginx/                    # 사이트 틀(coffee-shop.conf), 보안 헤더, 쿼리 뺀 로그 형식
│   ├── systemd/                  # gunicorn 서비스, 백업 서비스와 timer
│   ├── journald/                 # 로그 200MB 제한
│   ├── gunicorn.conf.py          # 소켓, 워커 3, 30초
│   ├── install.sh                # 처음 한 번: 패키지, 스왑, Node.js, 계정, 폴더, nginx, 단위 (SIP 3.3)
│   ├── cloudflare-real-ip.sh     # Cloudflare 대역 → set_real_ip_from
│   ├── deploy.sh                 # 릴리스 폴더, 의존성, 빌드, 백업, migrate, 링크 전환, 상태 확인 (11.4절, FR-61, FR-62)
│   ├── aws/                      # 자동 배포(비활성 설계) IAM 역할의 신뢰·권한 정책 틀 (SIP 3.6, NFR-43)
│   └── backup.sh                 # sqlite3 .backup, 7개 남기기 (NFR-25)
├── spikes/                       # 설계 전 확인 코드, 스파이크 하나에 폴더 하나 (3절)
├── docs/
│   ├── images/                   # 문서 그림 (아키텍처, 와이어프레임)
│   └── specs/                    # 단계 문서 원본 (spmp, srs, sdd, stp, sip, smp)
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                # backend, frontend 검사 (NFR-37, STP 7절)
│   │   ├── deploy.yml            # ci 통과 뒤 태그, OIDC, SSM으로 deploy.sh. 비활성, 배포는 수동 태그 배포 (11.4절, FR-61)
│   │   └── docs-sync.yml         # main의 docs/specs → Google Docs
│   ├── scripts/build-docs.mjs    # docs-sync가 문서를 합치는 script
│   ├── google-docs.json          # docs-sync 대상 Google Docs 목록
│   └── pull_request_template.md
├── .env.example                  # 환경 변수 이름만 (NFR-13, 10절)
├── .editorconfig, .gitattributes, .prettierrc, pyproject.toml   # 형식 규칙 (NFR-29)
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

### 2.1 폴더 규칙

| 규칙 | 이유 | 요구사항 |
| --- | --- | --- |
| 업무 규칙과 트랜잭션은 각 앱의 `services.py`에만 둔다. 뷰와 시리얼라이저는 서비스를 부른다 | 조건부 UPDATE와 트랜잭션 경계를 한 곳에서 검토하고 단위 테스트한다 | NFR-14, NFR-15 |
| 재고를 바꾸는 코드는 `products/services.py`의 `decrease_stock`, `increase_stock`, `set_stock` 셋뿐이다 | 판매 상태 자동 전환(DR-6, DR-7)이 빠지는 경로를 없앤다 | DR-5 ~ DR-7 |
| 외부 결제 호출은 `orders/pg.py`에만 둔다 | 테스트에서 가짜 클라이언트로 바꾼다 | FR-25 ~ FR-29 |
| 프론트엔드의 HTTP 요청은 `src/api/`의 함수만 보낸다. 그 함수들은 `client.js`만 쓴다 | 토큰 첨부와 재발급을 한 곳에서 한다 | NFR-31, FR-10 |
| 화면 컴포넌트는 `useState`와 props만 쓴다 | 상태 관리 라이브러리를 넣지 않는다 | NFR-32 |
| 테스트는 앱 안 `tests/`에 두고, 이름 앞에 요구사항 ID를 붙인다(`test_fr23_...`) | STP와 추적 | STP 1절 |
| `deploy/`의 파일에는 도메인, 서버 주소, 키 값을 쓰지 않고 환경 변수나 자리표시자로 둔다 | 레포가 공개다 | NFR-13 |
