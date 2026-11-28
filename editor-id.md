# <a name="getting-started"></a>Memulai

<a name="getting-started-overview"></a>

Spck Editor adalah editor kode yang dibuat untuk ponsel dan tablet, dengan Git, pratinjau proyek, dan AI bawaan.

## <a name="versions"></a>Dapatkan aplikasinya

| Aplikasi | Platform | Penjelasan |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [Browser](https://spck.io/editor) | Gratis, dengan langganan Pendukung dan Emas opsional |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | Pembelian sekali bayar yang membuka alat pengeditan dan Git premium |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | Menambahkan terminal dengan Node.js dan npm |

Untuk memasang editor di situs web Anda sendiri, lihat [Menyematkan Editor](./editor-embed). Untuk membandingkan paket serta mempelajari Emas dan kredit AI, lihat [Paket dan Emas](./plans).

## <a name="getting-started-terminology"></a>Istilah dalam dokumentasi ini

| Istilah | Arti |
| --- | --- |
| Keyboard Ekstra | Baris simbol coding di atas keyboard ponsel. Tekan dan tahan tombol untuk simbol lainnya. |
| Keyboard Sentuh | Baris berisi tombol panah, Tab, dan tombol pengeditan lainnya. |
| Bilah Tindakan | Bilah Salin / Potong / Rekatkan yang muncul di atas teks yang dipilih. |
| Kursor Sentuh | Pegangan di layar untuk memindahkan kursor dan seleksi. |
| Tombol ⌘ / ⌥ | Ctrl (Command di Mac) dan Alt (Option di Mac) di Keyboard Sentuh. Aktifkan di **Preferensi → Sentuh**. |
| Menu Berkas | Tab **Berkas** di menu samping. |
| Mode Tablet | Tata letak bergaya desktop untuk layar besar, di **Preferensi → Sentuh**. |

## <a name="keyboard-shortcuts"></a>Pintasan keyboard

<a name="keyboard-shortcuts-overview"></a>

Pintasan ini berfungsi dengan keyboard fisik, atau dengan tombol ⌘ dan ⌥ di Keyboard Sentuh. Lihat semuanya di **Preferensi → Editor → Pintasan Keyboard**.

### <a name="keyboard-shortcuts-editor"></a>Pengeditan

| Pintasan | Tindakan |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | Batalkan / Ulangi |
| ⌘ D | Duplikasi baris |
| ⌘ / | Jadikan komentar atau batalkan komentar baris |
| ⌥ F | Format kode |
| ⌘ F | Cari |
| ⌘ G / ⌘ ⇧ G | Cari berikutnya / sebelumnya (memakai teks yang dipilih) |
| ⌘ L | Lompat ke baris |

### <a name="keyboard-shortcuts-quick-actions"></a>Aplikasi

| Pintasan | Tindakan |
| --- | --- |
| ⌘ O | File terbaru |
| ⌘ M | Tampilkan atau sembunyikan menu |
| ⌘ ⇧ C | Git commit |
| ⌘ ⇧ P | Jalankan pratinjau proyek |
| ⌘ ⌥ P | Tampilkan atau sembunyikan pratinjau proyek |
| ⌘ P | Pratinjau file saat ini (Markdown, SVG) |
| ⌘ ⇧ B | Buka pratinjau browser (proyek jarak jauh) |
| ⌘ K | Palet Perintah (Pendukung, Emas, atau Lite) |

<a name="screen-reader-support"></a>Untuk penggunaan dengan keyboard saja dan pembaca layar, lihat [Dukungan Pembaca Layar](./screen-reader-support).

## <a name="touch-settings"></a>Pengaturan sentuh

Semua pengaturan ini ada di **Preferensi → Sentuh**:

| Pengaturan | Fungsinya |
| --- | --- |
| <a name="touch-settings-extra"></a>Keyboard Ekstra | Simbol coding di atas keyboard. |
| <a name="touch-settings-predictive"></a>Keyboard Prediktif | Menggantikan Keyboard Ekstra dengan simbol sekali ketuk yang diurutkan menurut apa yang kemungkinan Anda ketik berikutnya. Aktif secara default di Lite. Memerlukan Pendukung, Emas, atau Lite. [Selengkapnya](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>Sentuh Keyboard | Tombol panah, Tab, dan lainnya. Tombolnya dapat disesuaikan. |
| Tampilkan Tombol ⌘ / Tampilkan Tombol ⌥ | Menambahkan Ctrl dan Alt ke Keyboard Sentuh untuk pintasan dan banyak kursor. |
| <a name="touch-settings-action-bar"></a>Bilah Tindakan | Bilah Salin / Potong / Rekatkan saat ada seleksi. |
| <a name="touch-settings-cursors"></a>Kursor Sentuh | Pegangan seleksi. Matikan hanya jika Anda memakai mouse atau trackpad. |
| Mode Tablet | Tata letak bergaya desktop untuk layar besar. |

## <a name="file-navigation"></a>Berpindah antar-file

<a name="file-navigation-overview"></a>

- **Menu Berkas:** jelajahi proyek. Ketuk ikon lokasi untuk melompat ke file yang sedang terbuka.
- **Breadcrumb:** jelajahi mulai dari folder file saat ini.
- **File terbaru (⌘ O):** cari file berdasarkan nama.
- Menu **Cari** dan **Kontrol Sumber**: buka file dari hasil pencarian atau perubahan Git.

### <a name="file-navigation-tabs"></a>Tab file

Tab file yang baru dibuka bersifat sementara sampai Anda mengeditnya (**Preferensi → Penampilan → Mode Tab File**: *Sematkan di Sunting*). Pilih *Selalu Sematkan* agar semua tab tetap ada. Tab dapat diurutkan berdasarkan nama, ekstensi, atau path. Untuk menyembunyikan tab, matikan **Preferensi → Penampilan → Tampilkan Tab File**.

## <a name="advanced-editing"></a>Tips pengeditan

- **Pilih kata:** ketuk dua kali kata tersebut.
- **Bungkus seleksi** dengan `()`, `[]`, `{}`, `''`, atau `""`: pilih teks, lalu ketik karakter pembukanya.
- **Indentasi blok:** pilih blok tersebut dan tekan Tab.
- <a name="multiple-cursors"></a>**Banyak kursor:** aktifkan tombol ⌥, tahan ⌥ dan ⌘, lalu ketuk setiap tempat yang Anda inginkan untuk kursor. Atau gunakan **Add Cursor Above** / **Add Cursor Below** di Palet Perintah.

## <a name="zen-mode"></a>Mode Zen: lebih banyak ruang di layar kecil

Matikan pengaturan berikut agar kode mendapat lebih banyak ruang:

1. **Preferensi → Editor → Nomor Baris**
2. **Preferensi → Penampilan → Tampilkan Tab File** (gunakan ⌘ O untuk berpindah file)
3. **Preferensi → Sentuh → Bilah Tindakan** (gunakan Keyboard Ekstra atau ⌘ C / ⌘ V)

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

Lihat [Dukungan Git](./git-support) untuk [token](./git-support#git-credentials), [pull request](./git-support#pull-request-management), [konflik merge](./git-support#merge-conflict-resolution), dan [keterbatasan](./git-support#git-limitations).
