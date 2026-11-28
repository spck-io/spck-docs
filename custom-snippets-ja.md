# <a name="custom-snippets"></a>カスタムスニペット

人気のフレームワーク向けの、すぐに使えるスニペットパックです。パックをインポートすると、スニペットの名前を入力したときに自動補完に表示されます。

カスタムスニペットを使うには、[Spck Editor Lite](./editor-lite) または[ゴールドプラン](./plans#feature-access)が必要です。自分で作成する方法は、[Lite のカスタムスニペット](./editor-lite#custom-snippets)をご覧ください。

## <a name="how-to-use"></a>パックをインポートする

1. 下からパックを選び、**JSON をコピー** をタップします。
2. Spck Editor で **環境設定 → エディタ設定 → カスタムスニペット** を開きます。
3. 上部の **コード** アイコンをタップすると、スニペットを JSON として編集できます。
4. 貼り付けてから、**更新** をタップします。

**更新すると、現在のスニペットはすべて置き換えられます。** 今のスニペットを残したい場合は、貼り付ける前に JSON をマージしてください。

![Spck Editor でスニペットパックをインポートする](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

各パックは言語ごとのキーで分かれています：`javascript_ls`、`python_ls`、`html_ls`、`css_ls`。

## <a name="snippet-packs"></a>スニペットパック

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
    <p>Hooks（useState、useEffect、useRef、useMemo、useCallback、useContext、useReducer）、関数コンポーネントとアロー関数コンポーネント、カスタムフック、forwardRef、Context Provider のパターン。</p>
    <p>対象モード: <code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>react.json をダウンロード</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">JSON をコピー</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>App Router の雛形（page、layout、loading、error、not-found）、ルートハンドラー、Server Actions、generateMetadata/StaticParams、Link、Image、動的 import、ナビゲーションフック、ミドルウェア。</p>
    <p>対象モード: <code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>nextjs.json をダウンロード</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">JSON をコピー</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>Composition API のプリミティブ、ライフサイクルフック、defineProps/Emits、Pinia ストア、Options API のフォールバック（スクリプト側）に加え、SFC の雛形、v-for/v-if/v-model/v-bind/v-on、スロット、トランジション、router-link（テンプレート側）。</p>
    <p>対象モード: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>vue.json をダウンロード</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">JSON をコピー</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>リアクティブ宣言、ライフサイクル、すべての種類のストア、イベントディスパッチャー（スクリプト側）に加え、コンポーネントの雛形、{#if}/{#each}/{#await}/{#key} ブロック、bind:/on:/class:/use: ディレクティブ、ストアの購読、スロット（テンプレート側）。</p>
    <p>対象モード: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>svelte.json をダウンロード</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">JSON をコピー</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>よく使うユーティリティの組み合わせ（flex/grid レイアウト、カード、ボタン、入力欄、バッジ、アラート）、レスポンシブとダークモードのバリアントに加え、CSS 側の @apply/@layer/@tailwind ディレクティブ。</p>
    <p>対象モード: <code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>tailwind.json をダウンロード</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">JSON をコピー</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>アプリの雛形、すべての HTTP メソッド、try/catch 付きの async ルート、ミドルウェア、認証ミドルウェア、エラーハンドラー、Router モジュール、CORS、静的ファイル、リクエストパラメーターのヘルパー。</p>
    <p>対象モード: <code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>express.json をダウンロード</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">JSON をコピー</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>アプリの雛形、GET/POST/PUT/DELETE ルート、async ハンドラー、パスとクエリのパラメーター、Pydantic モデル、Depends、HTTPException、APIRouter、BackgroundTasks、CORS ミドルウェア、ファイルアップロード、lifespan ハンドラー。</p>
    <p>対象モード: <code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>fastapi.json をダウンロード</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">JSON をコピー</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>モデル、関数ベースとクラスベースのビュー、DRF の APIView/ViewSet/Serializer、フォーム、urlpatterns、管理サイトへの登録、マイグレーション、カスタムマネージャー、シグナル、管理コマンド。</p>
    <p>対象モード: <code>python_ls</code> · <a href="/assets/snippets/django.json" download>django.json をダウンロード</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-django">JSON をコピー</button>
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

## <a name="customizing"></a>自分用にカスタマイズする

どのスニペットもアプリ内で編集できます。ダウンロードした JSON を先に編集してもかまいません。各スニペットは、`name`（入力する名前）と `snippet`（挿入される内容）でできています。

![Spck Editor でカスタムスニペットを編集する](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

追加すると便利なスニペットの例：プロジェクト用のページやコンポーネントの雛形、テストの定型コード、ログ出力の呼び出し、エラー処理付きのいつもの API 呼び出し。

<a name="see-also"></a>
