
### 아키텍처 개요

```
Client
  ├─ /api/consumer/**  → Nginx → web-consumer (Django: consumer_api)
  └─ /api/owner/**     → Nginx → web-owner    (Django: owner_api)

공용 앱: accounts, stores  (두 프로젝트가 공유)
DB: PostgreSQL (단일 인스턴스)
```

### Nginx (핵심 라우팅)

```nginx
upstream consumer_api { server web-consumer:8000; }
upstream owner_api    { server web-owner:8000; }

server {
  listen 80;
  location /api/consumer/ {
    proxy_pass http://consumer_api/;  # 접두사 제거 후 내부로 전달
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
  location /api/owner/ {
    proxy_pass http://owner_api/;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

---

### URL 매핑 구조 (끝→끝 흐름)

```
/ api / consumer / v1 / stores / ...
                   │
                   └─ consumer_api/urls.py
                         ├─ path("v1/auth/",   include("accounts.urls"))
                         ├─ path("v1/stores/", include("stores.urls"))       # 소비자용만
                         ├─ path("schema/", SpectacularAPIView)
                         └─ path("docs/",   Swagger(url="/api/consumer/schema/"))

/ api / owner / v1 / stores / ...
                 │
                 └─ owner_api/urls.py
                       ├─ path("admin/", admin.site.urls)
                       ├─ path("v1/auth/",   include("accounts.urls"))
                       ├─ path("v1/stores/", include("stores.owner_urls"))  # 사장님용만
                       ├─ path("schema/", SpectacularAPIView)
                       └─ path("docs/",   Swagger(url="/api/owner/schema/"))
```
