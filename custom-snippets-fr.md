# <a name="custom-snippets"></a>Snippets personnalisés

Des packs de snippets prêts à l’emploi pour les frameworks populaires. Importez-en un, et ses snippets apparaissent dans l’autocomplétion quand vous tapez leur nom.

Les snippets personnalisés nécessitent [Spck Editor Lite](./editor-lite) ou une [formule Or](./plans#feature-access). Pour écrire les vôtres, consultez [Snippets personnalisés dans Lite](./editor-lite#custom-snippets).

## <a name="how-to-use"></a>Importer un pack

1. Choisissez un pack ci-dessous et touchez **Copier le JSON**.
2. Dans Spck Editor, ouvrez **Préférences → Éditeur → Snippets Personnalisées**.
3. Touchez l’icône **Code** en haut pour modifier les snippets en JSON.
4. Collez, puis touchez **Mise à jour**.

**La mise à jour remplace tous vos snippets actuels.** Pour les conserver, fusionnez le JSON avant de le coller.

![Import d’un pack de snippets dans Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

Chaque pack est indexé par langage : `javascript_ls`, `python_ls`, `html_ls` ou `css_ls`.

## <a name="snippet-packs"></a>Packs de snippets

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
    <p>Hooks (useState, useEffect, useRef, useMemo, useCallback, useContext, useReducer), composants fonctionnels et fléchés, hooks personnalisés, forwardRef et motifs Context Provider.</p>
    <p>Mode cible : <code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>Télécharger react.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">Copier le JSON</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>Squelettes App Router (page, layout, loading, error, not-found), gestionnaires de route, server actions, generateMetadata/StaticParams, Link, Image, import dynamique, hooks de navigation et middleware.</p>
    <p>Mode cible : <code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>Télécharger nextjs.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">Copier le JSON</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>Primitives de la Composition API, hooks de cycle de vie, defineProps/Emits, store Pinia et repli sur l’Options API (côté script), ainsi que squelette SFC, v-for/v-if/v-model/v-bind/v-on, slots, transitions et router-link (côté template).</p>
    <p>Modes cibles : <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>Télécharger vue.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">Copier le JSON</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>Déclarations réactives, cycle de vie, tous les types de stores et dispatcher d’événements (côté script), ainsi que squelette de composant, blocs {#if}/{#each}/{#await}/{#key}, directives bind:/on:/class:/use:, abonnement aux stores et slots (côté template).</p>
    <p>Modes cibles : <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>Télécharger svelte.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">Copier le JSON</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>Regroupements d’utilitaires courants (mises en page flex/grid, cartes, boutons, champs, badges, alertes), variantes responsive et mode sombre, ainsi que les directives @apply/@layer/@tailwind côté CSS.</p>
    <p>Modes cibles : <code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>Télécharger tailwind.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">Copier le JSON</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>Squelette d’application, toutes les méthodes HTTP, route async avec try/catch, middleware, middleware d’authentification, gestionnaire d’erreurs, module Router, CORS, fichiers statiques et helpers pour les paramètres de requête.</p>
    <p>Mode cible : <code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>Télécharger express.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">Copier le JSON</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>Squelette d’application, routes GET/POST/PUT/DELETE, gestionnaires async, paramètres de chemin et de requête, modèles Pydantic, Depends, HTTPException, APIRouter, BackgroundTasks, middleware CORS, envoi de fichiers et gestionnaires lifespan.</p>
    <p>Mode cible : <code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>Télécharger fastapi.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">Copier le JSON</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>Modèles, vues basées sur des fonctions et sur des classes, DRF APIView/ViewSet/Serializer, formulaires, urlpatterns, enregistrement dans l’admin, migrations, managers personnalisés, signaux et commandes de gestion.</p>
    <p>Mode cible : <code>python_ls</code> · <a href="/assets/snippets/django.json" download>Télécharger django.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-django">Copier le JSON</button>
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

## <a name="customizing"></a>Les adapter à vos besoins

Modifiez n’importe quel snippet dans l’application, ou modifiez d’abord le JSON téléchargé. Chaque snippet se compose d’un `name` (ce que vous tapez) et d’un `snippet` (ce qui est inséré).

![Modification d’un snippet personnalisé dans Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

Quelques bons snippets à ajouter : des squelettes de page ou de composant pour votre projet, le code de base de vos tests, des appels de journalisation et votre appel d’API habituel avec gestion des erreurs.

<a name="see-also"></a>
