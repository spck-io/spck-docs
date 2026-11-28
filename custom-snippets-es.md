# <a name="custom-snippets"></a>Fragmentos personalizados

Paquetes de fragmentos listos para usar con los frameworks más populares. Importa uno y sus fragmentos aparecerán en el autocompletado cuando escribas sus nombres.

Fragmentos personalizados requiere [Spck Editor Lite](./editor-lite) o un [plan Oro](./plans#feature-access). Para escribir los tuyos, consulta [Fragmentos personalizados en Lite](./editor-lite#custom-snippets).

## <a name="how-to-use"></a>Importar un paquete

1. Elige un paquete más abajo y toca **Copiar JSON**.
2. En Spck Editor, abre **Opciones → Editor → Fragmentos personalizados**.
3. Toca el icono **Código** de la parte superior para editar los fragmentos como JSON.
4. Pega el contenido y toca **Actualizar**.

**Actualizar sustituye todos tus fragmentos actuales.** Para conservarlos, combina el JSON antes de pegarlo.

![Importar un paquete de fragmentos en Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

Cada paquete se organiza por lenguaje: `javascript_ls`, `python_ls`, `html_ls` o `css_ls`.

## <a name="snippet-packs"></a>Paquetes de fragmentos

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
    <p>Hooks (useState, useEffect, useRef, useMemo, useCallback, useContext, useReducer), componentes funcionales y de función flecha, hooks personalizados, forwardRef y patrones de Context Provider.</p>
    <p>Modo de destino: <code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>Descargar react.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>Estructura básica del App Router (page, layout, loading, error, not-found), route handlers, server actions, generateMetadata/StaticParams, Link, Image, importación dinámica, hooks de navegación y middleware.</p>
    <p>Modo de destino: <code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>Descargar nextjs.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>Primitivas de la Composition API, hooks del ciclo de vida, defineProps/Emits, store de Pinia y alternativa con la Options API (parte del script), además de la estructura básica de SFC, v-for/v-if/v-model/v-bind/v-on, slots, transiciones y router-link (parte de la plantilla).</p>
    <p>Modos de destino: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>Descargar vue.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>Declaraciones reactivas, ciclo de vida, todos los tipos de store y event dispatcher (parte del script), además de la estructura básica de componentes, bloques {#if}/{#each}/{#await}/{#key}, directivas bind:/on:/class:/use:, suscripción a stores y slots (parte de la plantilla).</p>
    <p>Modos de destino: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>Descargar svelte.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>Combinaciones habituales de utilidades (diseños flex/grid, tarjetas, botones, campos, insignias, alertas), variantes responsive y de modo oscuro, además de las directivas @apply/@layer/@tailwind en el CSS.</p>
    <p>Modos de destino: <code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>Descargar tailwind.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>Estructura básica de la app, todos los métodos HTTP, ruta asíncrona con try/catch, middleware, middleware de autenticación, manejador de errores, módulo Router, CORS, archivos estáticos y utilidades para los parámetros de la petición.</p>
    <p>Modo de destino: <code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>Descargar express.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>Estructura básica de la app, rutas GET/POST/PUT/DELETE, manejadores asíncronos, parámetros de ruta y de consulta, modelos de Pydantic, Depends, HTTPException, APIRouter, BackgroundTasks, middleware de CORS, subida de archivos y manejadores de lifespan.</p>
    <p>Modo de destino: <code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>Descargar fastapi.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">Copiar JSON</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>Modelos, vistas basadas en funciones y en clases, APIView/ViewSet/Serializer de DRF, formularios, urlpatterns, registro en el admin, migraciones, managers personalizados, señales y comandos de gestión.</p>
    <p>Modo de destino: <code>python_ls</code> · <a href="/assets/snippets/django.json" download>Descargar django.json</a></p>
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

## <a name="customizing"></a>Adáptalos a tu gusto

Edita cualquier fragmento en la app, o edita antes el JSON descargado. Cada fragmento tiene un `name` (lo que escribes) y un `snippet` (lo que se inserta).

![Editar un fragmento personalizado en Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

Buenos fragmentos para añadir: estructuras básicas de páginas o componentes de tu proyecto, el código repetitivo de las pruebas, las llamadas de registro y tu llamada habitual a la API con manejo de errores.

<a name="see-also"></a>
