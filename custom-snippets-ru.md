# <a name="custom-snippets"></a>Пользовательские фрагменты

Готовые наборы фрагментов для популярных фреймворков. Импортируйте набор, и его фрагменты будут появляться в автодополнении, когда вы вводите их имена.

Для пользовательских фрагментов нужен [Spck Editor Lite](./editor-lite) или [тариф «Золото»](./plans#feature-access). Как написать свои, см. [Пользовательские фрагменты в Lite](./editor-lite#custom-snippets).

## <a name="how-to-use"></a>Импорт набора

1. Выберите набор ниже и нажмите **Скопировать JSON**.
2. В Spck Editor откройте **Настройки → Редактор → Пользовательские фрагменты**.
3. Нажмите значок **Код** вверху, чтобы редактировать фрагменты как JSON.
4. Вставьте JSON и нажмите **Обновить**.

**«Обновить» заменяет все ваши текущие фрагменты.** Чтобы сохранить их, объедините JSON перед вставкой.

![Импорт набора фрагментов в Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

Ключ каждого набора — язык: `javascript_ls`, `python_ls`, `html_ls` или `css_ls`.

## <a name="snippet-packs"></a>Наборы фрагментов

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
    <p>Хуки (useState, useEffect, useRef, useMemo, useCallback, useContext, useReducer), функциональные и стрелочные компоненты, собственные хуки, forwardRef и шаблоны Context Provider.</p>
    <p>Целевой режим: <code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>Скачать react.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">Скопировать JSON</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>Каркасы App Router (page, layout, loading, error, not-found), обработчики маршрутов, серверные действия, generateMetadata/StaticParams, Link, Image, динамический импорт, хуки навигации и middleware.</p>
    <p>Целевой режим: <code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>Скачать nextjs.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">Скопировать JSON</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>Примитивы Composition API, хуки жизненного цикла, defineProps/Emits, хранилище Pinia и запасной вариант на Options API (часть script), а также каркас SFC, v-for/v-if/v-model/v-bind/v-on, слоты, переходы и router-link (часть template).</p>
    <p>Целевые режимы: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>Скачать vue.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">Скопировать JSON</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>Реактивные объявления, жизненный цикл, все типы хранилищ и диспетчер событий (часть script), а также каркас компонента, блоки {#if}/{#each}/{#await}/{#key}, директивы bind:/on:/class:/use:, подписка на хранилище и слоты (часть template).</p>
    <p>Целевые режимы: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>Скачать svelte.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">Скопировать JSON</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>Частые группы утилит (раскладки flex/grid, карточки, кнопки, поля ввода, бейджи, оповещения), адаптивные варианты и варианты для тёмной темы, а также директивы @apply/@layer/@tailwind на стороне CSS.</p>
    <p>Целевые режимы: <code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>Скачать tailwind.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">Скопировать JSON</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>Каркас приложения, все методы HTTP, асинхронный маршрут с try/catch, middleware, middleware для аутентификации, обработчик ошибок, модуль Router, CORS, статические файлы и помощники для параметров запроса.</p>
    <p>Целевой режим: <code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>Скачать express.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">Скопировать JSON</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>Каркас приложения, маршруты GET/POST/PUT/DELETE, асинхронные обработчики, параметры пути и запроса, модели Pydantic, Depends, HTTPException, APIRouter, BackgroundTasks, CORS middleware, загрузка файлов и обработчики lifespan.</p>
    <p>Целевой режим: <code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>Скачать fastapi.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">Скопировать JSON</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>Модели, представления на функциях и классах, DRF APIView/ViewSet/Serializer, формы, urlpatterns, регистрация в админке, миграции, собственные менеджеры, сигналы и команды управления.</p>
    <p>Целевой режим: <code>python_ls</code> · <a href="/assets/snippets/django.json" download>Скачать django.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-django">Скопировать JSON</button>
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

## <a name="customizing"></a>Настройте под себя

Редактируйте любой фрагмент в приложении или сначала отредактируйте скачанный JSON. Каждый фрагмент состоит из `name` (что вы вводите) и `snippet` (что вставляется).

![Редактирование пользовательского фрагмента в Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

Что стоит добавить: каркасы страниц или компонентов для вашего проекта, заготовки тестов, вызовы логирования и ваш типичный вызов API с обработкой ошибок.

<a name="see-also"></a>
