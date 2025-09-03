> **목적:** `admin-api` 도입을 결정하면서, 로컬/운영 환경에서의 **서브도메인 라우팅**, **Gas Mask(Hosts)**, **Nginx 동작**과 **전체 아키텍처**를 한눈에 정리합니다.

---

## 목차

1. 개요
2. 용어 정리
3. Nginx와 Gas Mask의 관계
4. “서브도메인”이란? 어떻게 할당하나
5. 동작 원리 (요청 흐름)
6. 구현 예시 (현재 구성 기준)
7. 전체 시스템 구성: 독립 API와 앱
8. 자주 겪는 이슈 & 해결
9. 보안/HTTPS 메모
10. 체크리스트
---

## 1. 개요

* **목표:** `admin.myapp.local` 같은 **서브도메인**으로 각 API를 분리·접속.
* **개발환경:** 로컬 머신 ↔ Nginx(컨테이너) ↔ 각 API(컨테이너).
* **네임해결:** 로컬에서는 **Gas Mask**로 `도메인 → 127.0.0.1` 매핑.
* **라우팅:** Nginx가 **Host 헤더(서브도메인)** 를 보고 적절한 upstream으로 리버스 프록시.

---

## 2. 용어 정리

* **Gas Mask:** macOS용 Hosts 파일 관리자. `도메인 → IP` 고정 매핑을 GUI로 관리.
* **Hosts 파일:** OS 로컬 DNS 우선순위 테이블. 개발 시 `*.local / *.test`를 127.0.0.1로 지정.
* **Nginx 서버블록(server):** `server_name`(호스트명)에 따라 요청을 분기하는 가상호스트 설정.
* **Upstream:** Nginx가 트래픽을 전달할 **백엔드(컨테이너)** 그룹.

---

## 3. Nginx와 Gas Mask의 관계

* **Gas Mask(Hosts)**: **도메인 → 127.0.0.1**로만 해석해 줍니다. (DNS 역할 **대체/우회**)
* **Nginx**: **127.0.0.1:80**에서 **Host 헤더**(예: `admin.myapp.local`)를 보고 **server\_name** 매칭 → 해당 upstream으로 **프록시**.

> 요약: Gas Mask는 **“찾아오는 길”**, Nginx는 **“어디로 보내줄지”**.

---

## 4. “서브도메인”이란? 어떻게 할당하나

* **정의:** `admin.myapp.local`에서 `admin`은 **myapp.local의 하위 도메인**.
* **로컬 할당:** Hosts(Gas Mask)에 아래처럼 등록하면 **운영 DNS 없이** 로컬에서 사용 가능.

  ```bash
  127.0.0.1 admin.myapp.local
  127.0.0.1 customer-api.myapp.local
  127.0.0.1 owner-api.myapp.local
  127.0.0.1 backoffice-api.myapp.local
  ```
* **권장 TLD:** `.local`도 가능하지만 macOS mDNS 충돌 가능성 있음 → **`.test` 권장**(예: `admin.myapp.test`).

---

## 5. 동작 원리 (요청 흐름)

```mermaid
sequenceDiagram
    autonumber
    participant B as 브라우저
    participant H as Hosts(Gas Mask)
    participant N as Nginx(컨테이너)
    participant W as web-<api>(컨테이너)

    B->>H: admin.myapp.local 이름해결?
    H-->>B: 127.0.0.1 반환
    B->>N: Host: admin.myapp.local 로 HTTP 요청
    N->>N: server_name 매칭(admin.myapp.local)
    N->>W: proxy_pass로 upstream 전달
    W-->>N: 응답(HTML/JSON/STATIC)
    N-->>B: 최종 응답
```

---

## 6. 구현 예시 (현재 구성 기준)

### 6.1 Gas Mask(Hosts)

```bash
# myapp project domains
127.0.0.1 admin.myapp.local
127.0.0.1 customer-api.myapp.local
127.0.0.1 owner-api.myapp.local
127.0.0.1 backoffice-api.myapp.local
```

### 6.2 Nginx (요지)

* **catch-all**(경로 기반)과 **admin 서브도메인 전용**을 분리:

```nginx
# upstreams
upstream consumer_api   { server web-consumer:8000; }
upstream owner_api      { server web-owner:8000; }
upstream backoffice_api { server web-backoffice:8000; }
upstream admin_api      { server web-backoffice:8000; }

# (1) 기본: 경로 기반 라우팅
server {
  listen 80 default_server;
  server_name _;
  location /static/ { root /app; }
  location /media/  { alias /app/media/; }

  location /api/consumer/  { proxy_pass http://consumer_api/;  ... }
  location /api/owner/     { proxy_pass http://owner_api/;     ... }
  location /api/backoffice/{ proxy_pass http://backoffice_api/;... }

  # (선택) 기존 /admin/ 경로 유지
  location /admin/ { proxy_pass http://admin_api; ... }
}

# (2) admin 서브도메인 전용
server {
  listen 80;
  server_name admin.myapp.local;

  # 정적/미디어 (STATIC_ROOT=/app/static, MEDIA_ROOT=/app/media 가정)
  location /static/ { root /app;  expires 1h; access_log off; }
  location /media/  { alias /app/media/; expires 1h; access_log off; }

  # (선택) 프록시 레벨 헬스
  # location = /health { add_header Content-Type text/plain; return 200 "ok\n"; }

  location / {
    proxy_pass http://admin_api;
    proxy_set_header Host $host; proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_http_version 1.1; proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
  }
}
```

> **주의:** `location /api/backoffice/ { proxy_pass http://admin_api/; }`처럼 **끝에 슬래시**가 있으면 프리픽스가 `/`로 **치환**됩니다(경로 리라이트).

---

## 7. 전체 시스템 구성: 독립 API와 앱

* **멀티 API 구성(독립 서비스):**

  * `consumer-api`, `owner-api`, `backoffice-api`, `admin-api(신규)`
  * 각자 **컨테이너**, **포트**, **릴리스 주기**를 독립적으로 관리.
* **Nginx 라우팅 방식 2가지:**

  1. **경로 기반:** `example.com/api/consumer/…` → 간단하지만 URL이 길어짐.
  2. **서브도메인 기반:** `consumer-api.example.com` → 서비스 경계가 명확, CORS/쿠키 도메인 전략 수월.
* **정적/미디어 서빙:**

  * **collectstatic → STATIC\_ROOT**로 모아서 Nginx가 직접 서빙(성능·단순성).
  * **공유 볼륨**(예: `static_data`)을 Nginx와 웹 컨테이너에 **동일 경로**로 마운트 권장.

---

## 8. 자주 겪는 이슈 & 해결

* **conflicting server name** 경고
  → 같은 포트에 `server_name admin.myapp.local`이 **두 번** 선언됨. 하나만 남기고, 기본 서버는 `server_name _; listen 80 default_server;`.
* **정적파일이 안 뜸**
  → `collectstatic` 미실행, `STATIC_ROOT`와 Nginx 경로 불일치, 또는 Nginx에 `/static/` 라우팅 없음.
* **/api/backoffice/health 404**
  → admin vhost가 **루트로 프록시** 중인데 프리픽스 경로로 호출함. 리라이트 추가하거나 백엔드에 `/health` 구현.
* **로컬에서만 접속됨**
  → Hosts는 로컬 전용. 팀원 공유는 **개별 Hosts 설정** 또는 **dev DNS/Ingress** 필요.
* **`.local` 충돌**
  → macOS mDNS(Bonjour)와 간섭 가능. 가능하면 **`.test`** 사용.

---

## 9. 보안/HTTPS 메모

* 쿠키를 서브도메인 간 공유하려면: `Set-Cookie: Domain=.myapp.local; SameSite=None; Secure`
  → **HTTPS 필수**. 로컬은 `mkcert`로 `*.myapp.local`/`*.myapp.test` 인증서 발급 후 `listen 443 ssl;` 구성.
* 운영환경은 **Let’s Encrypt/ACME** 자동화 권장(nginx-proxy, certbot 등).

---

## 10. 체크리스트

* [ ] Gas Mask(Hosts) 활성화: `127.0.0.1 admin.myapp.local`
* [ ] Nginx: **catch-all**와 **admin vhost** 분리, 중복 `server_name` 제거
* [ ] 정적/미디어: `STATIC_ROOT=/app/static`, Nginx `/static/` 서빙, `collectstatic` 완료
* [ ] 업스트림: `admin_api → web-backoffice:8000`(임시) → **`web-admin:8000`** 전환 예정
* [ ] (선택) `/health` 마련(Nginx 레벨 또는 백엔드 구현)
* [ ] (선택) CORS/쿠키/HTTPS 전략 정의

---

### 부록: 빠른 명령 모음

```bash
# Nginx 컨테이너에서 설정 검사/재적용
docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload

# backoffice 정적 수집(경로 확정 버전)
docker compose exec web-backoffice sh -lc 'cd /app/backoffice-api && python manage.py collectstatic --noinput'

# static 응답 확인
curl -I http://admin.myapp.local/static/admin/css/base.css
```