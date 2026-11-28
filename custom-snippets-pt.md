# <a name="custom-snippets"></a>Snippets personalizados

Pacotes de snippets prontos para frameworks populares. Importe um e os snippets dele aparecem no autocompletar quando você digita o nome deles.

Os Snippets personalizados exigem o [Spck Editor Lite](./editor-lite) ou o [plano Ouro](./plans#feature-access). Para criar os seus, veja [Snippets personalizados no Lite](./editor-lite#custom-snippets).

## <a name="how-to-use"></a>Importar um pacote

1. Escolha um pacote abaixo e toque em **Copiar JSON**.
2. No Spck Editor, abra **Preferências → Editor → Snippets personalizados**.
3. Toque no ícone **Código** no topo para editar os snippets como JSON.
4. Cole e toque em **Atualizar**.

**Atualizar substitui todos os seus snippets atuais.** Para mantê-los, mescle o JSON antes de colar.

![Importando um pacote de snippets no Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

Cada pacote é indexado por linguagem: `javascript_ls`, `python_ls`, `html_ls` ou `css_ls`.

## <a name="snippet-packs"></a>Pacotes de snippets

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
    <p>Hooks (useState, useEffect, useRef, useMemo, useCallback, useContext, useReducer), componentes funcionais e com arrow functions, hooks personalizados, forwardRef e padrões de Context Provider.</p>
    <p>Modo alvo: <code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>Baixar react.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>Estrutura do App Router (page, layout, loading, error, not-found), route handlers, server actions, generateMetadata/StaticParams, Link, Image, importação dinâmica, hooks de navegação e middleware.</p>
    <p>Modo alvo: <code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>Baixar nextjs.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>Primitivas da Composition API, hooks de ciclo de vida, defineProps/Emits, store do Pinia e alternativa com a Options API (lado do script), além da estrutura de SFC, v-for/v-if/v-model/v-bind/v-on, slots, transições e router-link (lado do template).</p>
    <p>Modos alvo: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>Baixar vue.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>Declarações reativas, ciclo de vida, todos os tipos de store e event dispatcher (lado do script), além da estrutura de componente, blocos {#if}/{#each}/{#await}/{#key}, diretivas bind:/on:/class:/use:, assinatura de store e slots (lado do template).</p>
    <p>Modos alvo: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>Baixar svelte.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>Agrupamentos comuns de utilitários (layouts flex/grid, cards, botões, inputs, badges, alertas), variantes responsivas e de modo escuro, além das diretivas @apply/@layer/@tailwind no CSS.</p>
    <p>Modos alvo: <code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>Baixar tailwind.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>Estrutura do app, todos os métodos HTTP, rota assíncrona com try/catch, middleware, middleware de autenticação, tratador de erros, módulo Router, CORS, arquivos estáticos e helpers de parâmetros da requisição.</p>
    <p>Modo alvo: <code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>Baixar express.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>Estrutura do app, rotas GET/POST/PUT/DELETE, handlers assíncronos, parâmetros de caminho e de consulta, modelos Pydantic, Depends, HTTPException, APIRouter, BackgroundTasks, middleware de CORS, upload de arquivos e handlers de lifespan.</p>
    <p>Modo alvo: <code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>Baixar fastapi.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>Models, views baseadas em funções e em classes, DRF APIView/ViewSet/Serializer, forms, urlpatterns, registro no admin, migrações, managers personalizados, signals e management commands.</p>
    <p>Modo alvo: <code>python_ls</code> · <a href="/assets/snippets/django.json" download>Baixar django.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-django">Copiar JSON</button>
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

## <a name="customizing"></a>Deixe do seu jeito

Edite qualquer snippet no app ou edite antes o JSON baixado. Cada snippet tem um `name` (o que você digita) e um `snippet` (o que é inserido).

![Editando um snippet personalizado no Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

Bons snippets para adicionar: estruturas de páginas ou componentes do seu projeto, boilerplate de testes, chamadas de log e a sua chamada de API habitual com tratamento de erros.

<a name="see-also"></a>
