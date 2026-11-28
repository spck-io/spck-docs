# <a name="custom-snippets"></a>自定义代码片段

适用于热门框架的现成代码片段包。导入后，输入代码片段名称时，它们就会出现在自动补全中。

自定义代码片段需要 [Spck Editor Lite](./editor-lite) 或[金方案](./plans#feature-access)。要自己编写，请参阅 [Lite 中的自定义代码片段](./editor-lite#custom-snippets)。

## <a name="how-to-use"></a>导入代码片段包

1. 在下方选择一个代码片段包，点按 **复制 JSON**。
2. 在 Spck Editor 中打开 **设置 → 编辑器 → 自定 Snippets**。
3. 点按顶部的 **代码** 图标，以 JSON 形式编辑代码片段。
4. 粘贴，然后点按 **更新资料**。

**点按“更新资料”会替换您当前的所有代码片段。** 如需保留，请在粘贴前先合并 JSON。

![在 Spck Editor 中导入代码片段包](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

每个代码片段包都按语言分组：`javascript_ls`、`python_ls`、`html_ls` 或 `css_ls`。

## <a name="snippet-packs"></a>代码片段包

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
    <p>Hooks（useState、useEffect、useRef、useMemo、useCallback、useContext、useReducer）、函数组件和箭头函数组件、自定义 Hook、forwardRef，以及 Context Provider 模式。</p>
    <p>目标模式：<code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>下载 react.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">复制 JSON</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>App Router 脚手架（page、layout、loading、error、not-found）、路由处理程序、Server Actions、generateMetadata/StaticParams、Link、Image、动态导入、导航 Hook 和中间件。</p>
    <p>目标模式：<code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>下载 nextjs.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">复制 JSON</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>脚本部分：组合式 API 基础、生命周期钩子、defineProps/Emits、Pinia store 以及选项式 API 写法；模板部分：SFC 脚手架、v-for/v-if/v-model/v-bind/v-on、插槽、过渡和 router-link。</p>
    <p>目标模式：<code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>下载 vue.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">复制 JSON</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>脚本部分：响应式声明、生命周期、所有 store 类型和事件派发器；模板部分：组件脚手架、{#if}/{#each}/{#await}/{#key} 块、bind:/on:/class:/use: 指令、store 订阅和插槽。</p>
    <p>目标模式：<code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>下载 svelte.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">复制 JSON</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>常用工具类组合（flex/grid 布局、卡片、按钮、输入框、徽章、提示框）、响应式和深色模式变体，以及 CSS 中的 @apply/@layer/@tailwind 指令。</p>
    <p>目标模式：<code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>下载 tailwind.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">复制 JSON</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>应用脚手架、所有 HTTP 方法、带 try/catch 的异步路由、中间件、认证中间件、错误处理程序、Router 模块、CORS、静态文件和请求参数辅助函数。</p>
    <p>目标模式：<code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>下载 express.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">复制 JSON</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>应用脚手架、GET/POST/PUT/DELETE 路由、异步处理程序、路径和查询参数、Pydantic 模型、Depends、HTTPException、APIRouter、BackgroundTasks、CORS 中间件、文件上传和 lifespan 处理程序。</p>
    <p>目标模式：<code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>下载 fastapi.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">复制 JSON</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>模型、函数视图和类视图、DRF APIView/ViewSet/Serializer、表单、urlpatterns、admin 注册、迁移、自定义管理器、信号和管理命令。</p>
    <p>目标模式：<code>python_ls</code> · <a href="/assets/snippets/django.json" download>下载 django.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-django">复制 JSON</button>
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

## <a name="customizing"></a>按需定制

您可以在应用中编辑任意代码片段，也可以先编辑下载的 JSON。每个代码片段由 `name`（您输入的内容）和 `snippet`（插入的内容）组成。

![在 Spck Editor 中编辑自定义代码片段](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

值得添加的代码片段：项目的页面或组件脚手架、测试样板代码、日志调用，以及您常用的带错误处理的 API 调用。

<a name="see-also"></a>
