## 0. 목표

* **플랫폼 분리**: 소비자/사장님/백오피스(운영) API를 논리적으로 분리하고, 배포/확장/보안을 단순화.
* **권한 통제 일관성**: 중앙집중형 IAM(RBAC)로 역할 기반 접근 제어. 서비스별로 허용 user\_type만 통과.
* **운영 UX 분리**: Django Admin은 개발자 전용. 운영자는 **Backoffice 전용 API & UI** 사용.

---

## 1. 하이레벨 아키텍처

```
Client
  ├─ /api/consumer/**   → Nginx → web-consumer   (Django: consumer_api)
  ├─ /api/owner/**      → Nginx → web-owner      (Django: owner_api)
  └─ /api/backoffice/** → Nginx → web-backoffice (Django: backoffice_api)

공용 앱: accounts, stores
DB: PostgreSQL(단일 인스턴스)  ← 3개 API가 **하나의 Users/Domain** 공유
```

> 초기에는 **단일 DB + 단일 accounts 앱** 권장. 필요 시 추후 Auth 서비스 분리 가능(아래 §10).

---

## 2. Nginx 라우팅 (핵심)

```nginx
upstream consumer_api   { server web-consumer:8000; }
upstream owner_api      { server web-owner:8000; }
upstream backoffice_api { server web-backoffice:8000; }

server {
  listen 80;

  # 1) 소비자 API
  location /api/consumer/ {
    proxy_pass http://consumer_api/;  # 접두사 제거 후 내부로 전달
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  # 2) 사장님 API
  location /api/owner/ {
    proxy_pass http://owner_api/;     # 접두사 제거
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  # 3) 백오피스(운영자용) API — Admin 아님!
  location /api/backoffice/ {
    proxy_pass http://backoffice_api/;# 접두사 제거
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  # 4) Django Admin (개발자 전용)
  #    - owner_api의 urls.py에 path("admin/", admin.site.urls) 존재
  #    - URI 보존 위해 슬래시 없는 proxy_pass 사용
  location /admin/ {
    satisfy any;                           # allow 또는 basicAuth 둘 중 하나 통과 시 OK
    allow 10.0.0.0/8;                      # 사내망/VPN 대역 예시
    allow 192.168.0.0/16;
    deny all;

    auth_basic "Restricted";               # 2중 보호(선택)
    auth_basic_user_file /etc/nginx/.htpasswd;

    proxy_pass http://owner_api;           # ← 슬래시 없음 (/admin/ 그대로 전달)
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

### 2.1 Admin 라우팅 & 보안 원칙

* **/admin/** 은 개발자/보안팀 전용 **Django Admin**으로, **owner\_api**에 프록시합니다. 반면 **/api/backoffice/** 는 운영자 업무용 API이므로 **backoffice\_api**로 별도 분리합니다. 두 경로를 **절대 섞지 않습니다**.
* Admin 접근은 다음 중 최소 2가지를 **동시 적용** 권장: (1) **사내 IP/VPN allowlist**, (2) **BasicAuth(또는 SSO)**, (3) **URL 난독화**(예: `DJANGO_ADMIN_URL=/super-secret-admin/`), (4) mTLS/Cloud WAF.
* Admin은 가능하면 **사설 서브도메인**으로 분리(`admin.internal.example.com`)하고, 전 구간 **HTTPS**를 강제합니다.
* 침해 은닉 필요 시, 차단 응답을 **404**로 돌리는 것도 고려 가능합니다(보안 정책에 따름).

---

## 3. Django 프로젝트 구조(모노레포)

```
mini-baemin-api/
  accounts/            # 커스텀 User & IAM (공유)
  stores/              # 도메인(가게/메뉴 등) (공유)

  consumer_api/
    settings.py
    urls.py
    wsgi.py
  owner_api/
    settings.py
    urls.py
    wsgi.py
  backoffice_api/
    settings.py
    urls.py
    wsgi.py

  nginx/default.conf
  docker-compose.yml
```

### 3.1 URLConf 매핑 규칙

* **consumer\_api/urls.py**

  ```python
  urlpatterns = [
      path("v1/auth/",   include("accounts.urls_consumer")),
      path("v1/stores/", include("stores.urls_consumer")),
      path("schema/", SpectacularAPIView.as_view(), name="schema"),
      path("docs/",   SpectacularSwaggerView.as_view(url="/api/consumer/schema/"), name="swagger-ui"),
  ]
  ```
* **owner\_api/urls.py**

  ```python
  urlpatterns = [
      path("v1/auth/",   include("accounts.urls_owner")),
      path("v1/stores/", include("stores.urls_owner")),
      path("schema/", SpectacularAPIView.as_view(), name="schema"),
      path("docs/",   SpectacularSwaggerView.as_view(url="/api/owner/schema/"), name="swagger-ui"),
  ]
  ```
* **backoffice\_api/urls.py**

  ```python
  urlpatterns = [
      path("v1/auth/", include("accounts.urls_backoffice")),
      path("v1/moderation/", include("stores.urls_moderation")),
      path("schema/", SpectacularAPIView.as_view(), name="schema"),
      path("docs/",   SpectacularSwaggerView.as_view(url="/api/backoffice/schema/"), name="swagger-ui"),
      path("admin/", admin.site.urls),  # 개발자 전용(사내 IP/VPN 제한 권장)
  ]
  ```

> 포인트: 각 프로젝트가 **자신의 URL만 노출**. 서로의 엔드포인트를 include하지 않음.

---

## 4. 인증 전략 (서비스별 다르게)

### 4.1 공통: JWT(SimpleJWT)

* 각 서비스별 **`ALLOWED_USER_TYPES`** 로 토큰 사용자 유형 필터.
* 서비스별 **서명 키 분리** 또는 공용 키 + `aud`/`iss` 클레임으로 서비스 바인딩.

### 4.2 Consumer (일반 사용자)

* **회원가입 허용**: `email + password` (추후 `phone OTP` 추가 가능)
* 공개 엔드포인트는 **익명 허용**(예: 상점 목록), 단 **로그인된 경우 owner 토큰은 403**

  * 권한: `AllowAnonymousOrUserTypes` (`ALLOWED_USER_TYPES=["consumer"]`)

### 4.3 Owner (점주)

* **회원가입 제한**: 초대/승인 기반(Invitation Code) 권장. 무분별한 점주 계정 생성 방지.
* **로그인 방식**: **전화번호(`phone_number`) + 비밀번호** (선택: TOTP/MFA)
* **권한**: `IsAuthenticated + AllowUserTypes` (`ALLOWED_USER_TYPES=["owner"]`)

#### 4.3.1 구현 변경 사항 (전화번호 로그인)

**1) 모델 업데이트**

* 공용 `accounts.User`에 `phone_number` 컬럼 추가 및 **오너 한정 유니크** 제약.
* 한국 번호는 **E.164** 표준(`+82...`)으로 정규화 권장.

```python
# accounts/models.py
from django.db import models
from django.db.models import Q
from django.contrib.auth.models import AbstractBaseUser, PermissionsMixin
from django.core.validators import RegexValidator

class User(AbstractBaseUser, PermissionsMixin):
    email = models.EmailField(unique=True)
    username = models.CharField(max_length=150)
    user_type = models.CharField(max_length=20, choices=[
        ("consumer","consumer"), ("owner","owner"), ("operator","operator"), ("staff","staff")
    ])
    phone_number = models.CharField(
        max_length=20, null=True, blank=True,
        validators=[RegexValidator(r"^\+?[0-9]{8,15}$")]
    )
    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)

    USERNAME_FIELD = "email"
    REQUIRED_FIELDS = ["username"]

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["phone_number"], condition=Q(user_type="owner"), name="uniq_owner_phone"
            ),
        ]
        indexes = [models.Index(fields=["phone_number"])]

class Organization(models.Model):
    name = models.CharField(max_length=100)

class OrgMembership(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    org  = models.ForeignKey(Organization, on_delete=models.CASCADE)
    role = models.CharField(max_length=30)  # e.g. owner_admin, brand_manager
```

> **마이그레이션**: `makemigrations`/`migrate` 실행. 기존 오너 계정에는 `phone_number`를 채워주는 데이터 마이그레이션/스크립트 동반.

**2) 로그인 시리얼라이저/뷰 (SimpleJWT 커스텀)**

```python
# accounts/serializers_owner.py
from rest_framework import serializers
from rest_framework.exceptions import AuthenticationFailed
from rest_framework_simplejwt.serializers import TokenObtainPairSerializer
from .models import User

class OwnerLoginSerializer(TokenObtainPairSerializer):
    def validate(self, attrs):
        phone = attrs.get("phone_number")
        password = attrs.get("password")
        if not phone or not password:
            raise AuthenticationFailed("phone_number and password are required.")

        # E.164 정규화가 필요하다면 여기에서 처리
        # phone = normalize_e164(phone)

        try:
            user = User.objects.get(phone_number=phone, user_type="owner")
        except User.DoesNotExist:
            raise AuthenticationFailed("No owner account found for this phone number.")

        if not user.check_password(password):
            raise AuthenticationFailed("Invalid credentials.")
        if not user.is_active:
            raise AuthenticationFailed("User inactive or deleted.")

        token = self.get_token(user)
        return {
            "refresh": str(token),
            "access": str(token.access_token),
            "user_type": user.user_type,
        }
```

```python
# accounts/views_owner.py
from rest_framework.permissions import AllowAny
from rest_framework_simplejwt.views import TokenObtainPairView
from .serializers_owner import OwnerLoginSerializer

class OwnerLoginView(TokenObtainPairView):
    permission_classes = [AllowAny]
    serializer_class = OwnerLoginSerializer
```

```python
# accounts/urls_owner.py
from django.urls import path
from .views_owner import OwnerLoginView
urlpatterns = [
    path("login/", OwnerLoginView.as_view(), name="owner-login"),
]
```

**3) 오너 회원가입(선택)**

* 오너용 가입 엔드포인트가 있다면 `phone_number` **필수**로 받고, 서버에서 **정규화/중복 검사** 수행.
* 초대코드/승인 흐름과 결합 권장.

**4) Swagger 예시 갱신**

* `owner_api`의 `/v1/auth/login/` 요청 본문 예시를 아래처럼 변경:

```json
{
  "phone_number": "+821012345678",
  "password": "password123"
}
```

---

### 4.4 Backoffice (운영/심사/CS)

* **회원가입 금지**, 내부 생성. 회사 계정 + MFA 권장.

* 권한: `IsAuthenticated + AllowUserTypes` (`ALLOWED_USER_TYPES=["operator","staff"]`)

* Django Admin은 개발자/보안팀 한정(사내망/IP/VPN 제한). 운영은 별도 Backoffice UI 사용.
  (운영/심사/CS)

* **회원가입 금지**, 사용자 생성은 내부 프로세스(개발자/보안팀)

* 로그인: `email + password`(회사 계정) + MFA 권장

* 권한: `IsAuthenticated + AllowUserTypes` (`ALLOWED_USER_TYPES=["operator","staff"]`)

* **Django Admin은 개발자 전용**(is\_superuser) — 운영자는 별도 백오피스 UI 사용

---

## 5. IAM 설계 (RBAC)

### 5.1 모델 권장 구조

```python
# accounts/models.py
class User(AbstractBaseUser, PermissionsMixin):
    email = models.EmailField(unique=True)
    username = models.CharField(max_length=150)
    user_type = models.CharField(max_length=20, choices=[
        ("consumer","consumer"), ("owner","owner"), ("operator","operator"), ("staff","staff")
    ])
    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)   # 백오피스 접근 기준
    # 조직(가맹점 본사/브랜드 등) 필요 시 Organization + Membership로 확장

class Organization(models.Model):
    name = models.CharField(max_length=100)

class OrgMembership(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    org  = models.ForeignKey(Organization, on_delete=models.CASCADE)
    role = models.CharField(max_length=30)  # e.g. owner_admin, brand_manager
```

> 초기엔 `user_type`으로 충분. 다테넌시/브랜드/프랜차이즈까지 가면 `Organization`/`Membership` 활성화.

### 5.2 권한 클래스

```python
# accounts/permissions.py
class AllowUserTypes(BasePermission):
    def has_permission(self, request, view):
        allowed = getattr(settings, "ALLOWED_USER_TYPES", [])
        return bool(request.user and request.user.is_authenticated and
                    getattr(request.user, "user_type", None) in allowed)

class AllowAnonymousOrUserTypes(BasePermission):
    def has_permission(self, request, view):
        allowed = getattr(settings, "ALLOWED_USER_TYPES", [])
        if not request.user or not request.user.is_authenticated:
            return True  # 익명 허용
        return getattr(request.user, "user_type", None) in allowed
```

---

## 6. 서비스별 settings 핵심 값

```python
# consumer_api/settings.py
REST_FRAMEWORK = {
  "DEFAULT_PERMISSION_CLASSES": [
    "accounts.permissions.AllowAnonymousOrUserTypes",
  ],
  "DEFAULT_AUTHENTICATION_CLASSES": [
    "rest_framework_simplejwt.authentication.JWTAuthentication",
  ],
}
ALLOWED_USER_TYPES = ["consumer"]

# owner_api/settings.py
REST_FRAMEWORK = {
  "DEFAULT_PERMISSION_CLASSES": [
    "rest_framework.permissions.IsAuthenticated",
    "accounts.permissions.AllowUserTypes",
  ],
  "DEFAULT_AUTHENTICATION_CLASSES": [
    "rest_framework_simplejwt.authentication.JWTAuthentication",
  ],
}
ALLOWED_USER_TYPES = ["owner"]

# backoffice_api/settings.py
REST_FRAMEWORK = {
  "DEFAULT_PERMISSION_CLASSES": [
    "rest_framework.permissions.IsAuthenticated",
    "accounts.permissions.AllowUserTypes",
  ],
  "DEFAULT_AUTHENTICATION_CLASSES": [
    "rest_framework_simplejwt.authentication.JWTAuthentication",
  ],
}
ALLOWED_USER_TYPES = ["operator", "staff"]
```

> 공개 API가 필요한 경우에만 해당 뷰에 `permission_classes = [AllowAny]`를 **명시적으로** 선언.

---

## 7. 앱 URL 분리 (중요)

* `stores/urls_consumer.py` : 공개 목록/상세/메뉴 조회 등(익명 허용 가능)
* `stores/urls_owner.py` : 가게 생성/수정/메뉴 CRUD 등(소유자 권한)
* `stores/urls_moderation.py` : 심사/승인(운영 권한)

```python
# stores/urls_consumer.py
urlpatterns = [
  path("", StoreListView.as_view(), name="store-list"),
  path("<int:pk>/menus", MenuListView.as_view(), name="menu-list"),
]

# stores/urls_owner.py
urlpatterns = [
  path("", OwnerStoreListView.as_view(), name="owner-store-list"),
  path("create/", OwnerStoreCreateView.as_view(), name="owner-store-create"),
]

# stores/urls_moderation.py
urlpatterns = [
  path("menus/pending/", PendingMenuListView.as_view()),
  path("menus/<int:id>/approve/", ApproveMenuView.as_view()),
  path("menus/<int:id>/reject/", RejectMenuView.as_view()),
]
```

---

## 8. 도메인 워크플로(예: 메뉴 승인)

* `MenuProposal`(점주 제출) → 상태: `PENDING`/`APPROVED`/`REJECTED`
* Backoffice가 승인/반려 → 승인 시 실제 `Menu` 반영
* Consumer API는 **APPROVED만 노출**

```python
class MenuProposal(models.Model):
    store = models.ForeignKey(Store, on_delete=models.CASCADE)
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=10, default="PENDING")
    created_by = models.ForeignKey(User, on_delete=models.CASCADE)
    reviewed_by = models.ForeignKey(User, null=True, blank=True, related_name="reviewer", on_delete=models.SET_NULL)
```

---

## 9. 스웨거/문서 안정화

* 각 프로젝트 `docs/`는 **자기 스키마 절대경로** 사용

  * consumer: `SpectacularSwaggerView(... url="/api/consumer/schema/")`
  * owner: `... url="/api/owner/schema/"`
  * backoffice: `... url="/api/backoffice/schema/"`
* 로그인/회원가입은 `@extend_schema(auth=[])`로 인증 제외 명시

---

## 10. 확장 로드맵(선택)

* **Auth 중앙화**: accounts를 별도 `auth-api`로 분리, 각 서비스는 introspection/opaque token 사용
* **Multi‑tenant**: Organization/Brand 단위 샤딩 또는 스키마 분리
* **MFA/SSO**: Backoffice에 SSO(IdP, OIDC) 연계
* **API Gateway**: 공통 로깅/레이트리밋/Observability 추가

---

## 11. 마이그레이션 플랜 (현재 2‑API → 3‑API)

1. `backoffice_api` 프로젝트 추가(복사 + 최소 설정)
2. accounts에 `user_type` 확장: `operator/staff` 추가 및 마이그레이션
3. `stores/urls_moderation.py` 및 대응 뷰/시리얼라이저 구현
4. Nginx에 `/api/backoffice/` 업스트림 추가, Compose 서비스 `web-backoffice` 추가
5. Swagger 경로/테스트 커맨드 정리
6. 권한 검증 e2e 체크(아래 §12)

---

## 12. e2e 체크리스트(실행 커맨드)

```bash
# 1) 스키마
curl -I http://localhost/api/consumer/schema/
curl -I http://localhost/api/owner/schema/
curl -I http://localhost/api/backoffice/schema/

# 2) 회원가입/로그인(소비자)
CUS=$(curl -s -X POST http://localhost/api/consumer/v1/auth/login/ \
  -H 'Content-Type: application/json' \
  -d '{"email":"finalconsumer@example.com","password":"password123"}')
CUS_TOKEN=$(python -c "import json,sys;print(json.load(sys.stdin)['access'])" <<< "$CUS")

# 3) 점주 로그인 (전화번호 + 비밀번호)
OWN=$(curl -s -X POST http://localhost/api/owner/v1/auth/login/ \
  -H 'Content-Type: application/json' \
  -d '{"phone_number":"+821012345678","password":"password123"}')
OWN_TOKEN=$(python -c "import json,sys;print(json.load(sys.stdin)['access'])" <<< "$OWN")

# 4) 접근 통제 검증
# consumer 공개: 익명 200
curl -i http://localhost/api/consumer/v1/stores/
# consumer 보호: owner 토큰 403 기대 (AllowAnonymousOrUserTypes 동작 검증)
curl -i http://localhost/api/consumer/v1/stores/ -H "Authorization: Bearer $OWN_TOKEN"

# owner 보호: owner 토큰 200
curl -i http://localhost/api/owner/v1/stores/ -H "Authorization: Bearer $OWN_TOKEN"
# owner 보호: consumer 토큰 403
curl -i http://localhost/api/owner/v1/stores/ -H "Authorization: Bearer $CUS_TOKEN"

# backoffice 보호: operator/staff 토큰 200 (토큰 준비 시)
# curl -i http://localhost/api/backoffice/v1/moderation/menus/pending/ -H "Authorization: Bearer $OP_TOKEN"
```

---

## 13. 결정 포인트 & 권고안

* **/admin/** 은 `owner_api`로 프록시하고, **/api/backoffice/** 는 운영 API로 별도 프록시. **Admin ≠ Backoffice** 원칙 유지.
* **User 테이블 3개로 분리?** → **권장하지 않음**. 계정 중복/조인 지옥/거버넌스 비용↑. 하나의 `accounts_user` + `user_type/roles`로 통합.
* **Django Admin**은 개발자/보안팀 한정. 운영은 Backoffice UI + API로.
* 공개 엔드포인트는 `AllowAnonymousOrUserTypes`로 **익명 허용 + 오너 토큰 차단**을 동시에 달성.
* 각 서비스의 Swagger는 **절대 경로 스키마 URL** 사용으로 캐시/프록시 이슈 방지.

## 14. 다음 액션

* [ ] Nginx에 `/admin/` 보안 프록시(allow/deny + BasicAuth) 적용 후 재기동.

* [ ] Backoffice 라우팅 `/api/backoffice/` 및 `web-backoffice` 서비스 추가(있다면).

* [ ] Admin URL 난독화(`DJANGO_ADMIN_URL`) 적용 및 사설 서브도메인/HTTPS 구성.

* [ ] e2e 접근 통제 시나리오 재검증(consumer/owner/backoffice 토큰 교차 접근 테스트).

* [ ] 문서/위키 업데이트 및 운영자용 절차 명세.
