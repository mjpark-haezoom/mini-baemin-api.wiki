<hr>
<h2>1. 프로젝트 개요</h2>
<ul>
<li>
<p><strong>목표</strong>: 배달 플랫폼 API 서버 구축 (소비자 / 점주 / 운영자 API 분리)</p>
</li>
<li>
<p><strong>프레임워크</strong>: Django REST Framework (DRF)</p>
</li>
<li>
<p><strong>인프라</strong>: Docker, Docker Compose</p>
</li>
<li>
<p><strong>DB</strong>: PostgreSQL</p>
</li>
<li>
<p><strong>WSGI 서버</strong>: Gunicorn</p>
</li>
<li>
<p><strong>Reverse Proxy</strong>: Nginx (로컬 테스트 환경)</p>
</li>
<li>
<p><strong>패키지 관리</strong>: uv (pip 대체)</p>
</li>
<li>
<p><strong>배포</strong>: 로컬 환경 (AWS 등 클라우드는 필요 없음)</p>
</li>
</ul>
<hr>
<h2>2. 개발 일정 (4~5주)</h2>

주차 | 목표 | 세부 작업
-- | -- | --
1주차 | 프로젝트 환경 세팅 | Django, Docker, PostgreSQL 세팅, GitHub Repo 생성, 기본 User 모델 구현
2주차 | 회원/인증 & 기본 API | 회원가입/로그인(JWT), 점주/운영자 권한 구분, ERD 설계 완료
3주차 | 가게/메뉴/장바구니 | 가게 CRUD (운영자 승인), 메뉴 조회/관리, 장바구니 API 구현
4주차 | 주문/결제/리뷰 | 주문 생성 → 상태 변경 API, 결제 Mock API, 리뷰 작성
5주차 | 문서화 & QA | OpenAPI 문서화(Swagger), 상태 다이어그램, 버그 수정, 최종 점검


<hr>
<h2>3. 시스템 아키텍처 (MVP)</h2>
<pre><code>[소비자 Client] → [Consumer API] ┐
[점주 Client]   → [Merchant API] ├→ [Django REST Framework] → [PostgreSQL]
[운영자 Client] → [Admin API]   ┘
                           │
                      [Gunicorn + Nginx]
                           │
                       [Docker Compose]
</code></pre>

### 3.0 MVP 정의 및 핵심 기능
MVP는 "Minimum Viable Product"의 약자로, 제품이나 서비스를 시장에 출시하기 전에 가장 핵심적인 기능만을 추려서 제작한 최소한의 제품을 의미합니다. 본 프로젝트의 MVP는 다음 사용자별 핵심 기능을 포함합니다.  

* 일반 소비자용 API:

    * **회원가입/로그인**: 기본적인 사용자 인증 및 계정 관리 기능
    * **가게 목록 조회**: 사용자의 위치 기반 또는 카테고리별로 가게 목록 조회, 평점순 등 기본적인 정렬 및 필터링 기능 포함.
    * **메뉴 목록 및 상세 조회**: 특정 가게의 메뉴 목록과 각 메뉴의 상세 정보, 선택 가능한 옵션 정보 제공  
    * **장바구니 기능**: 선택한 메뉴를 장바구니에 담고, 수량을 변경하거나 삭제하는 기능 포함.
    * **주문 생성 및 조회**: 장바구니에 담긴 메뉴를 기반으로 주문 생성, 사용자의 주문 내역을 조회하는 기능 제공.  
    * **리뷰 작성 및 조회**: 주문한 메뉴에 대한 리뷰 작성, 가게 또는 메뉴별 리뷰 조회.
    * **찜 기능**: 관심 있는 가게를 찜 목록에 추가하고 조회하는 기능. 

* 점주 API (사장님):
    * **가게 정보 관리**: 가게명, 주소, 영업시간, 소개 등 기본적인 가게 정보를 등록하고 수정하는 기능 제공.
    * **메뉴 관리**: 가게의 메뉴를 등록, 수정, 삭제하고, 각 메뉴에 대한 옵션 관리.
    * **주문 접수 및 상태 변경**: 소비자로부터 들어온 주문 확인, 주문 상태를 '접수', '조리 중', '배달 준비 완료' 등으로 변경
    * **정산 내역 조회 (간단)**: 일별 주문 건수 등 간단한 정산 내역 조회.

* 배민 운영자 API:
    * **로그인**: 운영자 계정 인증 처리.
    * **사용자/가게 목록 조회**: 시스템에 등록된 모든 사용자 및 가게 정보 조회.
    * **주문 목록 조회**: 시스템 전체의 주문 내역 및 현재 상태 모니터링.
    * **사용자/가게 활성화/비활성화**: 사용자 및 가게 계정의 활성화/비활성화 상태 관리.
    * **카테고리/쿠폰 관리**: 가게 카테고리 및 쿠폰 정보를 등록, 관리.

### 3.1 대상 사용자 및 시스템 역할
* **일반 소비자**: 음식 주문, 장바구니 관리, 주문 내역 확인, 리뷰 작성.
* **점주 (사장님)**: 가게 정보 및 메뉴 관리, 소비자 주문 접수, 주문 상태 변경, 간단한 매출 확인.
* **배민 운영자**: 전체 시스템의 사용자 및 가게 관리, 전체 주문 현황 모니터링, 시스템 전반의 운영 지원.
* **개발자 (Django Admin)**: 시스템의 기술적 관리, 데이터베이스 접근 및 디버깅을 위한 내부 역할.

### 3.2 시스템 아키텍처 (System Architecture)

#### 전체 시스템 구성도 (Docker compose 기반)
```
[Clients]
  ├─ Consumer Web/App  → /api/v1/* (공용 조회 + 내 리소스)
  ├─ Owner Console     → /api/v1/owner/* (점주 전용)
  └─ Operator Console  → /api/v1/operator/* (운영자 전용)

[Django + DRF]
  ├─ apps/accounts, stores, menus, carts, orders, payments, reviews
  ├─ auth: JWT (bearer), permissions(Role 기반)
  └─ docs: drf-spectacular(OpenAPI3)

[Runtime]
  Nginx ↔ Gunicorn ↔ Django ↔ PostgreSQL (Docker Compose)
```

* 구성 요소
  * **클라이언트 (Client)**: 웹/모바일 애플리케이션으로, API를 호출하여 백엔드와 상호작용
  * **Nginx (Reverse Proxy)**: 클라이언트 요청을 Gunicorn으로 전달하고 정적 파일을 서빙
  * **Gunicorn (WSGI Server)**: Django 애플리케이션을 실행하는 WSGI 서버로, Nginx 요청을 Django에 전달
  * **Django Application (API Server)**: 핵심 비즈니스 로직과 RESTful API 엔드포인트 구현
  * **PostgreSQL (Database)**: 애플리케이션 데이터를 저장하는 관계형 데이터베이스

* 상호작용 흐름
  1. 클라이언트(프론트엔드)가 Nginx 컨테이너로 HTTP 요청 전송
  2. Nginx는 경로에 따라 정적 파일 요청(`static/`)은 직접 응답하고, API 요청(`api/`)은 Gunicorn으로 프록시
  3. Gunicorn은 Django 애플리케이션을 실행하며, 필요 시 PostgreSQL에 쿼리 요청
  4. Django는 비즈니스 로직을 처리하고 Gunicorn을 통해 결과를 반환
  5. Nginx가 최종 응답을 클라이언트에 전달

<hr>
<h2>4. 데이터베이스 설계 (Database Design) </h2>

### 4.1 ERD (Entity-Relationship Diagram)

<img width="1748" height="784" alt="image" src="https://github.com/user-attachments/assets/eb5ec59a-167a-4aed-bccf-2c87fd0932d7" />
https://dbdiagram.io/d

* **주요 엔티티**

  * **User**: 시스템 사용자 계정(소비자/점주/운영자)
  * **Address**: 사용자 배송/청구 주소
  * **Store**: 가게 기본 정보
  * **StoreHours**: 가게 영업시간
  * **StoreCategory**, **StoreCategoryMap**: 가게 카테고리 및 매핑
  * **Favorite (Bookmark)**: 사용자–가게 즐겨찾기(찜)
  * **Cart**, **CartItem**, **CartItemOption**: 장바구니 및 선택 옵션
  * **MenuGroup**, **MenuItem**: 메뉴 그룹/메뉴 아이템
  * **OptionGroup**, **Option**: 메뉴 옵션 그룹/옵션 (※ 기존 MenuOption/Value를 통일)
  * **Order**, **OrderItem**, **OrderItemOption**: 주문/주문항목/주문 시 선택 옵션
  * **Payment**: 결제 
  * **OperatorAction**: 운영자 활동(감사 로그)
  * *(운영자 계정은 별도 테이블이 아니라* **User.user_type=operator** *로 구분)*

* **관계 예시(대표)**

  * **User 1\:N Address** – 한 사용자는 여러 주소를 가짐
  * **User 1\:N Favorite**, **Favorite N:1 Store** – 사용자와 가게의 즐겨찾기
  * **User 1:1 Cart**, **Cart 1\:N CartItem**, **CartItem 1\:N CartItemOption**
  * **Store 1\:N MenuGroup**, **MenuGroup 1\:N MenuItem**
  * **MenuItem N\:M OptionGroup** (매핑 테이블로 연결), **OptionGroup 1\:N Option**
  * **User 1\:N Order**, **Store 1\:N Order**, **Order 1\:N OrderItem**, **OrderItem 1\:N OrderItemOption**
  * **Order 1\:N Payment**, **Payment 1\:N Refund** *(업무정책에 따라 1:1도 가능)*
  * **Coupon 1\:N UserCoupon**
  * **Store 1\:N Review**, **User 1\:N Review**, **Review 1\:N ReviewImage**
  * **User(OPERATOR) 1\:N OperatorAction**

---

#### 하이레벨 ERD (ASCII)

```
Users (role) ──< Addresses
   │
   ├─< Favorites >─────────────── Stores ──< StoreHours
   │                                │
   │                                └─< StoreCategoryMap >── StoreCategories
   │
   ├─< Cart ──< CartItems ──< CartItemOptions
   │             │
   │             └── (store_id)  ───────────────────────────────┐
   │                                                            │
   ├─< Orders >──< OrderItems >──< OrderItemOptions             │
   │     │  ▲                                                   │
   │     │  └─< Payments >──< Refunds                           │
   │     └────── (store_id)                                     │
   │                                                            │
   └─< Reviews >──< ReviewImages                                │
                (store_id, user_id)                             │

Stores ──< MenuGroups ──< MenuItems ──< (MenuItem–OptionGroup Map) >── OptionGroups ──< Options
                  ▲
                  └──────────────────────────────────────────────────────────────────────┘

Users (role=OPERATOR) ──< OperatorActions
```

### 4.2 테이블 상세 (초안)

#### 4.2.1 `User Model`
| 필드 명 (Field Name) | 데이터 타입 (Django Field Type) | 제약 조건 (Constraints)                     | 설명 (Description)      |
| ----------------- | -------------------------- | --------------------------------------- | --------------------- |
| id                | AutoField                  | PK                                      | 사용자 고유 ID (자동 증가)     |
| username          | CharField                  | Unique, Max Length: 150                 | 사용자 이름 (로그인 ID)       |
| email             | EmailField                 | Unique, Null Allowed: True              | 사용자 이메일               |
| password          | CharField                  | Max Length: 128                         | 해시된 비밀번호              |
| phone_number      | CharField                  | Unique, Max Length: 20                  | 전화번호                  |
| user_type         | CharField                  | Choices: ('consumer', 'owner', 'operator') | 사용자 유형 (소비자, 점주, 운영자) |
| is_active         | BooleanField               | Default: True                           | 계정 활성화 여부             |
| created_at        | DateTimeField              | auto_now_add=True                       | 계정 생성 일시              |
| updated_at        | DateTimeField              | auto_now=True                           | 계정 정보 마지막 수정 일시       |

* admin은 Django 슈퍼유저(superuser) 용도로만 사용
* 운영자는 user_type='operator'로만 구분
---
#### 4.2.2 `Store Model`

| 필드 명          | 데이터 타입           | 제약 조건                                                        | 설명       |
| ------------- | ---------------- | ------------------------------------------------------------ | -------- |
| id            | AutoField        | PK                                                           | 가게 고유 ID |
| owner         | ForeignKey(User) | on\_delete=CASCADE                                           | 점주 계정    |
| name          | CharField        | Max Length: 255                                              | 가게 이름    |
| description   | TextField        | Null Allowed: True                                           | 가게 설명    |
| phone\_number | CharField        | Max Length: 20                                               | 연락처      |
| address       | CharField        | Max Length: 255                                              | 가게 주소    |
|  status     | CharField        | Choices: (`DRAFT`,`PENDING_APPROVAL`,`APPROVED`,`SUSPENDED`,`CLOSED`) | 가게 운영 상태 |
| created\_at   | DateTimeField    | auto\_now\_add=True                                          | 생성 일시    |
| updated\_at   | DateTimeField    | auto\_now=True                                               | 수정 일시    |


#### 4.2.3 `MenuItem Model`
| 필드 명 (Field Name) | 데이터 타입 (Django Field Type) | 제약 조건 (Constraints)               | 설명 (Description) |
| -------------- | --------------------- | --------------------------------- | ------------ |
| id             | AutoField             | PK                                | 메뉴 아이템 고유 ID |
| store          | ForeignKey(Store)     | on\_delete=CASCADE                | 속한 가게        |
| menu\_group    | ForeignKey(MenuGroup) | on\_delete=CASCADE                | 소속 메뉴 그룹     |
| name           | CharField             | Max Length: 255                   | 메뉴 이름        |
| description    | TextField             | Null Allowed: True                | 메뉴 설명        |
| price          | DecimalField          | Max Digits: 10, Decimal Places: 0 | 메뉴 가격        |
| is\_available  | BooleanField          | Default: True                     | 판매 가능 여부     |
| created\_at    | DateTimeField         | auto\_now\_add=True               | 생성 일시        |
| updated\_at    | DateTimeField         | auto\_now=True                    | 수정 일시        |

#### 4.2.4 `Order Model`
| 필드 명 (Field Name) | 데이터 타입 (Django Field Type) | 제약 조건 (Constraints)                                                                  | 설명 (Description) |
| ----------------- | -------------------------- | ------------------------------------------------------------------------------------ | ---------------- |
| id                | AutoField                  | PK                                                                                   | 주문 고유 ID         |
| user              | ForeignKey                 | FK (User), on_delete=CASCADE                                                         | 주문을 한 사용자        |
| store             | ForeignKey                 | FK (Store), on_delete=CASCADE                                                        | 주문한 가게           |
| total_price       | DecimalField               | Max Digits: 10, Decimal Places: 0                                                    | 총 주문 금액          |
| delivery_address  | CharField                  | Max Length: 255                                                                      | 배달 주소 (주문 시점 주소) |
| order_status | CharField | Choices: ('PLACED','CONFIRMED','COOKING','READY','OUT_FOR_DELIVERY','DELIVERED','CANCELLED') | 주문 상태 |
| payment_method    | CharField                  | Max Length: 50                                                                       | 결제 방식            |
| requested_at      | DateTimeField              | auto_now_add=True                                                                    | 주문 요청 일시         |
| accepted_at       | DateTimeField              | Null Allowed: True                                                                   | 주문 접수 일시         |
| completed_at      | DateTimeField              | Null Allowed: True                                                                   | 주문 완료 일시         |

#### 4.2.5 `OrderItem Model`
| 필드 명 (Field Name) | 데이터 타입 (Django Field Type) | 제약 조건 (Constraints)                               | 설명 (Description)         |
| ----------------- | -------------------------- | ------------------------------------------------- | ------------------------ |
| id                | AutoField                  | PK                                                | 주문 항목 고유 ID              |
| order             | ForeignKey                 | FK (Order), on_delete=CASCADE                     | 속한 주문                    |
| menu              | ForeignKey                 | FK (Menu), on_delete=SET_NULL, Null Allowed: True | 주문한 메뉴 (메뉴 삭제 시 NULL)    |
| menu_name         | CharField                  | Max Length: 255                                   | 주문 시점 메뉴 이름 (데이터 일관성 유지) |
| quantity          | IntegerField               | Min Value: 1                                      | 메뉴 수량                    |
| price_at_order    | DecimalField               | Max Digits: 10, Decimal Places: 0                 | 주문 시점 메뉴 가격 (데이터 일관성 유지) |
| options_selected  | JSONField                  | Default: {}, Null Allowed: True                   | 선택된 옵션 정보 (JSON 형식)      |


#### 4.2.6 `Payment Model`

| 필드 명        | 타입                | 제약                                                                 | 설명                                           |
| ----------- | ----------------- | ------------------------------------------------------------------ | -------------------------------------------- |
| id          | AutoField         | PK                                                                 | 결제 고유 ID                                     |
|  order    | ForeignKey(Order) | on\_delete=CASCADE, indexed                                        | 대상 주문                                        |
| amount      | DecimalField      | Max Digits: 10, Decimal Places: 0                                  | 결제 금액                                        |
|  method   | CharField         | Max Length: 50                                                     | 결제 수단(예: `credit_card`, `virtual_account` 등) |
|  status   | CharField         | Choices: (`INITIATED`,`AUTHORIZED`,`CAPTURED`,`FAILED`,`REFUNDED`) | 결제 상태                                        |
| created\_at | DateTimeField     | auto\_now\_add=True                                                | 생성 일시                                        |


#### 4.2.7 `Refund Model`

| 필드 명        | 타입                  | 제약                                                       | 설명       |
| ----------- | ------------------- | -------------------------------------------------------- | -------- |
| id          | AutoField           | PK                                                       | 환불 고유 ID |
|  payment  | ForeignKey(Payment) | on\_delete=CASCADE, indexed                              | 대상 결제    |
| amount      | DecimalField        | Max Digits: 10, Decimal Places: 0                        | 환불 금액    |
|  reason   | CharField           | Max Length: 255, Null Allowed: True                      | 환불 사유    |
|  status   | CharField           | Choices: (`REQUESTED`,`APPROVED`,`REJECTED`,`COMPLETED`) | 환불 상태    |
| created\_at | DateTimeField       | auto\_now\_add=True                                      | 생성 일시    |

#### 4.2.8 `Review Model`

| 필드 명 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | AutoField | PK | 리뷰 ID |
|  user | ForeignKey(User) | on\_delete=CASCADE | 작성자 |
|  store | ForeignKey(Store) | on\_delete=CASCADE | 대상 가게 |
|  rating | IntegerField | Min:1, Max:5 | 평점 |
| comment | TextField | Null Allowed: True | 코멘트 |
| created\_at | DateTimeField | auto\_now\_add=True | 생성 일시 |

#### 4.2.9 `ReviewImage Model`
| 필드 명 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | AutoField | PK | 리뷰 이미지 ID |
|  review | ForeignKey(Review) | on\_delete=CASCADE | 대상 리뷰 |
|  image\_url | CharField | Max Length: 2048 | 이미지 URL |\| created\_at | DateTimeField | auto\_now\_add=True | 생성 일시 |

<hr>
<h2>5. API 명세 (API Specification)</h2>

### 5.1 회원가입/로그인 (JWT 인증)

* **회원가입 (Sign Up)**

  * URL: `/api/v1/auth/signup`
  * Method: `POST`
  * 설명: 신규 사용자 계정 생성
  * 요청 Body (JSON 예시):

    ```json
    {
      "username": "honggildong",
      "email": "hong@test.com",
      "password": "pass1234"
    }
    ```
  * 응답 (201 Created):

    ```json
    {
      "id": 1,
      "username": "honggildong",
      "email": "hong@test.com"
    }
    ```
  * 상태 코드: 201 (생성 성공), 400 (잘못된 입력)
* **로그인 (Login)**

  * URL: `/api/v1/auth/login`
  * Method: `POST`
  * 설명: JWT 토큰 발급 (인증)
  * 요청 Body (JSON 예시):

    ```json
    {
      "username": "honggildong",
      "password": "pass1234"
    }
    ```
  * 응답 (200 OK):

    ```json
    {
      "access": "jwt_access_token",
      "refresh": "jwt_refresh_token"
    }
    ```
  * 상태 코드: 200 (인증 성공), 401 (인증 실패)

모든 보호된 API 요청에는 응답받은 JWT 토큰을 `Authorization: Bearer {token}` 헤더에 포함해야 합니다. 요청/응답 예시를 명확히 제공하면 API 이해도를 높일 수 있습니다.

### 5.2 가게 목록 및 메뉴 조회

* **가게 목록 조회**

  * URL: `/api/v1/stores`
  * Method: `GET`
  * 설명: 승인된 모든 가게 목록을 조회
  * 요청: 없음 (JWT 인증 불필요)
  * 응답 예시 (200 OK):

    ```json
    {
      "stores": [
        {"id": 1, "name": "김철수김밥", "category": "한식"},
        {"id": 2, "name": "이영희중식당", "category": "중식"}
      ]
    }
    ```
  * 상태 코드: 200
* **메뉴 조회**

  * URL: `/api/v1/stores/{store_id}/menus`
  * Method: `GET`
  * 설명: 특정 가게의 메뉴 목록 조회
  * 요청: 없음 (JWT 인증 불필요)
  * 응답 예시 (200 OK):

    ```json
    {
      "menus": [
        {"id": 101, "name": "참치김밥", "price": 3500},
        {"id": 102, "name": "계란말이", "price": 3000}
      ]
    }
    ```
  * 상태 코드: 200

### 5.3 장바구니 (Shopping Cart)

* **장바구니 조회**

  * URL: `/api/v1/cart`
  * Method: `GET`
  * 설명: 현재 사용자의 장바구니 항목 조회
  * 요청: 없음 (JWT 인증 필요)
  * 응답 예시 (200 OK):

    ```json
    {
      "items": [
        {"cart_item_id": 1, "item_id": 101, "name": "참치김밥", "quantity": 2, "price": 3500},
        {"cart_item_id": 2, "item_id": 202, "name": "짜장면", "quantity": 1, "price": 6000}
      ]
    }
    ```
  * 상태 코드: 200
* **장바구니에 아이템 추가**

  * URL: `/api/v1/cart/items`
  * Method: `POST`
  * 설명: 상품을 지정된 수량만큼 장바구니에 추가
  * 요청 Body (JSON 예시):

    ```json
    {
      "item_id": 101,
      "quantity": 2
    }
    ```
  * 응답 (201 Created):

    ```json
    {
      "cart_item_id": 3,
      "item_id": 101,
      "quantity": 2
    }
    ```
  * 상태 코드: 201, 400, 404 (상품 없음 등)
* **장바구니 아이템 수량 수정**

  * URL: `/api/v1/cart/items/{cart_item_id}`
  * Method: `PUT`
  * 설명: 장바구니 항목의 수량 수정
  * 요청 Body (JSON 예시):

    ```json
    {
      "quantity": 3
    }
    ```
  * 응답 (200 OK):

    ```json
    {
      "cart_item_id": 3,
      "item_id": 101,
      "quantity": 3
    }
    ```
  * 상태 코드: 200, 400, 404
* **장바구니 아이템 삭제**

  * URL: `/api/v1/cart/items/{cart_item_id}`
  * Method: `DELETE`
  * 설명: 장바구니 항목 제거
  * 응답: 없음 (204 No Content)
  * 상태 코드: 204, 404

장바구니는 REST에서 `/shopping-cart`와 같은 URL로 자원화할 수 있으며, GET/POST/DELETE 등의 HTTP 메서드로 조작할 수 있습니다. 예를 들어 GET `/shopping-cart`, POST `/shopping-cart`(아이템 추가), DELETE `/shopping-cart/{id}`(아이템 제거) 등이 가능합니다.

### 5.4 주문 생성 및 조회

* **주문 생성**

  * URL: `/api/v1/orders`
  * Method: `POST`
  * 설명: 현재 사용자의 장바구니를 기반으로 주문 생성
  * 요청 Body (JSON 예시):

    ```json
    {
      "store_id": 1,
      "delivery_address": "서울특별시 강남구 테헤란로 123",
      "payment_method": "credit_card",
      "order_items": [
        {
          "menu_id": 101,
          "quantity": 1,
          "options": {
            "spicy_level": "1단계",
            "add_cheese": true
          }
        },
        {
          "menu_id": 102,
          "quantity": 2,
          "options": {}
        }
      ]
    }
    ```
  * 응답 (201 Created):

    ```json
    {
      "id": 12345,
      "user_id": 1,
      "store_id": 1,
      "total_price": 25000,
      "delivery_address": "서울특별시 강남구 테헤란로 123",
      "order_status": "PLACED",
      "payment_method": "credit_card",
      "requested_at": "2024-07-22T10:00:00Z",
      "order_items": [
        {
          "id": 1,
          "menu_id": 101,
          "menu_name": "엽기떡볶이",
          "quantity": 1,
          "price_at_order": 15000,
          "options_selected": {
            "spicy_level": "1단계",
            "add_cheese": true
          }
        },
        {
          "id": 2,
          "menu_id": 102,
          "menu_name": "주먹김밥",
          "quantity": 2,
          "price_at_order": 5000,
          "options_selected": {}
        }
      ]
    }
    ```
    * 에러 응답 (Error Response - 400 Bad Request):

    ```json
    {
      "code": "INVALID_ORDER_DATA",
      "message": "주문 데이터가 유효하지 않습니다.",
      "details": {
        "store_id": "해당 가게를 찾을 수 없습니다.",
        "order_items": "주문 항목이 비어 있습니다."
      }
    }
    ```
  * 상태 코드: 201, 400 (장바구니 비었거나 주소 누락)
* **주문 상세 조회**

  * URL: `/api/v1/orders/{order_id}`
  * Method: `GET`
  * 설명: 특정 주문의 상세 정보 조회
  * 응답 예시 (200 OK):

    ```json
    {
      "order_id": 123,
      "status": "COOKING",
      "items": [
        {"item": "참치김밥", "quantity": 2, "price": 3500},
        {"item": "짜장면", "quantity": 1, "price": 6000}
      ],
      "total_price": 13000
    }
    ```
  * 상태 코드: 200, 404 (주문 없음)
* **주문 목록 조회**

  * URL: `/api/v1/orders`
  * Method: `GET`
  * 설명: 현재 사용자의 모든 주문 목록 조회
  * 응답 예시 (200 OK):

    ```json
    {
      "orders": [
        {"order_id": 123, "status": "DELIVERED", "total_price": 13000},
        {"order_id": 124, "status": "OUT_FOR_DELIVERY", "total_price": 8000}
      ]
    }
    ```
  * 상태 코드: 200
* **주문 취소**

  * URL: `/api/v1/orders/{order_id}/cancel`
  * Method: `POST`
  * 설명: 주문을 취소 상태로 변경 (가능 기간 내)
  * 응답 (200 OK):

    ```json
    {
      "order_id": 123,
      "status": "CANCELLED"
    }
    ```
  * 상태 코드: 200, 400 (취소 불가 상태), 404

주문 생성 시 초기 상태는 `PLACED`이며, 이후 승인(`CONFIRMED`), 조리(`COOKING`), 준비완료(`READY`), 배달중(`OUT_FOR_DELIVERY`), 배달완료(`DELIVERED`) 또는 취소(`CANCELLED`)로 전이됩니다.


### 5.5 결제 처리

* **결제 요청 생성**

  * URL: `/api/v1/payments`
  * Method: `POST`
  * 설명: 주문에 대한 결제 처리(모의)
  * 요청 Body (JSON 예시):

    ```json
    {
      "order_id": 123,
      "payment_method": "credit_card",
      "amount": 10500
    }
    ```
  * 응답 (201 Created):

    ```json
    {
      "payment_id": 1,
      "order_id": 123,
      "status": "AUTHORIZED"
    }
    ```
  * 상태 코드: 201, 400 (금액/주문 오류)
* **결제 상태 조회**

  * URL: `/api/v1/payments/{payment_id}`
  * Method: `GET`
  * 설명: 특정 결제 건의 상태 조회
  * 응답 예시 (200 OK):

    ```json
    {
      "payment_id": 1,
      "order_id": 123,
      "status": "CAPTURED",
      "amount": 10500
    }
    ```
  * 상태 코드: 200, 404

모의 결제 과정에서는 `INITIATED` → `AUTHORIZED` → `CAPTURED`로 진행되며, 필요 시 `REFUNDED` 또는 `FAILED` 상태로 전이될 수 있습니다.

### 5.6 리뷰 작성/조회

* **리뷰 작성**

  * URL: `/api/v1/reviews`
  * Method: `POST`
  * 설명: 특정 가게(또는 주문)에 대한 리뷰 작성
  * 요청 Body (JSON 예시):

    ```json
    {
      "store_id": 1,
      "rating": 5,
      "comment": "정말 맛있었어요!"
    }
    ```
  * 응답 (201 Created):

    ```json
    {
      "review_id": 10,
      "store_id": 1,
      "rating": 5,
      "comment": "정말 맛있었어요!"
    }
    ```
  * 상태 코드: 201, 400 (잘못된 입력)
* **리뷰 조회**

  * URL: `/api/v1/stores/{store_id}/reviews`
  * Method: `GET`
  * 설명: 특정 가게의 모든 리뷰 목록 조회
  * 응답 예시 (200 OK):

    ```json
    {
      "reviews": [
        {"review_id": 10, "rating": 5, "comment": "맛있어요!"},
        {"review_id": 11, "rating": 4, "comment": "양이 아쉬워요."}
      ]
    }
    ```
  * 상태 코드: 200

### 5.7 공통 응답 및 에러 처리

API 요청 형식은 `application/json`으로 제한하며, 성공/실패 여부는 **HTTP 상태 코드**로 제공합니다.

#### 요청 포맷

  * `Content-Type: application/json`
  * 모든 요청은 JSON 형식을 따릅니다.
  * FormData, XML 등 다른 포맷은 허용하지 않습니다.

#### 성공 응답

  * 성공 여부는 상태 코드로 전달합니다.
  * 응답 본문은 JSON 객체를 포함합니다.

**예시**

```json
{
  "id": 101,
  "name": "마라탕 전문점",
  "menus": [
    {"id": 1, "name": "마라탕", "price": 12000},
    {"id": 2, "name": "꿔바로우", "price": 15000}
  ]
}
```

* **상태 코드 규칙**

  * GET 성공: `200 OK`
  * POST 성공(자원 생성): `201 Created`
  * PUT/PATCH 성공: `200 OK`
  * DELETE 성공: `204 No Content`

---

#### 에러 응답

모든 에러 응답은 **공통 JSON 형식**을 사용합니다.

* **필드 구조**

  * `code`: 내부 정의 에러 코드
  * `message`: 사용자 표시용 메시지
  * `details`: 추가 정보(선택)

**예시 1 — 인증 실패**

```json
{
  "code": "AUTH_FAILED",
  "message": "인증 정보가 유효하지 않습니다.",
  "details": null
}
```

**예시 2 — 유효성 검증 실패**

```json
{
  "code": "VALIDATION_ERROR",
  "message": "입력 데이터에 오류가 있습니다.",
  "details": {
    "email": "유효한 이메일 형식이 아닙니다.",
    "password": "비밀번호는 최소 8자 이상이어야 합니다."
  }
}
```

## **6. 상태 다이어그램**

### **6.1 주문(Order) 상태**

```
[*] → PLACED → CONFIRMED → COOKING → READY → OUT_FOR_DELIVERY → DELIVERED → [*]
                ↘ CANCELLED
```

**전이 규칙 (Transition Rules):**

* `PLACED → CONFIRMED`: 점주가 주문을 접수
* `CONFIRMED → COOKING → READY`: 조리 진행
* `READY → OUT_FOR_DELIVERY → DELIVERED`: 라이더 배정 및 배달 완료
* `CANCELLED`:

  * `PLACED`, `CONFIRMED`, `COOKING`, `READY`, `OUT_FOR_DELIVERY` 상태에서 취소 가능
  * 단, `DELIVERED` 이후에는 취소 불가

---

### **6.2 결제(Payment) 상태**

```
[*] → INITIATED → AUTHORIZED → CAPTURED → [*]
                ↘ FAILED
                ↘ REFUNDED
```

**전이 규칙:**

* `INITIATED`: 사용자가 결제 요청을 보낸 상태
* `AUTHORIZED`: 결제 수단 인증 성공 (카드 승인, 계좌 확인 등)
* `CAPTURED`: 결제 금액이 실제로 청구 완료된 상태
* `FAILED`: 결제 인증 실패 (잔액 부족, 한도 초과 등)
* `REFUNDED`: 결제 완료 이후 환불 처리된 상태

---

### **6.3 가게(Store) 승인**

```
[*] → DRAFT → PENDING_APPROVAL → APPROVED → [*]
                             ↘ SUSPENDED
                             ↘ CLOSED
```

**전이 규칙:**

* `DRAFT`: 점주가 가게 정보를 작성했으나 미제출 상태
* `PENDING_APPROVAL`: 운영자 검토 대기 상태
* `APPROVED`: 운영자 승인 완료, 정상 운영 가능
* `SUSPENDED`: 운영자가 일시적으로 영업 중단 (위반 사항 등)
* `CLOSED`: 점주가 영구적으로 폐점 신청

<h2>7. 개발/운영 툴</h2>
<ul>
<li>
<p><strong>API 문서화</strong>: drf-spectacular (OpenAPI 3.0 자동 생성)</p>
</li>
<li>
<p><strong>테스트</strong>: pytest + Django test client</p>
</li>
<li>
<p><strong>로깅</strong>: Django logging + Sentry(Optional)</p>
</li>
<li>
<p><strong>버전관리</strong>: GitHub, 이슈 관리 (GitHub Issues / Wiki)</p>
</li>
</ul>
<hr>

## 8. OpenAPI 3.0 명세서
* 주요 엔드포인트 그룹:

  * `/auth/*` (회원가입/로그인/리프레시)
  * `/stores`, `/stores/{id}`, `/stores/{id}/menus` (공용 조회)
  * `/cart`, `/cart/items*` (장바구니 CRUD)
  * `/orders`, `/orders/{id}`, `/orders/{id}/cancel` (주문)
  * `/payments*` (결제 모의)
  * `/reviews`, `/stores/{id}/reviews` (리뷰)
  * `/owner/stores` (점주 등록 요청), `/operator/stores/{id}/approve|suspend` (운영자 승인/중지)

