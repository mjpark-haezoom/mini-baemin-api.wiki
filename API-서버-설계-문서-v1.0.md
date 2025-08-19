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

[*WBS*](https://docs.google.com/spreadsheets/d/1NQDqVVMFwRQRnnZnMqbSx3VYkABrH0dIUL92jvxTT04/edit?usp=sharing)

주차 | 목표 | 세부 작업
-- | -- | --
1주차 | 프로젝트 환경 세팅 | Django, Docker, PostgreSQL 세팅, GitHub Repo 생성, 기본 User 모델 구현
2주차 | 회원/인증 & 기본 API | 회원가입/로그인(JWT), 점주/운영자 권한 구분, ERD 설계 완료
3주차 | 가게/메뉴/장바구니 | 가게 CRUD (운영자 승인), 메뉴 조회/관리, 장바구니 API 구현
4주차 | 주문/결제 | 주문 생성 → 상태 변경 API, 결제 Mock API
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

### 3.1 대상 사용자 및 시스템 역할
* **일반 소비자**: 음식 주문, 장바구니 관리, 주문 내역 확인.
* **점주 (사장님)**: 가게 정보 및 메뉴 관리, 소비자 주문 접수, 주문 상태 변경, 간단한 매출 확인.
* **배민 운영자**: 전체 시스템의 사용자 및 가게 관리, 전체 주문 현황 모니터링, 시스템 전반의 운영 지원.
* **개발자 (Django Admin)**: 시스템의 기술적 관리, 데이터베이스 접근 및 디버깅을 위한 내부 역할.

### 3.2 시스템 아키텍처 (System Architecture)

* 라우팅은 drf-nested-routers를 사용하여 /stores/{store_id}/menus, /orders/{order_id}/items 같은 중첩 경로를 제공합니다.
* 부모 lookup 키는 {store_pk}, {order_pk} 규칙을 따릅니다.
[*drf-nested-router*](https://github.com/alanjds/drf-nested-routers)

### 3.3 아키텍처 다이어그램 (Mermaid)

아래 다이어그램은 **클라이언트 → Nginx → Gunicorn → Django/DRF → PostgreSQL** 흐름과 API 도메인(consumer/owner/operator) 라우팅을 한 장에 보여줍니다.

```mermaid
flowchart LR
    subgraph Clients
      C1[Consumer Web/App]
      C2[Owner Console]
      C3[Operator Console]
    end

    C1 --> N[Nginx (Reverse Proxy)]
    C2 --> N
    C3 --> N

    N --> G[Gunicorn (WSGI)]
    G --> D[Django + DRF\napps: accounts, stores, menus, carts, orders, payments]
    D <---> P[(PostgreSQL)]

    subgraph Runtime (Docker Compose)
      N
      G
      D
      P
    end

    %% Route hints (logical paths)
    C1 -.->|/api/v1/*| D
    C2 -.->|/api/v1/owner/*| D
    C3 -.->|/api/v1/operator/*| D
```

**비고**

* 운영 범위: 라이더/배차 모델은 MVP 범위 밖(상태 전이는 점주/운영자 액션으로 처리).
* 정적/미디어 파일 서빙은 Nginx에서 `/static/`, `/media/` 로 분리 구성(로컬).

[*Mermain State Diagram*] (https://mermaid.js.org/syntax/stateDiagram.html)

#### 전체 시스템 구성도 (Docker compose 기반)
```
[Clients]
  ├─ Consumer Web/App  → /api/v1/* (공용 조회 + 내 리소스)
  ├─ Owner Console     → /api/v1/owner/* (점주 전용)
  └─ Operator Console  → /api/v1/operator/* (운영자 전용)

[Django + DRF]
  ├─ apps/accounts, stores, menus, carts, orders, payments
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

////////////////////////////////////////////////////////////
// Enums
////////////////////////////////////////////////////////////
enum user_type {
  consumer
  owner
  operator
}

enum store_status {
  DRAFT
  PENDING_APPROVAL
  APPROVED
  SUSPENDED
  CLOSED
}

enum order_status {
  PLACED
  CONFIRMED
  COOKING
  READY
  OUT_FOR_DELIVERY
  DELIVERED
  CANCELLED
}

enum payment_status {
  INITIATED
  AUTHORIZED
  CAPTURED
  FAILED
}

enum payment_method {
  credit_card
  virtual_account
  cash
}

////////////////////////////////////////////////////////////
// Core: Users & Addresses
////////////////////////////////////////////////////////////
Table users {
  id             serial        [pk]
  email          varchar(255)  [unique, not null]
  password_hash  varchar(255)  [not null]
  phone_number   varchar(20)   [unique]
  username       varchar(150)
  user_type      user_type     [not null, default: 'consumer']
  is_active      boolean       [not null, default: true]
  created_at     timestamp     [not null, default: `now()`]
  updated_at     timestamp     [not null, default: `now()`]

  Note: '운영자는 별도 테이블 없이 user_type=operator 로 구분'
}

Table addresses {
  id          serial        [pk]
  user_id     int           [not null, ref: > users.id]
  name        varchar(100)  // 예: 집, 회사
  line1       varchar(255)  [not null]
  line2       varchar(255)
  city        varchar(100)
  state       varchar(100)
  postal_code varchar(20)
  country     varchar(2)    // ISO-3166-1 alpha-2
  lat         decimal(10,6) // 선택: 위도 스냅샷
  lng         decimal(10,6) // 선택: 경도 스냅샷
  created_at  timestamp     [not null, default: `now()`]
}

////////////////////////////////////////////////////////////
// Stores & Categories & Favorites
////////////////////////////////////////////////////////////
Table stores {
  id            serial        [pk]
  owner_id      int           [not null, ref: > users.id]
  name          varchar(255)  [not null]
  description   text
  phone_number  varchar(20)
  address       varchar(255)
  status        store_status  [not null, default: 'DRAFT']
  created_at    timestamp     [not null, default: `now()`]
  updated_at    timestamp     [not null, default: `now()`]
}

Table store_hours {
  id         serial       [pk]
  store_id   int          [not null, ref: > stores.id]
  weekday    int          [not null] // 0=Mon .. 6=Sun
  open_time  time
  close_time time
  is_closed  boolean      [not null, default: false]

  Indexes {
    (store_id, weekday) [unique]
  }
}

Table store_categories {
  id    serial        [pk]
  name  varchar(100)  [not null, unique]
}

Table store_category_map {
  id          serial  [pk]
  store_id    int     [not null, ref: > stores.id]
  category_id int     [not null, ref: > store_categories.id]

  Indexes {
    (store_id, category_id) [unique]
  }
}

Table favorites {
  id        serial   [pk]
  user_id   int      [not null, ref: > users.id]
  store_id  int      [not null, ref: > stores.id]
  created_at timestamp [not null, default: `now()`]

  Indexes {
    (user_id, store_id) [unique]
  }
}

////////////////////////////////////////////////////////////
// Menus & Options
////////////////////////////////////////////////////////////
Table menu_groups {
  id        serial        [pk]
  store_id  int           [not null, ref: > stores.id]
  name      varchar(100)  [not null]
  seq       int           [not null, default: 0] // 노출 순서
}

Table menu_items {
  id          serial         [pk]
  store_id    int            [not null, ref: > stores.id]
  menu_group_id int          [not null, ref: > menu_groups.id]
  name        varchar(255)   [not null]
  description text
  price       decimal(12,2)  [not null]
  is_available boolean       [not null, default: true]
  created_at  timestamp      [not null, default: `now()`]
  updated_at  timestamp      [not null, default: `now()`]

  Indexes {
    (store_id, name) // 선택: 유니크 고려 시 [unique]
  }
}

Table option_groups {
  id        serial        [pk]
  name      varchar(255)  [not null]
  min_select int          [not null, default: 0]
  max_select int          [not null, default: 1]
  is_required boolean     [not null, default: false]
}

Table options {
  id               serial         [pk]
  option_group_id  int            [not null, ref: > option_groups.id]
  name             varchar(255)   [not null]
  price_delta      decimal(12,2)  [not null, default: 0.00]
  is_available     boolean        [not null, default: true]
}

Table menu_item_option_group_map {
  id              serial [pk]
  menu_item_id    int    [not null, ref: > menu_items.id]
  option_group_id int    [not null, ref: > option_groups.id]

  Indexes {
    (menu_item_id, option_group_id) [unique]
  }
}

////////////////////////////////////////////////////////////
// Cart (1 user : 1 cart)
////////////////////////////////////////////////////////////
Table carts {
  id         serial   [pk]
  user_id    int      [not null, ref: > users.id]
  store_id   int      [not null, ref: > stores.id] // 한 주문은 한 가게 기준
  created_at timestamp [not null, default: `now()`]
  updated_at timestamp [not null, default: `now()`]

  Indexes {
    (user_id) [unique]
  }
}

Table cart_items {
  id          serial         [pk]
  cart_id     int            [not null, ref: > carts.id]
  menu_item_id int           [not null, ref: > menu_items.id]
  menu_name   varchar(255)   [not null]         // 스냅샷
  quantity    int            [not null, default: 1]
  price_at_add decimal(12,2) [not null]         // 스냅샷
}

Table cart_item_options {
  id                 serial         [pk]
  cart_item_id       int            [not null, ref: > cart_items.id]
  option_id          int            [not null, ref: > options.id]
  option_name        varchar(255)   [not null]        // 스냅샷
  option_price_delta decimal(12,2)  [not null, default: 0.00] // 스냅샷
}

////////////////////////////////////////////////////////////
/* Orders & Payments
   - 주문 생성은 장바구니 복제 기반(POST /orders 본문에 order_items 미포함)
   - 전이 불가 시 409, 결제 CAPTURE는 CONFIRMED 전이 시 자동(모의)
*/
////////////////////////////////////////////////////////////
Table orders {
  id               serial        [pk]
  user_id          int           [not null, ref: > users.id]
  store_id         int           [not null, ref: > stores.id]
  total_price      decimal(12,2) [not null, default: 0.00]
  delivery_address varchar(255)  [not null] // 스냅샷 텍스트
  order_status     order_status  [not null, default: 'PLACED']
  payment_method   payment_method
  requested_at     timestamp     [not null, default: `now()`]
  accepted_at      timestamp
  completed_at     timestamp

  Indexes {
    (user_id)
    (store_id)
    (order_status, requested_at)
  }
}

Table order_items {
  id             serial         [pk]
  order_id       int            [not null, ref: > orders.id]
  menu_item_id   int            [ref: > menu_items.id] // 메뉴 삭제 시 NULL 가능
  menu_name      varchar(255)   [not null]             // 스냅샷
  quantity       int            [not null, default: 1]
  price_at_order decimal(12,2)  [not null]             // 스냅샷
}

Table order_item_options {
  id                 serial         [pk]
  order_item_id      int            [not null, ref: > order_items.id]
  option_id          int            [ref: > options.id]
  option_name        varchar(255)   [not null]        // 스냅샷
  option_price_delta decimal(12,2)  [not null, default: 0.00] // 스냅샷
}

Table payments {
  id         serial         [pk]
  order_id   int            [not null, ref: > orders.id]
  amount     decimal(12,2)  [not null]
  method     payment_method [not null]
  status     payment_status [not null, default: 'INITIATED']
  created_at timestamp      [not null, default: `now()`]
  captured_at timestamp
  failed_reason varchar(255)

  Indexes {
    (order_id)
  }
}

////////////////////////////////////////////////////////////
// Operator Audit
////////////////////////////////////////////////////////////
Table operator_actions {
  id          serial       [pk]
  operator_id int          [not null, ref: > users.id]
  action      varchar(100) [not null]
  target_type varchar(50)  // 'store' | 'user' | 'order' ...
  target_id   int
  metadata    json
  created_at  timestamp    [not null, default: `now()`]
}

////////////////////////////////////////////////////////////
// Cross-table Business Rules (문서용 주석)
////////////////////////////////////////////////////////////
/*
- favorites (user_id, store_id) UNIQUE
- carts: 1 user 1 cart (user_id UNIQUE), cart.store_id 기준으로 단일 가게만 주문 가능
- menu_item_option_group_map: (menu_item_id, option_group_id) UNIQUE
- order_items / cart_items의 이름·가격·옵션은 "주문 시점 스냅샷" 보존
- 주문 상태 전이 불가 시 409 Conflict
- 주문 CONFIRMED 전이 시 결제는 CAPTURED(모의) 처리
- 취소 시: AUTHORIZED→void, CAPTURED→refund (모의 처리 기록)
*/


<img width="1264" height="564" alt="image" src="https://github.com/user-attachments/assets/c3eccecb-6bd6-4eb4-a2bc-f81e2bd9eba7" />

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
  * **Order 1\:N Payment**
  * **User(OPERATOR) 1\:N OperatorAction**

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
   └─< Orders >──< OrderItems >──< OrderItemOptions             │
         │  ▲                                                   │
         │  └─< Payments                                        │
         └────── (store_id)                                     │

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
| email             | EmailField                 | Unique, Null Allowed: False              | 로그인 ID (고유)              |
| password          | CharField                  | Max Length: 128                         | 해시된 비밀번호              |
| phone_number      | CharField                  | Unique, Max Length: 20                  | 전화번호                  |
| username          | CharField                  | Max Length: 150, Null Allowed: True      | 사용자 표시 이름 (닉네임, 선택) |
| user_type         | CharField                  | Choices: ('consumer', 'owner', 'operator') | 사용자 유형 (소비자, 점주, 운영자) |
| is_active         | BooleanField               | Default: True                           | 계정 활성화 여부             |
| created_at        | DateTimeField              | auto_now_add=True                       | 계정 생성 일시              |
| updated_at        | DateTimeField              | auto_now=True                           | 계정 정보 마지막 수정 일시       |


* email을 로그인 식별자로 사용.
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
| menu              | ForeignKey                 | FK (MenuItem), on_delete=SET_NULL, Null Allowed: True | 주문한 메뉴 (메뉴 삭제 시 NULL)    |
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
|  status   | CharField         | Choices: (`INITIATED`,`AUTHORIZED`,`CAPTURED`,`FAILED`) | 결제 상태                                        |
| created\_at | DateTimeField     | auto\_now\_add=True                                                | 생성 일시                                        |

<hr>
<h2>5. API 명세 (API Specification)</h2>


### 5.1 회원가입/로그인 (JWT 인증)

* **회원가입 (Sign Up)**

  * URL: `/api/v1/auth/signup`

  * Method: `POST`

  * 설명: 신규 사용자 계정 생성 (`username`은 선택 입력, 로그인에는 사용되지 않음)

  * 요청 Body (JSON 예시):

    ```json
    {
      "email": "hong@test.com",
      "password": "pass1234",
      "username": "홍길동"   // 선택 필드 (생략 가능)
    }
    ```

  * 응답 (201 Created):

    ```json
    {
      "id": 1,
      "email": "hong@test.com",
      "username": "홍길동"    // 미입력 시 null 또는 빈 문자열 정책에 따라 반환
    }
    ```

  * 검증/규칙

    * `email`: 필수, 고유(Unique)
    * `password`: 필수
    * `username`: **선택**, 표시용 닉네임(고유 아님), 로그인에 사용되지 않음
    * 서버는 `username` 미전달 시 `null` 저장(문서에 이 동작 명시)

  * 상태 코드: 201 (생성 성공), 400 (잘못된 입력)

* **로그인 (Login)**

  * URL: `/api/v1/auth/login`

  * Method: `POST`

  * 설명: JWT 토큰 발급 (로그인은 `email` + `password`만 사용)

  * 요청 Body (JSON 예시):

    ```json
    {
      "email": "hong@test.com",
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

* **토큰 리프레시 (Refresh)**

  * URL: `/api/v1/auth/refresh`
  * Method: `POST`
  * 설명: 만료 임박/만료된 Access 토큰을 Refresh 토큰으로 재발급
  * 요청 Body (JSON 예시):

    ```json
    { "refresh": "jwt_refresh_token" }
    ```
  * 응답 (200 OK):

    ```json
    { "access": "new_access_token" }
    ```
  * 상태 코드: 200 (성공), 401 (Refresh 토큰 만료/무효), 400 (잘못된 형식)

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
        {"cart_item_id": 1, "menu_id": 101, "name": "참치김밥", "quantity": 2, "price": 3500},
        {"cart_item_id": 2, "menu_id": 202, "name": "짜장면", "quantity": 1, "price": 6000}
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
      "menu_id": 101,
      "quantity": 2
    }
    ```
  * 응답 (201 Created):

    ```json
    {
      "cart_item_id": 3,
      "menu_id": 101,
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
      "menu_id": 101,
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

amount는 서버 계산값과 일치해야 함. 불일치 시 400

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


### 5.6 주문 항목 (Order Items)

> 경로는 **drf-nested-routers**로 제공합니다.
> 부모 파라미터: `order_id` (뷰셋에서는 `order_pk`)

#### 권한 & 전이 규칙(요약)

* **소비자(Consumer)**: 자신의 주문에 한해 접근 가능.

  * **수정/삭제 가능 상태**: `PLACED` (가게 접수 전)
  * **읽기만 가능**: `CONFIRMED` 이상
* **점주(Owner)**: 본인 가게의 주문에 대해 **읽기 가능**, 항목 수정은 원칙적으로 불가(업무정책에 따라 허용 시 `CONFIRMED` 전까지).
* **운영자(Operator)**: 조회 가능(필요 시 정책에 따라 제한).

> 정책을 문서에 명시: “OrderItem 생성/수정/삭제는 **기본적으로 PLACED 상태에서만 허용**. 그 외에는 400/409로 거부.”

---

#### 엔드포인트

#### 5.6.1 주문 항목 목록 조회

* **GET** `/api/v1/orders/{order_id}/items`
* 설명: 지정 주문의 항목 리스트 반환
* 인증: 필요(JWT)
* 응답 (200 OK)

```json
{
  "items": [
    {
      "id": 1,
      "menu_id": 101,
      "menu_name": "엽기떡볶이",
      "quantity": 1,
      "price_at_order": 15000,
      "options_selected": { "spicy_level": "1단계", "add_cheese": true }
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

---

### 5.6.2 주문 항목 생성

* **POST** `/api/v1/orders/{order_id}/items`
* 설명: 주문에 항목을 추가(※ 기본 정책상 `PLACED`에서만 허용)
* 요청 본문

```json
{
  "menu_id": 101,
  "quantity": 1,
  "options_selected": { "spicy_level": "1단계", "add_cheese": true }
}
```

* 응답 (201 Created)

```json
{
  "id": 3,
  "menu_id": 101,
  "menu_name": "엽기떡볶이",
  "quantity": 1,
  "price_at_order": 15000,
  "options_selected": { "spicy_level": "1단계", "add_cheese": true }
}
```

* 에러

  * 400: 유효성 오류(수량<1, 메뉴 미존재/품절, 옵션 스키마 불일치 등)
  * 409: 상태 충돌(주문 상태가 `PLACED`가 아님)

> 생성 시 서버는 `menu_name`, `price_at_order`를 **현재 메뉴 스냅샷으로 자동 채움**.
> 이 값은 이후 변경 불가(이력 보존).

---

#### 5.6.3 주문 항목 상세 조회

* **GET** `/api/v1/orders/{order_id}/items/{item_id}`
* 설명: 특정 주문 항목 상세
* 응답 (200 OK)

```json
{
  "id": 3,
  "menu_id": 101,
  "menu_name": "엽기떡볶이",
  "quantity": 1,
  "price_at_order": 15000,
  "options_selected": { "spicy_level": "1단계", "add_cheese": true }
}
```

* 404: 항목 없음 또는 권한 없음

---

#### 5.6.4 주문 항목 수정

* **PUT/PATCH** `/api/v1/orders/{order_id}/items/{item_id}`
* 설명: 수량/옵션 수정(기본 정책상 `PLACED`에서만 허용)
* 요청 본문(예: PATCH)

```json
{ "quantity": 2 }
```

* 응답 (200 OK)

```json
{
  "id": 3,
  "menu_id": 101,
  "menu_name": "엽기떡볶이",
  "quantity": 2,
  "price_at_order": 15000,
  "options_selected": { "spicy_level": "1단계", "add_cheese": true }
}
```

* 에러

  * 400: 유효성 오류
  * 409: 상태 충돌(주문 상태가 `PLACED`가 아님)

> `menu_name`, `price_at_order`는 **불변**. 메뉴 교체는 **삭제 후 재생성**으로 처리 권장.

---

#### 5.6.5 주문 항목 삭제

* **DELETE** `/api/v1/orders/{order_id}/items/{item_id}`
* 설명: 주문 항목 제거(기본 정책상 `PLACED`에서만 허용)
* 응답: 204 No Content
* 에러: 409(상태 충돌), 404(항목 없음)

---

#### 공통 비즈니스 규칙

* **주문/가게 일치**: `item_id`는 **해당 `order.store_id`에 속한 메뉴**여야 함(교차 담기 금지).
* **수량**: `quantity >= 1`
* **옵션 스키마**: `options_selected`는 메뉴의 `OptionGroup/Option` 규칙을 만족해야 함(서버 검증).
* **금액 산정**: `price_at_order * quantity`를 기준으로 주문 합계(`orders.total_price`)를 서버가 재계산/동기화.
* **상태 제약**: `PLACED` 외 상태에서 **생성/수정/삭제 불가**(409). 읽기는 가능.
* **권한**:

  * 소비자: 본인 주문만
  * 점주: 본인 가게 주문 **조회 허용**, 수정은 정책에 따라 금지(기본은 금지)
  * 운영자: 조회(정책에 따라)

---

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

### 6.1 주문(Order) 상태 (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> PLACED
    PLACED --> CONFIRMED: owner accepts
    CONFIRMED --> COOKING
    COOKING --> READY
    READY --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED

    PLACED --> CANCELLED: user/owner
    CONFIRMED --> CANCELLED: policy-allowed
    COOKING --> CANCELLED: policy-allowed
    READY --> CANCELLED: operator-only (optional)
    OUT_FOR_DELIVERY --> CANCELLED: operator-only (optional)

    DELIVERED --> [*]
    CANCELLED --> [*]
```
* **전이 불가 시** API는 `409 Conflict`로 응답합니다.
* **정합성 규칙**: 전이는 항상 트랜잭션 내에서 **금액 재계산/결제처리/상태저장**을 원자적으로 수행합니다.

### 6.2 결제(Payment) 상태 (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> INITIATED
    INITIATED --> AUTHORIZED: mock auth ok
    AUTHORIZED --> CAPTURED: on ORDER.CONFIRMED
    INITIATED --> FAILED: auth fail
    AUTHORIZED --> FAILED: capture fail
    CAPTURED --> [*]
```


* **자동 캡처 규칙**: 주문이 `CONFIRMED`로 전이되면 해당 주문의 **최신 총액을 기준**으로 결제가 `CAPTURED`(모의) 됩니다.
* **취소 처리**:

  * `AUTHORIZED` 상태 취소 → **void**
  * `CAPTURED` 상태 취소 → **refund** (부분/전액 정책은 추후 확장)

### 6.3 가게(Store) 승인 (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PENDING_APPROVAL
    PENDING_APPROVAL --> APPROVED
    PENDING_APPROVAL --> SUSPENDED
    APPROVED --> SUSPENDED
    APPROVED --> CLOSED
    SUSPENDED --> APPROVED
    CLOSED --> [*]
```

* **노출/주문 가능 정책(요약)**

  * `APPROVED`: 노출 O / 주문 O
  * `SUSPENDED`: 노출 O / 주문 X
  * `CLOSED`: 노출 X / 주문 X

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
  * `/auth/signup` | `/auth/login` | `/auth/refresh` — **로그인은 email + password 사용**
  * `/stores`, `/stores/{id}`, `/stores/{id}/menus` (공용 조회)
  * `/cart`, `/cart/items*` (장바구니 CRUD)
  * `/orders`, `/orders/{id}`, `/orders/{id}/cancel`, `/orders/{id}/items*` (주문 + 주문항목)
  * `/payments*` (결제 모의)
  * `/owner/stores` (점주 등록 요청)
  * `/operator/stores/{id}/approve | /operator/stores/{id}/suspend` (운영자 승인/중지)