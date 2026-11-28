# <a name="editor-lite"></a>Spck Editor Lite

<a name="overview"></a>

Spck Editor Lite adalah aplikasi terpisah untuk [Android](https://play.google.com/store/apps/details?id=io.spck.lite) dan [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286). Sekali beli, alat pengeditan dan Git premium terbuka selamanya, tanpa akun atau langganan.

Lite mencakup semua yang ada di aplikasi gratis, plus:

- [Keyboard Prediktif](#predictive-keyboard): simbol sekali ketuk yang diurutkan sesuai posisi kursor Anda
- [Snippet Kustom](#custom-snippets): template kode Anda sendiri di autocomplete
- **Palet Perintah** (⌘ K): temukan dan jalankan tindakan editor apa pun
- [Pull request dan diff commit](#enhanced-git-integration)
- [Tema Neon](#neon-theme) dan latar Flow beranimasi, hanya di Lite
- [Dukungan iPhone Duo](./iphone-duo) di iOS

## <a name="comparison"></a>Lite vs. aplikasi lengkap

| | Lite | Aplikasi lengkap |
| --- | --- | --- |
| Harga | Pembelian sekali bayar | Gratis, atau paket bulanan |
| Keyboard Prediktif, Palet Perintah | ✓ | Pendukung atau Emas |
| Snippet Kustom | ✓ | Emas |
| Pull request dan diff commit | ✓ | Pendukung, Emas, atau Node |
| Tema Neon, latar Flow | ✓ | — |
| AI Chat | Hanya [agen lokal](./cli-acp) | AI cloud dengan kredit, dan agen lokal |
| Labs (proyek komunitas) dan koin Emas | — | ✓ |
| [Proyek jarak jauh](#remote-projects) | Gratis 30 mnt/hari, atau tanpa batas dengan paket di akun CLI | Gratis 30 mnt/hari, atau tanpa batas dengan paket |

Lihat [Paket dan Emas](./plans) untuk paket aplikasi lengkap.

## <a name="remote-projects"></a>Proyek jarak jauh

Lite dapat mengedit proyek di komputer atau server Anda melalui [Spck CLI](./cli-start). Lite tidak punya login, jadi batasnya mengikuti akun Spck **yang dipakai login di CLI**. Akun gratis mendapat 30 menit sehari. Untuk waktu tanpa batas dan Jalur Cepat, akun tersebut memerlukan Pendukung atau Emas, yang dibeli di aplikasi Spck Editor versi lengkap. Lihat [Paket: proyek jarak jauh di Lite](./plans#remote-projects).

## <a name="predictive-keyboard"></a>Keyboard Prediktif

Alih-alih menekan dan menahan tombol di Keyboard Ekstra, Keyboard Prediktif menampilkan simbol yang paling mungkin Anda perlukan saat itu, berdasarkan posisi kursor. Keyboard ini belajar dari seberapa sering setiap simbol muncul di posisi tersebut dalam kode nyata.

Bahasa yang didukung: JavaScript, TypeScript, Python, HTML, CSS, JSON, Java, C++, Go, Markdown, dan teks biasa.

Fitur ini aktif secara default di Lite. Matikan di **Preferensi → Sentuh → Keyboard Prediktif** untuk kembali ke Keyboard Ekstra standar. Keyboard ini hanya muncul bersama keyboard di layar, bukan dengan keyboard fisik.

## <a name="custom-snippets"></a>Snippet Kustom

Snippet adalah template yang muncul di autocomplete saat Anda mengetik namanya. Setiap snippet terikat pada satu bahasa, jadi snippet JavaScript tidak muncul di file Python.

**Menambahkan snippet:**

1. Buka **Preferensi → Editor → Snippets Kustom**.
2. Pilih bahasanya dan ketuk **+**.
3. Masukkan **pemicu** yang akan Anda ketik dan **isi** yang akan disisipkan.

**Placeholder** memungkinkan Anda melompati bagian snippet dengan Tab:

| Sintaks | Arti |
| --- | --- |
| `$1`, `$2`, … | Titik tab, berurutan |
| `${1:text}` | Titik tab dengan teks default yang terpilih |
| `$0` | Posisi akhir kursor |

Misalnya, pemicu `forloop` dengan isi berikut:

```
for (let ${1:i} = 0; ${1:i} < ${2:array}.length; ${1:i}++) {
  $0
}
```

Anda dapat mengekspor snippet ke file dan mengimpornya di perangkat lain. Untuk paket siap pakai untuk React, Vue, Django, dan lainnya, lihat [Snippet Kustom](./custom-snippets).

## <a name="neon-theme"></a>Tema Neon dan latar Flow

Neon adalah tema gelap dengan aksen cerah, dan menjadi default di Lite. Ubah di **Preferensi → Penampilan → Tema**. Atur latar Flow beranimasi di **Preferensi → Penampilan → Latar Belakang**.

## <a name="enhanced-git-integration"></a>Pull request dan diff commit

Lite menyertakan Git Lanjutan untuk proyek lokal:

- Buat, tinjau, gabungkan, dan tutup pull request di GitHub, GitLab, Bitbucket Cloud, dan Azure DevOps.
- Lihat file yang berubah di commit mana pun, beserta diff-nya.

Anda tetap memerlukan token dari penyedia Git Anda. Lihat [Dukungan Git](./git-support#git-credentials) untuk pengaturannya. Di Lite, draf **Buat dengan AI** memakai [agen lokal](./cli-acp) melalui Spck CLI.

## <a name="iphone-duo"></a>iPhone Duo

Di iPhone Duo, Lite menyesuaikan diri saat dilipat, diputar, dan saat keyboard muncul, serta menambahkan bilah tindakan. Lihat [Dukungan iPhone Duo](./iphone-duo).
