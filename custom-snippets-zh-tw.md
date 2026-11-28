# <a name="custom-snippets"></a>自訂程式碼片段

為熱門框架準備的現成程式碼片段包。匯入後，輸入程式碼片段名稱時就會出現在自動完成中。

自訂程式碼片段需要 [Spck Editor Lite](./editor-lite) 或[金方案](./plans#feature-access)。若要自行撰寫，請參閱 [Lite 中的自訂程式碼片段](./editor-lite#custom-snippets)。

## <a name="how-to-use"></a>匯入程式碼片段包

1. 在下方選擇一個程式碼片段包，然後點選 **複製 JSON**。
2. 在 Spck Editor 中開啟 **設定 → 編輯器 → 自訂 Snippets**。
3. 點選頂端的 **程式碼** 圖示，以 JSON 編輯程式碼片段。
4. 貼上後點選 **更新資料**。

**更新資料會取代您目前所有的程式碼片段。** 若要保留它們，請在貼上前先合併 JSON。

![在 Spck Editor 中匯入程式碼片段包](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

每個程式碼片段包都以語言為鍵：`javascript_ls`、`python_ls`、`html_ls` 或 `css_ls`。

## <a name="snippet-packs"></a>程式碼片段包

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
    <p>Hooks（useState、useEffect、useRef、useMemo、useCallback、useContext、useReducer）、函式元件與箭頭函式元件、自訂 Hook、forwardRef，以及 Context Provider 模式。</p>
    <p>目標模式：<code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>下載 react.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">複製 JSON</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>App Router 骨架（page、layout、loading、error、not-found）、路由處理常式、伺服器動作、generateMetadata/StaticParams、Link、Image、動態匯入、導覽 Hook，以及中介軟體。</p>
    <p>目標模式：<code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>下載 nextjs.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">複製 JSON</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>Composition API 基本元素、生命週期 Hook、defineProps/Emits、Pinia store，以及 Options API 備用寫法（script 端），另有 SFC 骨架、v-for/v-if/v-model/v-bind/v-on、插槽、轉場效果和 router-link（template 端）。</p>
    <p>目標模式：<code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>下載 vue.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">複製 JSON</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>響應式宣告、生命週期、所有 store 類型和事件分派器（script 端），另有元件骨架、{#if}/{#each}/{#await}/{#key} 區塊、bind:/on:/class:/use: 指令、store 訂閱和插槽（template 端）。</p>
    <p>目標模式：<code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>下載 svelte.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">複製 JSON</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>常用的工具類別組合（flex/grid 版面、卡片、按鈕、輸入框、徽章、警示），響應式與深色模式變體，以及 CSS 端的 @apply/@layer/@tailwind 指令。</p>
    <p>目標模式：<code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>下載 tailwind.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">複製 JSON</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>應用程式骨架、所有 HTTP 方法、搭配 try/catch 的非同步路由、中介軟體、驗證中介軟體、錯誤處理常式、Router 模組、CORS、靜態檔案，以及請求參數輔助函式。</p>
    <p>目標模式：<code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>下載 express.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">複製 JSON</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>應用程式骨架、GET/POST/PUT/DELETE 路由、非同步處理常式、路徑與查詢參數、Pydantic 模型、Depends、HTTPException、APIRouter、BackgroundTasks、CORS 中介軟體、檔案上傳，以及 lifespan 處理常式。</p>
    <p>目標模式：<code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>下載 fastapi.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">複製 JSON</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>模型、函式型與類別型視圖、DRF APIView/ViewSet/Serializer、表單、urlpatterns、管理後台註冊、遷移、自訂管理器、信號，以及管理指令。</p>
    <p>目標模式：<code>python_ls</code> · <a href="/assets/snippets/django.json" download>下載 django.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-django">複製 JSON</button>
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

## <a name="customizing"></a>打造專屬於您的程式碼片段

您可以在應用程式中編輯任何程式碼片段，也可以先編輯下載的 JSON。每個程式碼片段由 `name`（您輸入的內容）和 `snippet`（插入的內容）組成。

![在 Spck Editor 中編輯自訂程式碼片段](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

值得新增的程式碼片段：專案的頁面或元件骨架、測試樣板、記錄呼叫，以及您慣用、包含錯誤處理的 API 呼叫。

<a name="see-also"></a>
