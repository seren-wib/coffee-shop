## 5. 클래스·모듈 명세

백엔드(`backend/`)의 클래스와 모듈을 코드 구조대로 적는다. 4절이 "요청이 오면 무슨 일이 일어나는가"를 기능 단위로 적은 것이라면, 이 절은 "어느 클래스와 함수가 그 일을 맡는가"를 코드 단위로 적는다. 처리 순서와 규칙은 4절이 원본이고 여기서 다시 적지 않는다. 두 절은 요구사항 ID(FR, DR, NFR)로 잇는다. 같은 ID가 달린 4절 소절이 그 함수의 처리 설명이다.

프론트엔드 컴포넌트는 화면 설계의 라우트 표에 화면별로 적는다.

| 파일 | 앱 | 모델 | 공개 함수 | 뷰 | 시리얼라이저 | 그 밖의 클래스 |
| --- | --- | --- | --- | --- | --- | --- |
| [1-users.md](1-users.md) | 5.1 users | 4 | 6 | 8 | 5 | 1 (관리 명령) |
| [2-products.md](2-products.md) | 5.2 products | 6 | 12 | 8 | 8 | 1 (관리 명령) |
| [3-orders.md](3-orders.md) | 5.3 orders | 8 | 30 | 18 | 18 | 4 (PG) |
| [4-common.md](4-common.md) | 5.4 common, config | 0 | 7 | 0 | 0 | 3 |

공개 함수 55개, 내부 함수 31개, 클래스 92개다(2026-12-01 변경. 이전에는 내부 함수 29개. 2026-11-28, `backend/` 기준. 테스트, 마이그레이션, 설정 파일, 앱 등록용 `apps.py`는 뺐다).

### 5.0 표기 규칙

- 단위: 업무 규칙은 클래스 메서드가 아니라 모듈 함수(`services.py`, `payments.py`, `queries.py`)에 있다(디렉터리 규칙). 그래서 서비스는 모듈을 단위로 삼아 함수를 적고, 모델·뷰·시리얼라이저는 클래스를 단위로 적는다.
- 공개 함수: 소제목 아래 세 줄을 적는다. 시그니처, 반환과 예외, 요구사항 ID. 매개변수는 이름만으로 뜻이 드러나지 않을 때만 풀어 적는다.
- 내부 함수: 이름이 밑줄로 시작하고 같은 모듈 안에서만 부른다. 이름과 하는 일을 한 줄로 적는다.
- 예외: 업무 규칙 위반은 `DomainError(code, message, status)`로 던진다(5.4.1). "409 `OUT_OF_STOCK`"처럼 상태 코드와 오류 코드로 적는다. 입력 형식 오류는 시리얼라이저가 400 `VALIDATION_ERROR`로 먼저 막으므로 서비스 함수에는 적지 않는다.
- 트랜잭션: `services.py`와 `payments.py`의 함수는 따로 적지 않으면 함수 전체가 `transaction.atomic()` 한 번이다. 이 모듈들에서 아닌 함수만 "트랜잭션 밖"이라고 적는다. 그 밖의 모듈(조회, 주문번호, 택배사, PG, common, config)의 함수는 트랜잭션을 열지 않는다.
- 모델: 열과 제약은 데이터 모델 절이 원본이다. 여기에는 클래스 이름, 맡는 일, 테이블, 직접 정의한 메서드만 적는다. `__str__`은 적지 않는다.
- 뷰: 클래스 하나가 경로 하나다. HTTP 메서드, 부르는 서비스 함수, 요구사항 ID를 표 한 줄로 적는다. 권한은 따로 적지 않으면 로그인한 회원(`IsAuthenticated`)이다.
- 시리얼라이저: 클래스 이름과 맡는 일을 표 한 줄로 적는다.
- 이 절의 함수 이름과 시그니처는 코드와 글자까지 같아야 한다. 클래스 표의 메서드는 `self`를 뺀 매개변수만 적는다. 코드가 바뀌면 같은 PR에서 이 절을 고친다.

### 5.0.1 클래스 다이어그램

이 절의 그림은 표를 그림으로 옮긴 것이다. 표가 원본이고, 둘이 어긋나면 표와 코드를 따른다(2026-12-01 추가). 여기에는 package와 그 사이 의존을 보이는 개요를 두고, 앱별 class diagram은 각 앱 파일 맨 위에 둔다. view와 serializer는 그림에 넣지 않고 표에만 둔다.

![백엔드 package와 그 사이의 의존을 보이는 class diagram 개요](../../../images/class-diagram-overview.drawio.svg)

모델 클래스와 연관(다중성). 열과 제약은 데이터 모델 절이 원본이다.

| 관계 | 다중성 | 종류 |
| --- | --- | --- |
| `User` → `UserAddress` | 1 : 0..* | 연관 |
| `User` → `CartItem` | 1 : 0..* | 연관 |
| `User` → `Order` | 1 : 0..* | 연관 |
| `Product` → `ProductOption` | 1 : 0..* | composition |
| `CartItem` → `ProductOption` | 0..* : 1 | 연관 |
| `Order` → `OrderItem` | 1 : 1..* | composition |
| `OrderItem` → `ProductOption` | 0..* : 1 | 연관 |
| `Order` → `Payment` | 1 : 0..* | 연관 |

주문·결제 서비스 모듈과 의존. 업무 규칙이 모듈 함수에 있어서(5.0) 모듈을 `<<module>>` 클래스로 그렸다. `PaymentsClient`는 코드에 있는 클래스가 아니다. `TossPaymentsClient`와 `FakePaymentsClient`가 같은 메서드(`confirm`, `cancel`, `get`)를 갖는다는 것을 나타낸다(5.3.8).

| 모듈·클래스 | 의존하는 것 |
| --- | --- |
| `orders/views.py`(예: `POST /api/orders/`, `POST /api/payments/confirm/`) | `orders/services.py`, `orders/payments.py` |
| `orders/services.py` | `products/services.py`, `orders/order_number.py`, `orders/payments.py`(`approve_cancel`), `DomainError` |
| `orders/payments.py` | `orders/services.py`(`own_order`), `orders/pg.py`(`get_client()`), `DomainError` |
| `orders/order_number.py` | `DomainError` |
| `products/services.py` | `DomainError` |
| `TossPaymentsClient`, `FakePaymentsClient` | `PaymentsClient`의 메서드(`confirm`, `cancel`, `get`)를 구현 |

### 5.0.2 객체 다이어그램

주문 하나가 만들어진 시점의 객체 스냅샷이다. class diagram이 클래스 사이의 연관을 보인다면 이 그림은 그 연관으로 실제 객체가 어떻게 이어지는지 보인다. 주문 생성(SDD 4.5.3)이 끝나고 결제를 요청한 직후(`Order`는 `PENDING`, `Payment`는 `READY`)의 값이다. 값은 시연용 가짜 데이터이고 속성은 일부만 적었다.

![주문 생성 직후 User, UserAddress, Order, OrderItem 2건, ProductOption, Product, Payment 객체와 그 사이의 link를 보이는 object diagram](../../../images/object-diagram-order.drawio.svg)

### 5.0.3 CRC 카드

핵심 모델 클래스만 카드로 적는다.

![핵심 모델 클래스의 책임과 협력 클래스를 적은 CRC 카드](../../../images/crc-cards.drawio.svg)
