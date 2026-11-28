# <a name="custom-snippets"></a>커스텀 스니펫

인기 프레임워크용 기성 스니펫 팩입니다. 팩을 가져오면 스니펫 이름을 입력할 때 자동 완성에 나타납니다.

커스텀 스니펫을 쓰려면 [Spck Editor Lite](./editor-lite) 또는 [금 플랜](./plans#feature-access)이 필요합니다. 직접 작성하려면 [Lite의 커스텀 스니펫](./editor-lite#custom-snippets)을 참고하세요.

## <a name="how-to-use"></a>팩 가져오기

1. 아래에서 팩을 고르고 **JSON 복사**를 탭합니다.
2. Spck Editor에서 **설정 → 편집기 → 커스텀 스니펫**을 엽니다.
3. 위쪽의 **코드** 아이콘을 탭해 스니펫을 JSON으로 편집합니다.
4. 붙여 넣은 다음 **업데이트**를 탭합니다.

**업데이트하면 현재 스니펫이 모두 바뀝니다.** 기존 스니펫을 유지하려면 붙여 넣기 전에 JSON을 합치세요.

![Spck Editor에서 스니펫 팩 가져오기](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

각 팩은 언어별 키로 구성됩니다: `javascript_ls`, `python_ls`, `html_ls`, `css_ls`.

## <a name="snippet-packs"></a>스니펫 팩

<div class="snippet-tabs">
  <div class="snippet-tabs-nav">
    <button type="button" class="snippet-tab-btn" data-pack="react">React</button>
    <button type="button" class="snippet-tab-btn" data-pack="nextjs">Next.js</button>
    <button type="button" class="snippet-tab-btn" data-pack="vue">Vue</button>
    <button type="button" class="snippet-tab-btn" data-pack="svelte">Svelte</button>
    <button type="button" class="snippet-tab-btn" data-pack="tailwind">Tailwind</button>
    <button type="button" class="snippet-tab-btn" data-pack="express">Express</button>
    <button type="button" class="snippet-tab-btn" data-pack="fastapi">FastAPI</button>
    <button type="button" class="snippet-tab-btn" data-pack="django">Django</button>
  </div>

  <div class="snippet-tab-pane" data-pack="react">
    <p>훅(useState, useEffect, useRef, useMemo, useCallback, useContext, useReducer), 함수형 및 화살표 함수 컴포넌트, 커스텀 훅, forwardRef, Context Provider 패턴.</p>
    <p>대상 모드: <code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>react.json 다운로드</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">JSON 복사</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>App Router 기본 구조(page, layout, loading, error, not-found), 라우트 핸들러, 서버 액션, generateMetadata/StaticParams, Link, Image, 동적 import, 내비게이션 훅, 미들웨어.</p>
    <p>대상 모드: <code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>nextjs.json 다운로드</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">JSON 복사</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>Composition API 기본 요소, 라이프사이클 훅, defineProps/Emits, Pinia 스토어, Options API 대안(스크립트 쪽)과 SFC 기본 구조, v-for/v-if/v-model/v-bind/v-on, 슬롯, 트랜지션, router-link(템플릿 쪽).</p>
    <p>대상 모드: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>vue.json 다운로드</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">JSON 복사</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>반응형 선언, 라이프사이클, 모든 스토어 유형, 이벤트 디스패처(스크립트 쪽)와 컴포넌트 기본 구조, {#if}/{#each}/{#await}/{#key} 블록, bind:/on:/class:/use: 디렉티브, 스토어 구독, 슬롯(템플릿 쪽).</p>
    <p>대상 모드: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>svelte.json 다운로드</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">JSON 복사</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>자주 쓰는 유틸리티 조합(flex/grid 레이아웃, 카드, 버튼, 입력, 배지, 알림), 반응형 및 다크 모드 변형, CSS 쪽 @apply/@layer/@tailwind 디렉티브.</p>
    <p>대상 모드: <code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>tailwind.json 다운로드</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">JSON 복사</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>앱 기본 구조, 모든 HTTP 메서드, try/catch를 쓰는 비동기 라우트, 미들웨어, 인증 미들웨어, 오류 핸들러, Router 모듈, CORS, 정적 파일, 요청 매개변수 헬퍼.</p>
    <p>대상 모드: <code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>express.json 다운로드</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">JSON 복사</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>앱 기본 구조, GET/POST/PUT/DELETE 라우트, 비동기 핸들러, 경로 및 쿼리 매개변수, Pydantic 모델, Depends, HTTPException, APIRouter, BackgroundTasks, CORS 미들웨어, 파일 업로드, lifespan 핸들러.</p>
    <p>대상 모드: <code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>fastapi.json 다운로드</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">JSON 복사</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>모델, 함수 기반 및 클래스 기반 뷰, DRF APIView/ViewSet/Serializer, 폼, urlpatterns, 관리자 등록, 마이그레이션, 커스텀 매니저, 시그널, 관리 명령.</p>
    <p>대상 모드: <code>python_ls</code> · <a href="/assets/snippets/django.json" download>django.json 다운로드</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-django">JSON 복사</button>
      <pre><code class="hljs" id="snippet-json-django"></code></pre>
    </div>
  </div>
</div>

<script>
(function () {
  var loaded = {};

  function escapeHtml(s) {
    return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
  }

  function loadPack(id) {
    if (loaded[id]) return Promise.resolve(loaded[id]);
    return fetch('/assets/snippets/' + id + '.json')
      .then(function (r) { return r.text(); })
      .then(function (text) {
        loaded[id] = text;
        var el = document.getElementById('snippet-json-' + id);
        if (el) el.innerHTML = escapeHtml(text);
        return text;
      })
      .catch(function () {
        var el = document.getElementById('snippet-json-' + id);
        if (el) el.textContent = 'Failed to load snippet pack.';
      });
  }

  function activate(id) {
    document.querySelectorAll('.snippet-tab-btn').forEach(function (b) {
      b.classList.toggle('active', b.dataset.pack === id);
    });
    document.querySelectorAll('.snippet-tab-pane').forEach(function (p) {
      p.classList.toggle('active', p.dataset.pack === id);
    });
    loadPack(id);
  }

  document.querySelectorAll('.snippet-tab-btn').forEach(function (btn) {
    btn.addEventListener('click', function () { activate(btn.dataset.pack); });
  });

  document.querySelectorAll('.snippet-copy-btn').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var targetId = btn.dataset.target;
      var packId = targetId.replace('snippet-json-', '');
      loadPack(packId).then(function (text) {
        if (!text) return;
        var done = function () {
          var original = btn.textContent;
          btn.textContent = 'Copied!';
          btn.classList.add('copied');
          setTimeout(function () {
            btn.textContent = original;
            btn.classList.remove('copied');
          }, 1500);
        };
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(text).then(done, done);
        } else {
          var ta = document.createElement('textarea');
          ta.value = text;
          document.body.appendChild(ta);
          ta.select();
          try { document.execCommand('copy'); } catch (_) {}
          document.body.removeChild(ta);
          done();
        }
      });
    });
  });

  activate('react');
})();
</script>

## <a name="customizing"></a>나에게 맞게 고치기

앱에서 스니펫을 바로 편집하거나, 다운로드한 JSON을 먼저 편집하세요. 각 스니펫은 `name`(입력하는 이름)과 `snippet`(삽입되는 내용)으로 이루어집니다.

![Spck Editor에서 커스텀 스니펫 편집하기](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

추가하면 좋은 스니펫: 프로젝트용 페이지나 컴포넌트 기본 구조, 테스트 상용구, 로깅 호출, 오류 처리를 포함한 자주 쓰는 API 호출.

<a name="see-also"></a>
