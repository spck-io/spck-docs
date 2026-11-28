# <a name="custom-snippets"></a>Benutzerdefinierte Snippets

Fertige Snippet-Pakete für beliebte Frameworks. Importieren Sie eines, und seine Snippets erscheinen in der Autovervollständigung, sobald Sie ihren Namen tippen.

Benutzerdefinierte Snippets erfordern [Spck Editor Lite](./editor-lite) oder einen [Gold-Tarif](./plans#feature-access). Wie Sie eigene schreiben, lesen Sie unter [Benutzerdefinierte Snippets in Lite](./editor-lite#custom-snippets).

## <a name="how-to-use"></a>Ein Paket importieren

1. Wählen Sie unten ein Paket und tippen Sie auf **JSON kopieren**.
2. Öffnen Sie in Spck Editor **Einstellungen → Editor → Individuelle Snippets**.
3. Tippen Sie oben auf das Symbol **Code**, um die Snippets als JSON zu bearbeiten.
4. Fügen Sie das JSON ein und tippen Sie auf **Aktualisieren**.

**Aktualisieren ersetzt alle Ihre aktuellen Snippets.** Um sie zu behalten, führen Sie das JSON vor dem Einfügen zusammen.

![Ein Snippet-Paket in Spck Editor importieren](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

Jedes Paket ist nach Sprache gegliedert: `javascript_ls`, `python_ls`, `html_ls` oder `css_ls`.

## <a name="snippet-packs"></a>Snippet-Pakete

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
    <p>Hooks (useState, useEffect, useRef, useMemo, useCallback, useContext, useReducer), Funktions- und Pfeilfunktions-Komponenten, eigene Hooks, forwardRef und Context-Provider-Muster.</p>
    <p>Zielmodus: <code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>react.json herunterladen</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">JSON kopieren</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>App-Router-Gerüste (page, layout, loading, error, not-found), Route Handler, Server Actions, generateMetadata/StaticParams, Link, Image, dynamischer Import, Navigations-Hooks und Middleware.</p>
    <p>Zielmodus: <code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>nextjs.json herunterladen</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">JSON kopieren</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>Grundbausteine der Composition API, Lifecycle-Hooks, defineProps/Emits, Pinia-Store und Options API als Alternative (Skriptseite) sowie SFC-Gerüste, v-for/v-if/v-model/v-bind/v-on, Slots, Transitions und router-link (Template-Seite).</p>
    <p>Zielmodi: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>vue.json herunterladen</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">JSON kopieren</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>Reaktive Deklarationen, Lifecycle, alle Store-Typen und Event-Dispatcher (Skriptseite) sowie Komponentengerüst, Blöcke {#if}/{#each}/{#await}/{#key}, Direktiven bind:/on:/class:/use:, Store-Abonnements und Slots (Template-Seite).</p>
    <p>Zielmodi: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>svelte.json herunterladen</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">JSON kopieren</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>Gängige Utility-Kombinationen (Flex-/Grid-Layouts, Karten, Buttons, Eingabefelder, Badges, Hinweise), Varianten für Responsive und Dark Mode sowie die CSS-Direktiven @apply/@layer/@tailwind.</p>
    <p>Zielmodi: <code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>tailwind.json herunterladen</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">JSON kopieren</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>App-Gerüst, alle HTTP-Methoden, asynchrone Route mit try/catch, Middleware, Auth-Middleware, Fehlerhandler, Router-Modul, CORS, statische Dateien und Helfer für Request-Parameter.</p>
    <p>Zielmodus: <code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>express.json herunterladen</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">JSON kopieren</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>App-Gerüste, Routen für GET/POST/PUT/DELETE, asynchrone Handler, Pfad- und Query-Parameter, Pydantic-Modelle, Depends, HTTPException, APIRouter, BackgroundTasks, CORS-Middleware, Datei-Uploads und Lifespan-Handler.</p>
    <p>Zielmodus: <code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>fastapi.json herunterladen</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">JSON kopieren</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>Models, funktions- und klassenbasierte Views, DRF APIView/ViewSet/Serializer, Formulare, urlpatterns, Admin-Registrierung, Migrationen, eigene Manager, Signale und Management-Befehle.</p>
    <p>Zielmodus: <code>python_ls</code> · <a href="/assets/snippets/django.json" download>django.json herunterladen</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-django">JSON kopieren</button>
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

## <a name="customizing"></a>Snippets anpassen

Bearbeiten Sie jedes Snippet in der App, oder bearbeiten Sie zuerst das heruntergeladene JSON. Jedes Snippet besteht aus einem `name` (was Sie tippen) und einem `snippet` (was eingefügt wird).

![Ein benutzerdefiniertes Snippet in Spck Editor bearbeiten](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

Lohnende Snippets: Seiten- oder Komponentengerüste für Ihr Projekt, Test-Boilerplate, Logging-Aufrufe und Ihr üblicher API-Aufruf mit Fehlerbehandlung.

<a name="see-also"></a>
