<h1>전체 흐름(요약 다이어그램)</h1>
<pre><code>클라이언트
  ↓  (예: GET /api/consumer/v1/stores/)
Nginx (reverse proxy)
  ├─ /api/consumer/  → proxy_pass http://consumer_api/  → 내부요청: /v1/stores/
  └─ /api/owner/     → proxy_pass http://owner_api/     → 내부요청: /v1/stores/
                                   │
                          해당 Django 프로젝트 urlconf
                                   │
                     include(...)로 연결된 앱별 urls.py
</code></pre>
<hr>
<h1>1) Nginx 레이어 (서비스 스위치)</h1>
<p><code inline="">/api/consumer/</code>로 시작하면 <strong>consumer-api</strong> 컨테이너로,<br>
<code inline="">/api/owner/</code>로 시작하면 <strong>owner-api</strong> 컨테이너로 보냅니다.</p>
<pre><code class="language-nginx">location /api/consumer/ {
    proxy_pass http://consumer_api/;   # 접두사(/api/consumer/)는 제거되고 뒤 경로만 전달됨
}
location /api/owner/ {
    proxy_pass http://owner_api/;      # 접두사(/api/owner/)는 제거됨
}
</code></pre>
<ul>
<li>
<p>예) 외부요청 <code inline="">/api/consumer/v1/stores/</code> → 내부로는 <code inline="">/v1/stores/</code> 로 전달</p>
</li>
<li>
<p>예) 외부요청 <code inline="">/api/owner/v1/stores/create/</code> → 내부로는 <code inline="">/v1/stores/create/</code> 로 전달</p>
</li>
</ul>
<blockquote>
<p>포인트: <code inline="">proxy_pass .../;</code> 처럼 <strong>슬래시가 있는</strong> 형태라서, location 접두사가 <strong>깔끔히 제거</strong>됩니다.</p>
</blockquote>
<hr>
<h1>2) Django 프로젝트 레이어 (프로젝트 urlconf)</h1>
<h2>consumer-api</h2>
<pre><code class="language-python"># consumer_api/urls.py
from django.urls import include, path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns = [
    path("v1/stores/", include("stores.urls")),  # 소비자용 공개 엔드포인트
    path("schema/", SpectacularAPIView.as_view(), name="schema"),
    path("docs/", SpectacularSwaggerView.as_view(url="/api/consumer/schema/"), name="swagger-ui"),
]
</code></pre>
<ul>
<li>
<p>내부요청 <code inline="">/v1/stores/</code> → <code inline="">stores.urls</code>로 위임</p>
</li>
<li>
<p>Swagger HTML(<code inline="">/api/consumer/docs/</code>)는 스키마를 <code inline="">/api/consumer/schema/</code>로 로드</p>
</li>
</ul>
<h2>owner-api</h2>
<pre><code class="language-python"># owner_api/urls.py
from django.contrib import admin
from django.urls import include, path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns = [
    path("v1/auth/", include("accounts.urls")),
    path("v1/stores/", include("stores.owner_urls")),  # ← 중요! 여기서 v1/stores/로 시작
    path("admin/", admin.site.urls),
    path("schema/", SpectacularAPIView.as_view(), name="schema"),
    path("docs/", SpectacularSwaggerView.as_view(url="/api/owner/schema/"), name="swagger-ui"),
]
</code></pre>
<ul>
<li>
<p>외부 <code inline="">/api/owner/v1/stores/...</code> → 내부 <code inline="">/v1/stores/...</code> → <code inline="">stores.owner_urls</code> 매칭</p>
</li>
<li>
<p><strong>여기를 <code inline="">path("v1/owner/", ...)</code>로 해버리면</strong> 외부 경로가 <code inline="">/api/owner/v1/owner/...</code>처럼 어색해지거나, 기존 호출과 안 맞아 404가 납니다.</p>
</li>
</ul>
<hr>
<h1>3) 앱 레이어 (include 된 urls.py)</h1>
<h2>소비자용 <code inline="">stores/urls.py</code></h2>
<pre><code class="language-python"># stores/urls.py  (공개용)
from django.urls import path
from .views import StoreListView, MenuListView

urlpatterns = [
    path("", StoreListView.as_view(), name="store-list"),             # /v1/stores/
    path("&lt;int:store_id&gt;/menus", MenuListView.as_view(), name="menu") # /v1/stores/{id}/menus
]
</code></pre>
<h2>사장님용 <code inline="">stores/owner_urls.py</code></h2>
<pre><code class="language-python"># stores/owner_urls.py  (사장님용)
from django.urls import path
from .owner_views import OwnerStoreListView, OwnerStoreCreateView

urlpatterns = [
    path("", OwnerStoreListView.as_view(), name="owner-store-list"),        # /v1/stores/
    path("create/", OwnerStoreCreateView.as_view(), name="owner-store-create"), # /v1/stores/create/
]
</code></pre>
<blockquote>
<p>포인트: <strong>앱 urls.py 내부에서는 앞부분을 다시 중복하지 않습니다.</strong>(즉, <code inline="">v1/stores/</code>를 또 적지 않음)<br>
프로젝트 urlconf의 <code inline="">path("v1/stores/", include(...))</code>와 합쳐져 최종 경로가 완성됩니다.</p>
</blockquote>
<hr>
<h1>4) 실제 최종 엔드포인트 매핑 표</h1>

외부 URL (클라이언트가 요청) | Nginx가 내부로 넘기는 경로 | 매칭되는 Django urlconf | 최종 View (예)
-- | -- | -- | --
/api/consumer/v1/stores/ | /v1/stores/ | consumer_api → path("v1/stores/", include("stores.urls")) | StoreListView
/api/consumer/v1/stores/12/menus | /v1/stores/12/menus | consumer_api → stores.urls | MenuListView
/api/consumer/docs/ | /docs/ | consumer_api → Swagger HTML | (스키마 URL: /api/consumer/schema/)
/api/consumer/schema/ | /schema/ | consumer_api → SpectacularAPIView | OpenAPI YAML
/api/owner/v1/stores/ | /v1/stores/ | owner_api → path("v1/stores/", include("stores.owner_urls")) | OwnerStoreListView
/api/owner/v1/stores/create/ | /v1/stores/create/ | owner_api → stores.owner_urls | OwnerStoreCreateView
/api/owner/v1/auth/login/ | /v1/auth/login/ | owner_api → accounts.urls | LoginView
/api/owner/admin/ | /admin/ | owner_api → Django admin | Admin


<hr>
<h1>5) Swagger 경로 체크(중요 포인트)</h1>
<ul>
<li>
<p><strong>consumer</strong>: <code inline="">/api/consumer/docs/</code> HTML 안에서 스키마 URL이 **<code inline="">/api/consumer/schema/</code>**로 설정되어야 함</p>
</li>
<li>
<p><strong>owner</strong>: <code inline="">/api/owner/docs/</code> HTML 안에서 스키마 URL이 **<code inline="">/api/owner/schema/</code>**로 설정되어야 함</p>
</li>
</ul>
<p>둘 중 하나라도 <code inline="">/schema/</code>(루트)로 가리키면 404(다른 서비스로 요청됨) 날 수 있어요.</p>
<hr>
<h1>6) 빠른 점검 커맨드</h1>
<pre><code class="language-bash"># consumer 스키마 (200 기대)
curl -I http://localhost/api/consumer/schema/

# owner 스키마 (200 기대)
curl -I http://localhost/api/owner/schema/

# 라우팅 확인 (owner 목록)
curl -i http://localhost/api/owner/v1/stores/

# 라우팅 확인 (consumer 목록)
curl -i http://localhost/api/consumer/v1/stores/
</code></pre>
<blockquote>
<p>404가 뜨면: (1) Nginx location 접두사와 내부 Django 경로가 <strong>겹치지</strong> 않았는지,<br>
(2) <code inline="">include()</code> 앞 경로가 맞는지(<code inline="">v1/stores/</code> 등),<br>
(3) 앱 urls.py에서 <strong>중복 접두사 없이</strong> 선언했는지,<br>
(4) Swagger의 스키마 URL이 올바른지 확인!</p>
</blockquote>
<hr>