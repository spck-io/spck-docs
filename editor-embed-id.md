# Menyematkan Editor

Pasang Spck Editor di dalam iframe untuk contoh yang dapat diedit, tutorial, atau alat kode. Wrapper `SpckEditor` berkomunikasi dengan iframe melalui `postMessage`, sehingga halaman Anda tidak memerlukan akses ke DOM-nya.

- Kode sumber dan tipe TypeScript: [spckio/spck-embed](https://github.com/spckio/spck-embed). Gunakan wrapper terbaru dengan editor terbaru; rilis lama seperti `spck-embed@0.2.0` memiliki bug pada event dan promise.
- Editor tersemat tidak mengaktifkan [mode pembaca layar](./screen-reader-support#screen-reader-limitations) secara otomatis.

## <a name="quick-start"></a>Mulai Cepat

Halaman ini membuat editor, mengatur teksnya, dan menampilkan setiap editan. Sajikan dari server web (bukan `file://`).

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Spck Editor example</title>
</head>
<body>
  <iframe
    id="editor"
    title="JavaScript editor"
    src="https://embed.spck.io/?theme=dracula"
    style="width:100%;height:420px;border:0"
  ></iframe>
  <p id="status">Connecting…</p>
  <pre id="output"></pre>

  <script src="https://embed.spck.io/embed/spck-embed.min.js"></script>
  <script>
    const editor = new SpckEditor('#editor');
    const output = document.getElementById('output');
    const status = document.getElementById('status');

    editor.on({
      textChange: (text) => { output.textContent = text; }
    });

    async function initialize() {
      await editor.connect();
      await editor.send({
        editor: {
          mode: 'javascript',
          text: 'console.log("Hello from Spck!");',
          fontSize: '14px',
          tabSize: 2,
          gutter: true
        }
      });
      output.textContent = await editor.getText();
      status.textContent = 'Ready';
    }

    initialize().catch((error) => {
      status.textContent = error.message || String(error);
    });
  </script>
</body>
</html>
```

- Daftarkan handler dengan `on()` sebelum `connect()` untuk menangkap event saat startup.
- Tunggu (await) `connect()` sebelum panggilan lain, dan await `send()` jika langkah berikutnya bergantung padanya. Keduanya mengembalikan promise; callback tidak didukung.

## <a name="loading-the-wrapper"></a>Memuat Wrapper

**HTML biasa:** muat skrip yang di-host seperti di atas. Skrip ini mendefinisikan `SpckEditor` global.

**Bundler:** instal wrapper dari checkout repositorinya:

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

Lalu gunakan named export-nya di kode yang berjalan di browser:

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

CommonJS juga bisa: `const { SpckEditor } = require('spck-embed')`. Berikan selector untuk iframe yang sudah ada, atau elemen iframe itu sendiri.

## <a name="iframe-url-options"></a>Opsi URL Iframe

| Parameter | Perilaku |
| --- | --- |
| `files` | Menampilkan menu file jika ada, kecuali nilainya `0`. Tersembunyi jika tidak disertakan. |
| `preview` | Mengaktifkan kontrol Run/pratinjau jika ada, kecuali nilainya `0`. Tersembunyi jika tidak disertakan. |
| `touch` | Mengaktifkan mode sentuh hanya jika nilainya `1`. |
| `theme` | Memilih tema awal. |
| `project` | Mengatur nama proyek awal; default-nya `main`. |
| `config_url` | Memuat konfigurasi awal dari URL JSON. Lihat [Konfigurasi Awal](#initial-configuration). |

Tema URL yang didukung adalah `chrome`, `xcode`, `ayu-light`, `dracula`, `monokai`, `ayu-mirage`, `one-light`, `one-dark`, dan `github-dark`.

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

Gunakan `files=0&preview=0` untuk menyembunyikan kedua fitur secara eksplisit. Opsi URL dibaca saat iframe dimuat; atur teks dan tampilan editor dengan `send()` setelah terhubung.

## <a name="connection-and-custom-origins"></a>Koneksi dan Origin Kustom

`new SpckEditor(iframeOrSelector, origin?)` secara default memakai origin editor `https://embed.spck.io`. Jika Anda meng-host editor sendiri, berikan origin iframe, termasuk skema dan port-nya, tanpa path URL:

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

Iframe harus menyajikan build editor tersemat. Argumen kedua konstruktor menunjukkan origin **editor**; penyimpanan proyek dibatasi secara terpisah menurut origin **halaman induk**.

`connect()` secara default mencoba 20 kali, dengan jeda 500 milidetik. Promise-nya resolve dengan `{ tries }` setelah editor diinisialisasi dan konfigurasi awal diterapkan. Promise-nya reject jika upaya koneksi gagal atau inisialisasi gagal. Jika Anda menavigasi atau mengganti iframe, buat wrapper untuk iframe baru dan hubungkan lagi.

## <a name="projects-and-files"></a>Proyek dan File

Semua properti di `send()` bersifat opsional. Promise-nya resolve dengan `{ success: true }` setelah operasi yang diminta selesai, atau reject dengan `Error` jika pemrosesan gagal. Satu pesan dapat membuat proyek, menulis file, membuka tab, dan mengonfigurasi editor sekaligus.

| Properti | Tipe | Arti |
| --- | --- | --- |
| `project` | `string` | Membuat atau membuka proyek ini. Jika `appendFiles` tidak disertakan atau `false`, file yang sudah ada diganti. |
| `appendFiles` | `boolean` | Dengan proyek bernama, `true` mempertahankan file yang ada dan hanya menulis atau menimpa path yang diberikan. |
| `files` | `{ path, text?, url? }[]` | Menulis file di proyek saat ini atau proyek bernama, sambil membuat folder induk bila perlu. |
| `open` | `string` atau `string[]` | Membuka file relatif terhadap proyek, atau mengatur daftar tab dan mengaktifkan file pertama di array. Array kosong tidak mengubah tab. |
| `clearProjects` | `boolean` atau `string[]` | `true` menghapus proyek milik origin induk ini; array hanya menghapus proyek yang disebutkan. |
| `editor` | `object` | Memperbarui buffer editor aktif dan pengaturannya. Lihat [Pengaturan Editor](#editor-settings). |

### <a name="create-a-web-project"></a>Membuat Proyek Web

Dengan `files=1&preview=1` di URL iframe, contoh ini menyediakan halaman masuk HTML, CSS, dan JavaScript. Gunakan kontrol Run di editor untuk mempratinjau proyek.

```javascript
await editor.send({
  project: 'web-demo',
  files: [
    {
      path: 'index.html',
      text: '<!doctype html><html><head><link rel="stylesheet" href="style.css"></head><body><h1 id="greeting"></h1><script src="index.js"></script></body></html>'
    },
    { path: 'style.css', text: 'body { font-family: sans-serif; padding: 2rem; }' },
    { path: 'index.js', text: 'document.getElementById("greeting").textContent = "Hello!";' }
  ],
  open: ['index.html', 'index.js', 'style.css']
});
```

String HTML di atas harus berada di modul JavaScript atau file skrip eksternal. Jika diletakkan di dalam elemen HTML `<script>`, escape tag penutup di dalamnya menjadi `<\/script>` agar browser tidak mengakhiri skrip luar terlalu cepat.

### <a name="update-files-without-replacing-the-project"></a>Memperbarui File Tanpa Mengganti Proyek

```javascript
await editor.send({
  project: 'web-demo',
  appendFiles: true,
  files: [{ path: 'src/helpers.js', text: 'export const double = n => n * 2;' }],
  open: 'src/helpers.js'
});

// Open another existing file without writing files or replacing the project.
await editor.send({ open: 'index.js' });
```

Jika `project` tidak disertakan, penulisan file memakai proyek aktif dan tidak menggantinya. Jika tidak ada proyek aktif untuk origin induk ini, editor membuat `main` untuk permintaan file/open. Memberikan nama proyek tanpa file dan tanpa `appendFiles: true` tetap mengganti proyek tersebut, jadi gunakan `appendFiles: true` untuk membuka kembali proyek yang ingin Anda pertahankan.

### <a name="load-a-file-from-a-url"></a>Memuat File dari URL

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

Iframe editor yang mengambil URL tersebut. Jika lintas origin, respons harus mengizinkan akses dari origin editor melalui CORS. Jika `url` dan `text` sama-sama diberikan, konten yang diambil yang dipakai.

### <a name="storage-and-paths"></a>Penyimpanan dan Path

Proyek disimpan di sistem file browser milik editor, di bawah root untuk setiap origin induk, termasuk skema dan port-nya. Origin yang berbeda tidak saling menimpa proyek dengan nama yang sama. Embed di origin induk yang sama berbagi penyimpanan ini, jadi gunakan nama proyek yang berbeda untuk contoh yang independen. Pengaturan penyimpanan browser menentukan apakah data bertahan antar-kunjungan.

`files[].path` dan `open` adalah input relatif terhadap proyek, seperti `src/index.js`. Path absolut, skema URL, backslash, dan segmen path `..` ditolak. Sebaliknya, event dan `get('currentFile')` mengembalikan path internal lengkap. Perlakukan path tersebut sebagai pengenal; ubah menjadi path relatif terhadap proyek sebelum mengirimkannya kembali sebagai input.

Implementasi terbaru memakai root baru per origin. Proyek yang dibuat oleh build lama di root bersama tidak dimigrasikan secara otomatis.

### <a name="clear-projects"></a>Menghapus Proyek

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

Operasi ini menghapus file proyek yang tersimpan. Kedua bentuk tidak menghapus proyek milik origin induk lain.

## <a name="editor-settings"></a>Pengaturan Editor

```javascript
await editor.send({
  editor: {
    mode: 'javascript',
    text: 'const answer = 42;\nconsole.log(answer);',
    fontSize: '16px',
    tabSize: 2,
    gutter: false,
    theme: 'dracula',
    position: { row: 1, column: 0 }
  }
});
```

| Pengaturan | Tipe | Arti |
| --- | --- | --- |
| `mode` | `string` | Mode bahasa Ace, seperti `javascript`, `typescript`, `html`, `css`, `json`, atau `markdown`. |
| `text` | `string` | Mengganti buffer aktif; `''` mengosongkannya. Ini tidak menulis file proyek dan tidak memicu `textChange`. Gunakan `files` untuk menulis isi file yang tersimpan. |
| `fontSize` | `string` | Ukuran font, seperti `14px`. |
| `tabSize` | `number` | Ukuran indentasi positif, seperti `2` atau `4`. |
| `gutter` | `boolean` | Menampilkan atau menyembunyikan nomor baris; `false` didukung. |
| `theme` | `string` | Mengganti tema editor. |
| `position` | `{ row, column }` | Memindahkan kursor dan menggulir ke baris tersebut. Kedua koordinat dimulai dari nol. |

Pengaturan diterapkan setelah file dibuat dan dibuka. Jika sebuah pesan berisi `open` dan `editor.text` sekaligus, penggantian teks berlaku pada buffer yang baru dibuka. Baca secara eksplisit dengan `getText()` jika UI host Anda memerlukan hasil pembaruan teks secara terprogram.

## <a name="read-editor-state"></a>Membaca Status Editor

| Metode | Nilai yang di-resolve |
| --- | --- |
| `getText()` | Teks buffer aktif. |
| `getMode()` | Nama mode bahasa. |
| `getTheme()` | Nama tema. |
| `getTabSize()` | Angka ukuran tab. |
| `getPosition()` | `{ row, column }`, dengan koordinat yang dimulai dari nol. |
| `get('currentFile')` | Path internal lengkap file aktif, atau tanpa path untuk sesi kosong. |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

`get()` generik juga menerima `text`, `mode`, `theme`, `tabSize`, dan `position`. Nama properti yang tidak didukung akan reject dengan error.

## <a name="subscribe-to-events"></a>Berlangganan Event

Berikan ke `on()` hanya handler yang Anda perlukan. Setiap handler baru menggantikan handler sebelumnya untuk event yang sama; handler untuk event lain tetap terdaftar.

| Event | Argumen callback |
| --- | --- |
| `textChange` | `(text, path)`; seluruh buffer aktif dan path internal lengkapnya, atau `null` untuk sesi kosong. |
| `positionChange` | `({ row, column })`. |
| `selectionChange` | `({ selectedText, selectionRanges })`; setiap rentang memiliki posisi `start` dan `end`. |
| `fileOpen` | `(path)`; string path internal lengkap, bukan objek file. |
| `projectOpen` | `(project)`; objek proyek dengan properti `dir`, bukan string nama proyek. |
| `projectClose` | Tanpa argumen. |
| `focus` | Tanpa argumen. |
| `blur` | Tanpa argumen. |

Contoh ini mengubah event file menjadi path relatif dan menampilkan teks yang dipilih. Daftarkan sebelum `connect()` agar event saat startup juga tertangkap.

```javascript
let projectDir = '';

editor.on({
  projectOpen: (project) => { projectDir = project.dir; },
  projectClose: () => { projectDir = ''; },
  fileOpen: (path) => {
    const prefix = projectDir + '/';
    const relativePath = projectDir && path.startsWith(prefix)
      ? path.slice(prefix.length)
      : path;
    console.log('Opened:', relativePath);
  },
  positionChange: ({ row, column }) => {
    console.log(`Line ${row + 1}, column ${column + 1}`);
  },
  selectionChange: ({ selectedText, selectionRanges }) => {
    console.log('Selection:', selectedText, selectionRanges);
  }
});
```

`textChange` melaporkan editan interaktif, bukan konfirmasi penyimpanan file. Handler berjalan secara sinkron di host saat pesannya tiba; gunakan debounce untuk pekerjaan berat di sisi host, seperti mengirim editan ke server Anda.

## <a name="initial-configuration"></a>Konfigurasi Awal

Gunakan `config_url` untuk memuat pesan JSON secara otomatis saat iframe dimulai, alih-alih mengirim proyek awal dari JavaScript host Anda. Iframe biasa sudah cukup, tanpa wrapper atau panggilan `connect()`. JSON-nya menerima properti yang sama dengan `send()`:

```json
{
  "project": "configured-demo",
  "appendFiles": true,
  "files": [
    { "path": "index.js", "text": "console.log('Configured demo');" }
  ],
  "open": "index.js",
  "editor": { "fontSize": "14px", "tabSize": 2 }
}
```

Bangun URL iframe dengan `URLSearchParams` agar URL konfigurasi di-encode dengan benar:

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

URL JSON harus dapat dibaca oleh iframe editor, termasuk izin CORS yang diperlukan. `project` di dalamnya lebih diutamakan daripada parameter query `project` milik iframe. Jika keduanya tidak memberikan nama, proyek awalnya adalah `main`. Konfigurasi awal secara default mempertahankan file yang ada (`appendFiles: true`); atur `appendFiles: false` secara eksplisit untuk proyek baru saat dimuat. Sebaliknya, `send({ project: ... })` berikutnya secara default mengganti proyek.

## <a name="troubleshooting"></a>Pemecahan Masalah

- **Koneksi gagal:** pastikan iframe memuat build embed, origin di konstruktor sama persis dengan origin iframe, dan browser mendukung `MessageChannel`. Izinkan lebih banyak percobaan jika pemuatan lebih lama daripada jangka waktu percobaan default.
- **Await `send()` menggantung atau argumen event tidak lengkap:** gunakan iframe dan wrapper versi terbaru bersama-sama. Build lama tidak mengonfirmasi permintaan konfigurasi dan mengirim payload event yang tidak kompatibel.
- **File hilang setelah membuka proyek:** sertakan `appendFiles: true` saat mengirim nama proyek yang sudah ada.
- **Gagal membuka file:** gunakan path-nya yang relatif terhadap proyek, termasuk folder, dan await dulu permintaan yang membuatnya.
- **File atau konfigurasi jarak jauh gagal dimuat:** periksa URL dan izin CORS dari origin iframe, bukan hanya dari halaman host Anda.
- **Mengatur teks tidak memperbarui pratinjau host:** `editor.text` tidak memicu event; perbarui UI host Anda dari `await editor.getText()` setelah `send()` resolve.
