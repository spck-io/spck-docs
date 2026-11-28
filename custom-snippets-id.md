# <a name="custom-snippets"></a>Snippet Kustom

Paket snippet siap pakai untuk framework populer. Impor salah satunya, dan snippet-nya muncul di autocomplete saat Anda mengetik namanya.

Snippet Kustom memerlukan [Spck Editor Lite](./editor-lite) atau [paket Emas](./plans#feature-access). Untuk menulis snippet sendiri, lihat [Snippet Kustom di Lite](./editor-lite#custom-snippets).

## <a name="how-to-use"></a>Impor paket

1. Pilih paket di bawah lalu ketuk **Salin JSON**.
2. Di Spck Editor, buka **Preferensi → Editor → Snippets Kustom**.
3. Ketuk ikon **Kode** di bagian atas untuk mengedit snippet sebagai JSON.
4. Tempelkan, lalu ketuk **Memperbarui**.

**Memperbarui menggantikan semua snippet Anda saat ini.** Untuk menyimpannya, gabungkan JSON-nya sebelum menempelkan.

![Mengimpor paket snippet di Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-import.gif)

Setiap paket dikelompokkan menurut bahasa: `javascript_ls`, `python_ls`, `html_ls`, atau `css_ls`.

## <a name="snippet-packs"></a>Paket Snippet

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
    <p>Hook (useState, useEffect, useRef, useMemo, useCallback, useContext, useReducer), komponen fungsi dan arrow, custom hook, forwardRef, dan pola Context Provider.</p>
    <p>Mode target: <code>javascript_ls</code> · <a href="/assets/snippets/react.json" download>Unduh react.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-react">Salin JSON</button>
      <pre><code class="hljs" id="snippet-json-react"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="nextjs">
    <p>Kerangka App Router (page, layout, loading, error, not-found), route handler, server action, generateMetadata/StaticParams, Link, Image, dynamic import, hook navigasi, dan middleware.</p>
    <p>Mode target: <code>javascript_ls</code> · <a href="/assets/snippets/nextjs.json" download>Unduh nextjs.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-nextjs">Salin JSON</button>
      <pre><code class="hljs" id="snippet-json-nextjs"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="vue">
    <p>Primitif Composition API, lifecycle hook, defineProps/Emits, store Pinia, dan cadangan Options API (sisi script), plus kerangka SFC, v-for/v-if/v-model/v-bind/v-on, slot, transisi, dan router-link (sisi template).</p>
    <p>Mode target: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/vue.json" download>Unduh vue.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-vue">Salin JSON</button>
      <pre><code class="hljs" id="snippet-json-vue"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="svelte">
    <p>Deklarasi reaktif, lifecycle, semua jenis store, dan event dispatcher (sisi script), plus kerangka komponen, blok {#if}/{#each}/{#await}/{#key}, direktif bind:/on:/class:/use:, langganan store, dan slot (sisi template).</p>
    <p>Mode target: <code>javascript_ls</code> + <code>html_ls</code> · <a href="/assets/snippets/svelte.json" download>Unduh svelte.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-svelte">Salin JSON</button>
      <pre><code class="hljs" id="snippet-json-svelte"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="tailwind">
    <p>Kelompok utilitas umum (tata letak flex/grid, kartu, tombol, input, badge, alert), varian responsif dan mode gelap, plus direktif @apply/@layer/@tailwind di sisi CSS.</p>
    <p>Mode target: <code>html_ls</code> + <code>css_ls</code> · <a href="/assets/snippets/tailwind.json" download>Unduh tailwind.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-tailwind">Salin JSON</button>
      <pre><code class="hljs" id="snippet-json-tailwind"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="express">
    <p>Kerangka aplikasi, semua metode HTTP, route async dengan try/catch, middleware, middleware autentikasi, error handler, modul Router, CORS, file statis, dan helper parameter request.</p>
    <p>Mode target: <code>javascript_ls</code> · <a href="/assets/snippets/express.json" download>Unduh express.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-express">Salin JSON</button>
      <pre><code class="hljs" id="snippet-json-express"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="fastapi">
    <p>Kerangka aplikasi, route GET/POST/PUT/DELETE, handler async, parameter path dan query, model Pydantic, Depends, HTTPException, APIRouter, BackgroundTasks, middleware CORS, unggah file, dan handler lifespan.</p>
    <p>Mode target: <code>python_ls</code> · <a href="/assets/snippets/fastapi.json" download>Unduh fastapi.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-fastapi">Salin JSON</button>
      <pre><code class="hljs" id="snippet-json-fastapi"></code></pre>
    </div>
  </div>

  <div class="snippet-tab-pane" data-pack="django">
    <p>Model, view berbasis fungsi dan kelas, DRF APIView/ViewSet/Serializer, form, urlpatterns, registrasi admin, migrasi, manager kustom, signal, dan management command.</p>
    <p>Mode target: <code>python_ls</code> · <a href="/assets/snippets/django.json" download>Unduh django.json</a></p>
    <div class="snippet-copy-wrap">
      <button type="button" class="snippet-copy-btn" data-target="snippet-json-django">Salin JSON</button>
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

## <a name="customizing"></a>Sesuaikan dengan kebutuhan Anda

Edit snippet mana pun di aplikasi, atau edit dulu JSON yang Anda unduh. Setiap snippet terdiri dari `name` (yang Anda ketik) dan `snippet` (yang disisipkan).

![Mengedit snippet kustom di Spck Editor](https://docs.spck.io/assets/gifs/custom-snippet-editing.gif)

Snippet yang layak ditambahkan: kerangka halaman atau komponen untuk proyek Anda, boilerplate pengujian, panggilan logging, dan panggilan API yang biasa Anda pakai beserta penanganan error-nya.

<a name="see-also"></a>
