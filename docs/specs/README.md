# coffee-shop 문서

<!-- 세션은 이 파일부터 읽고, 필요한 파일만 연다. ID는 grep -rn "FR-12" docs/specs. -->

Drive 폴더: 내 드라이브 [`projects-docs/coffee-shop`](https://drive.google.com/drive/folders/1cb-Z4lY-fqSHFXUT3KI3MllRmI_Y-s9g) (단계 문서 Google Docs와 [이 README의 사본](https://docs.google.com/document/d/1gdSDlOh_INJqrFPko7QyC5nyloL6-fJK-RmpTBtEBl4/edit)). `main`에 머지될 때마다 `.github/workflows/docs-sync.yml`이 덮어쓴다. Google Docs에서 고치지 않는다. 과제 제출 합본은 따로 `소프트웨어공학/hw/hw1`, `hw/hw2`에 있다.

## 문서 구조를 이렇게 나눈 이유와 출처

(2026-12-01 추가)

### 출처

폴더와 절 구성은 팀장이 이전 프로젝트에서 쓰던 구조를 따른다. 단계 문서 6종은 각각 아래 표준을 따르고, 절은 그 표준의 항목에 대응한다.

| 문서 | 따르는 표준 |
| --- | --- |
| SPMP | IEEE 16326 (project management plan, 이전 IEEE 1058) |
| SRS | ISO/IEC/IEEE 29148 (이전 IEEE 830). 요구사항 하나에 하나만 적는 규칙(singular)과 [가정, 제약, 의존성](srs/1-overview.md) 절이 여기서 왔다 |
| SDD | IEEE 1016. 아키텍처(context, composition), 컴포넌트(interface, interaction, state dynamics), 클래스(logical), 데이터 모델(information), 화면·API(interface), 설계 근거(design rationale)처럼 절이 viewpoint에 대응한다 |
| STP | ISO/IEC/IEEE 29119-3 (이전 IEEE 829) |
| SIP | MIL-STD-498 SIP |
| SMP | IEEE 14764 |

- ADR은 IEEE 1016의 design rationale을 Nygard ADR 형식(Status, Context, Decision, Alternatives, Consequences)으로 적는다.
- 그림의 종류와 표기법은 시스템분석및설계 강의를 기준으로 했다. wireframe처럼 강의 범위 밖의 그림도 있다.

### 이렇게 나눈 이유

- **단계별 문서**: 계획, 요구사항, 설계, 테스트, 설치, 유지보수는 순서가 있는 단계이고 문서마다 따르는 표준이 다르다. 앞 단계 문서를 확정한 뒤 다음 단계로 넘어간다([SRS](srs/README.md)가 확정되면 SDD로, [SDD](sdd/README.md)가 확정되면 STP와 구현으로).
- **절마다 파일 하나**: 이 README를 먼저 읽고 작업에 필요한 파일만 연다. 한 가지를 확인하려고 문서 폴더 전체를 읽지 않는다. 300줄쯤을 넘는 파일은 영역별로 다시 나눈다. SRS 3, SDD 4, SDD 5, STP 6처럼 영역이 여럿인 절은 폴더다.
- **ID로 문서와 코드를 연결**: DR, FR, NFR, UC, SCR, ADR ID를 쓴다. 절 번호는 위치에 묶여 있어서, ID로 이을 수 있는 곳은 ID로 잇는다. 내용은 복사하지 않고 한 곳에만 둔다. SDD는 절마다 요구사항 ID를 달아 어느 요구사항을 실현하는지 추적하고, 테스트 이름과 PR 본문도 요구사항 ID를 적는다. 요구사항 ID는 머지 뒤에 번호를 다시 매기거나 재사용하지 않는다. `grep -rn "FR-12" docs/specs`로 찾는다.
- **원본은 레포 Markdown, Google Docs는 사본**: 이유는 유지보수성이다. Google Docs에서 직접 고치면 이력과 리뷰가 레포에 남지 않는다([ADR-005](spmp/8-ADR/ADR-005-keep-doc-sources-in-repo.md)). 문서도 코드처럼 issue와 PR로 고치고, `main`에 머지되면 `docs-sync`가 사본을 덮어쓴다.
- **결정마다 ADR 파일 하나**: 결정, 상태, 날짜와 버린 대안을 결정 단위로 남긴다. 결정이 바뀌면 새 ADR을 쓰고 옛 파일은 남긴 채 Status만 `Superseded`로 바꾸는 것이 규칙이다. 번호는 프로젝트 전체에서 한 번만 매기고 재사용하지 않는다. 범위와 일정은 [SPMP](spmp/8-ADR/README.md), 요구사항 수준의 정책은 [SRS](srs/7-ADR/README.md), 기술 선택은 [SDD](sdd/12-ADR/README.md)에 둔다. 당시 기록이 없는 칸은 "기록 없음"으로 둔다.

## 문서 목록

| 문서 | 폴더 | Google Docs | ID 범위 |
| --- | --- | --- | --- |
| 프로젝트 계획서 (SPMP) | [spmp/](spmp/README.md) | [열기](https://docs.google.com/document/d/12f9rIr1QTdR_3I-XFNKyRkMnlw4ITTjanMyF-jLX8vE/edit) | ADR-001 ~ ADR-015 |
| 요구사항 명세서 (SRS) | [srs/](srs/README.md) | [열기](https://docs.google.com/document/d/1hB4BEwVzEQwhsS1WoaLX-pkCMCrKybRVRqFK8RpknAg/edit) | DR-1 ~ DR-24, FR-1 ~ FR-63, NFR-1 ~ NFR-43, UC-1 ~ UC-15, ADR-016 ~ ADR-035 |
| 설계 명세서 (SDD) | [sdd/](sdd/README.md) | [열기](https://docs.google.com/document/d/1PlaC-17Gyowrh1pv8trCXmzSOFiTax6zaEr2K5VWSrA/edit) | ADR-036 ~ ADR-068 |
| 테스트 계획서 (STP) | [stp/](stp/README.md) | [열기](https://docs.google.com/document/d/1I-p7EKPVUYGA_oiGZJ9TSVgx9cXEb-q9H8rGxYRFb0Q/edit) | |
| 설치 계획서 (SIP) | [sip/](sip/README.md) | [열기](https://docs.google.com/document/d/1aWak-aiFeJwPIUQ34yuOHpkcLaF5M0V-BJD6rZjnhGc/edit) | |
| 유지보수 계획서 (SMP) | [smp/](smp/README.md) | [열기](https://docs.google.com/document/d/1HqfxFlVrzym1OOGUv7pGuzedpWU19bjh1pi1Zks1yAE/edit) | |

## 질문별 위치

(2026-12-01 추가) 그림 파일은 모두 [`docs/images/`](../images/)에 있다.

| 질문 | 문서 | 그림 | 코드 |
| --- | --- | --- | --- |
| 스키마 | [SDD 6 데이터 모델](sdd/6-data-model.md) (6.1 ~ 6.8 table별, 6.9 상태 열이 바뀌는 곳) | [erd-conceptual](../images/erd-conceptual.drawio.svg), [erd-physical](../images/erd-physical.drawio.svg) | [`backend/users/models.py`](../../backend/users/models.py), [`backend/products/models.py`](../../backend/products/models.py), [`backend/orders/models.py`](../../backend/orders/models.py); migration: [`backend/users/migrations/`](../../backend/users/migrations/), [`backend/products/migrations/`](../../backend/products/migrations/), [`backend/orders/migrations/`](../../backend/orders/migrations/) |
| 컴포넌트 | [SDD 4 컴포넌트 설계](sdd/4-components/README.md) (부품 9개). package diagram은 [SDD 1](sdd/1-architecture.md) | [package-diagram](../images/package-diagram.drawio.svg) | React 공통 UI: [`frontend/src/components/`](../../frontend/src/components/) |
| 클래스 | [SDD 5 클래스·모듈 명세](sdd/5-classes/README.md) | [class-diagram-overview](../images/class-diagram-overview.drawio.svg), [class-diagram-users](../images/class-diagram-users.drawio.svg), [class-diagram-products](../images/class-diagram-products.drawio.svg), [class-diagram-orders-models](../images/class-diagram-orders-models.drawio.svg), [class-diagram-orders-services](../images/class-diagram-orders-services.drawio.svg), [class-diagram-orders-payments](../images/class-diagram-orders-payments.drawio.svg), [class-diagram-common](../images/class-diagram-common.drawio.svg), [object-diagram-order](../images/object-diagram-order.drawio.svg), [crc-cards](../images/crc-cards.drawio.svg) | [`backend/users/models.py`](../../backend/users/models.py), [`backend/products/models.py`](../../backend/products/models.py), [`backend/orders/models.py`](../../backend/orders/models.py), [`backend/users/services.py`](../../backend/users/services.py), [`backend/products/services.py`](../../backend/products/services.py), [`backend/orders/services.py`](../../backend/orders/services.py) |
| 화면 | [SDD 7 화면 설계](sdd/7-screens.md) (SCR-01 ~ SCR-15) | 화면별 wireframe은 [SDD 7](sdd/7-screens.md) 안에, [screen-navigation](../images/screen-navigation.drawio.svg) | [`frontend/src/pages/`](../../frontend/src/pages/), [`frontend/src/pages/admin/`](../../frontend/src/pages/admin/) |
| API | [SDD 8 API 설계 규칙](sdd/8-api.md), 목록은 [SRS 6 외부 인터페이스](srs/6-interfaces.md) | - | [`backend/config/urls.py`](../../backend/config/urls.py), [`backend/users/urls.py`](../../backend/users/urls.py), [`backend/products/urls.py`](../../backend/products/urls.py), [`backend/orders/urls.py`](../../backend/orders/urls.py), [`backend/users/views.py`](../../backend/users/views.py), [`backend/products/views.py`](../../backend/products/views.py), [`backend/products/admin_views.py`](../../backend/products/admin_views.py), [`backend/orders/views.py`](../../backend/orders/views.py) |
| 요구사항 | [SRS 3 FR](srs/3-functional/README.md), [SRS 4 NFR](srs/4-nonfunctional.md), [SRS 2 DR](srs/2-domain.md) | - | ID 찾기: `grep -rn "FR-12" docs/specs` |
| use case | [SRS 5 사용사례](srs/5-use-cases.md) (UC-1 ~ UC-15, 5.3 추적표). sequence diagram은 [SDD 4](sdd/4-components/README.md)의 각 부품 파일 | [usecase-diagram](../images/usecase-diagram.drawio.svg), [activity-order-payment](../images/activity-order-payment.drawio.svg), [activity-cancel-request](../images/activity-cancel-request.drawio.svg), [activity-release-deploy](../images/activity-release-deploy.drawio.svg) | - |
| 상태 전이 | [SDD 6.9](sdd/6-data-model.md), 상태 기계는 [4 주문](sdd/4-components/5-orders.md)·[4 결제](sdd/4-components/6-payments.md) | [state-order](../images/state-order.drawio.svg), [state-payment](../images/state-payment.drawio.svg) | [`backend/orders/models.py`](../../backend/orders/models.py) (`OrderStatus`, `PaymentStatus`) |
| 결제 흐름 | [SDD 4 결제](sdd/4-components/6-payments.md) | [sequence-uc06-payment-start](../images/sequence-uc06-payment-start.drawio.svg), [sequence-uc06-payment-confirm](../images/sequence-uc06-payment-confirm.drawio.svg), [activity-order-payment](../images/activity-order-payment.drawio.svg) | [`backend/orders/payments.py`](../../backend/orders/payments.py), [`backend/orders/pg.py`](../../backend/orders/pg.py) |
| 주문 생성 알고리즘 | [SDD 4 주문](sdd/4-components/5-orders.md) | [sequence-uc05-order](../images/sequence-uc05-order.drawio.svg) | [`backend/orders/services.py`](../../backend/orders/services.py) |
| 아키텍처 | [SDD 1 아키텍처](sdd/1-architecture.md), [SDD 2 디렉터리 구조](sdd/2-directories.md) | [system-architecture](../images/system-architecture.drawio.svg), [system-context](../images/system-context.drawio.svg), [package-diagram](../images/package-diagram.drawio.svg) | - |
| 배포·CI/CD | [SDD 11 배포](sdd/11-deployment.md), [SIP](sip/README.md), [STP 7 CI](stp/7-ci.md). 자동 배포는 꺼져 있고 배포는 수동 태그 배포다 | [deployment-diagram](../images/deployment-diagram.drawio.svg), [cicd-pipeline](../images/cicd-pipeline.drawio.svg), [activity-release-deploy](../images/activity-release-deploy.drawio.svg) | [`deploy/`](../../deploy/), [`.github/workflows/`](../../.github/workflows/) |
| CRUD | [SDD 6 데이터 모델](sdd/6-data-model.md) | [crude-matrix](../images/crude-matrix.drawio.svg) | - |
| 조직 | [SPMP 5.1 조직](spmp/5-organization-risk.md) | [org-chart](../images/org-chart.drawio.svg) | - |
| 일정 | [SPMP 3 작업과 일정](spmp/3-schedule.md) | [wbs](../images/wbs.drawio.svg), [cpm-network](../images/cpm-network.drawio.svg), [gantt-chart](../images/gantt-chart.drawio.svg) | - |
| 테스트 | [STP](stp/README.md): [2 단위](stp/2-unit.md), [3 통합](stp/3-integration.md), [9 인수](stp/9-acceptance.md). 4 화면·5 종단 절은 빈 틀이다 | [test-layers](../images/test-layers.drawio.svg) | [`backend/common/tests/`](../../backend/common/tests/), [`backend/users/tests/`](../../backend/users/tests/), [`backend/products/tests/`](../../backend/products/tests/), [`backend/orders/tests/`](../../backend/orders/tests/); 화면 테스트: [`frontend/src/`](../../frontend/src/)의 `*.test.jsx` |
| 왜 이렇게 했는지 (설계 결정) | ADR: [SPMP 8](spmp/8-ADR/README.md), [SRS 7](srs/7-ADR/README.md), [SDD 12](sdd/12-ADR/README.md) | - | - |
| 보안 | [SDD 9 보안과 개인정보](sdd/9-security.md) | - | 관리자 권한: [`backend/common/permissions.py`](../../backend/common/permissions.py); 기본 인증과 요청 제한: [`backend/config/settings.py`](../../backend/config/settings.py); 본인 객체만 조회: [`backend/users/views.py`](../../backend/users/views.py), [`backend/orders/views.py`](../../backend/orders/views.py); CSP와 보안 헤더: [`deploy/nginx/coffee-shop-security-headers.conf`](../../deploy/nginx/coffee-shop-security-headers.conf) |
| Google Docs 동기화 (단계 문서 6개와 이 README) | 이 README 위쪽, [STP 7 CI](stp/7-ci.md), [SDD 2 디렉터리 구조](sdd/2-directories.md) | - | [`.github/workflows/docs-sync.yml`](../../.github/workflows/docs-sync.yml), [`.github/scripts/build-docs.mjs`](../../.github/scripts/build-docs.mjs) |

## 다른 사람이 이 문서만으로 결과를 낼 수 있는지

(2026-12-02 추가)

이 문서는 `docs/specs/`의 단계 문서와 [`docs/images/`](../images/)의 그림을 함께 가리킨다. 이 문서를 만든 사람이나 대화 기록이 없어도, 기능 구현에 필요한 요구사항, 알고리즘, schema, API, 클래스를 문서에서 찾을 수 있게 만들었다. 문서만 받은 제삼자(사람이나 새 Claude 세션)가 구현해서 테스트까지 통과하는지는 재지 않았다.

### 결과를 내는 방법

구현할 기능의 요구사항 ID 하나에서 시작한다. `grep -rn "FR-23" docs/specs`로 그 ID를 적은 곳을 찾고, 아래 순서로 읽는다.

| 순서 | 확인할 것 | 위치 |
| --- | --- | --- |
| 1 | 요구사항과 검증 기준 | [SRS 3 FR](srs/3-functional/README.md)의 검증 열, 관련 [DR](srs/2-domain.md)·[NFR](srs/4-nonfunctional.md) |
| 2 | 흐름 | [SRS 5 사용사례](srs/5-use-cases.md)와 5.3 추적표(UC → FR, SCR, 테스트 파일) |
| 3 | 알고리즘, 오류 응답 | [SDD 4 컴포넌트 설계](sdd/4-components/README.md)의 해당 부품 |
| 4 | schema | [SDD 6 데이터 모델](sdd/6-data-model.md) |
| 5 | API | [SRS 6.2 API](srs/6-interfaces.md), 공통 규칙은 [SDD 8](sdd/8-api.md) |
| 6 | 클래스·함수 시그니처 | [SDD 5 클래스·모듈 명세](sdd/5-classes/README.md) |
| 7 | 화면 | [SDD 7 화면 설계](sdd/7-screens.md)의 SCR ID |
| 8 | 이유 | 위 절이 가리키는 ADR |

결과가 맞는지는 1번의 검증 열과 [STP](stp/README.md)로 확인한다.

문서만으로 되지 않는 것:

- 토스페이먼츠 키 같은 시크릿 값은 레포와 문서에 없다. 변수 이름은 [SDD 10](sdd/10-environment.md)에 있고, 시크릿 키가 없으면 결제가 꺼진다(FR-60).
- 운영 서버와 도메인 접속 권한은 문서로 얻을 수 없다.
- 토스 승인의 10분 만료 응답은 재지 못했고 가정이다([ADR-068](sdd/12-ADR/ADR-068-assume-toss-approval-expiry.md)).
- STP의 4 화면 절과 5 종단 절은 빈 틀이다.

### 예시

> **요청**: "Claude, 주문 생성을 구현해줘."
>
> **답**: "네. 요구사항 FR-23과 DR-8, DR-10 ~ DR-15, DR-18, NFR-14 ~ NFR-16, 사용사례 UC-5를 확인했습니다. 알고리즘은 SDD 4.5.3 주문 생성(주문번호는 4.5.2, 상태 전환은 4.5.1, 재고 차감 `decrease_stock`은 4.7.6), schema는 SDD 6.2 `user_addresses`, 6.3 `products`, 6.4 `product_options`, 6.5 `cart_items`, 6.6 `orders`, 6.7 `order_items`, API는 SRS 6.2의 `POST /api/orders/`(규칙은 SDD 8), 클래스·함수는 SDD 5.3.3 `create_order(user, *, address_id=None, address=None)`, 5.3.9 `OrderListView`, 5.3.10 `OrderCreateSerializer`, 화면은 SDD 7.6 SCR-06, 결정은 ADR-042, ADR-052입니다. 이대로 주문 생성을 구현하겠습니다. 완료 기준은 FR-23의 검증 열입니다. 201과 `status=PENDING`, 주문번호 형식 DR-11, 재고 차감과 장바구니 항목 삭제, 한 항목이라도 재고가 모자라면 409이고 재고와 장바구니는 그대로여야 합니다."

## 헷갈리기 쉬운 것

| 말 | 구분 | 보여줄 것 |
| --- | --- | --- |
| 스키마 | ERD와 SDD 6은 설계 문서이고, 실제 schema는 migration이 만든 DB 구조다 | 실제 DB를 물으면 각 앱의 `migrations/` ([users](../../backend/users/migrations/0001_initial.py), [products](../../backend/products/migrations/0001_initial.py), [orders](../../backend/orders/migrations/0001_initial.py)와 그 뒤 번호 파일), 또는 `backend/`에서 `python manage.py dbshell`을 열고 `.schema orders`. table 이름: `users`, `user_addresses`, `products`, `product_options`, `cart_items`, `orders`, `order_items`, `payments` |
| 컴포넌트 | SDD 4의 component는 기능 영역 모듈이고, React component는 `frontend/src/components/`다 | 어느 쪽을 묻는지 먼저 확인한다. [SDD 4](sdd/4-components/README.md), [`frontend/src/components/`](../../frontend/src/components/) |
| 관리자 화면 | Django admin은 `DEBUG=True`일 때만 켜지고([`backend/config/urls.py`](../../backend/config/urls.py)) 운영에는 없다 | 앱의 관리자 화면 [SCR-11 ~ SCR-14](sdd/7-screens.md) (`/admin/products`, `/admin/orders`) |
| Docs의 그림 | Google Docs는 SVG를 보여주지 못한다 | `docs-sync`가 `images.weserv.nl`로 SVG를 PNG(폭 1600px)로 바꿔 HTML에 넣고 Docs를 덮어쓴다([`docs-sync.yml`](../../.github/workflows/docs-sync.yml)) |
