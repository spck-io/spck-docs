# <a name="plans"></a>Paket dan Emas

Spck Editor gratis. Langganan menambahkan fitur, kredit AI, dan Emas harian. Anda membelinya di aplikasi Spck Editor untuk iOS atau Android; langganan diperpanjang setiap bulan dan dibatalkan di toko aplikasi Anda. Lihat harganya di [spck.io/pricing](https://spck.io/pricing).

> **"Emas" punya dua arti.** **Emas** adalah paket langganan tertinggi. **Emas** juga mata uang dalam aplikasi Spck (koin) yang dimiliki setiap akun. Halaman ini membahas keduanya. Di Spck CLI dan beberapa pesan, paket Pendukung dan Emas tertulis dalam bahasa Inggris: Supporter dan Gold.

## <a name="feature-access"></a>Isi setiap paket

Setiap paket mencakup semua yang ada di paket sebelah kirinya.

| | Gratis | Pendukung | Emas |
| --- | :---: | :---: | :---: |
| Pengeditan, autocomplete, Git, pencarian, proyek tanpa batas | ✓ | ✓ | ✓ |
| [Pull request dan diff commit](./git-support#enhanced-git-integration) | — | ✓ | ✓ |
| [Keyboard Prediktif](./editor-lite#predictive-keyboard) dan Palet Perintah | — | ✓ | ✓ |
| [Snippet Kustom](./custom-snippets) | — | — | ✓ |
| [Kredit AI](#ai) setiap bulan | — | 500 | 1.250 |
| [Koin Emas](#gold) setiap hari | — | +15 | +40 |
| Waktu [Spck CLI](./cli-start) | 30 mnt/hari | Tanpa batas | Tanpa batas |
| CLI yang terhubung bersamaan | 1 | 2 | 5 |
| [Jalur Cepat](./cli#fast-lane) | — | ✓ | ✓ |

Paket Anda terikat pada akun Spck, jadi berlaku di setiap perangkat tempat Anda login.

### <a name="other-apps"></a>Lite dan Spck for NodeJS

Keduanya aplikasi terpisah:

- **[Spck Editor Lite](./editor-lite)** (sekali bayar): pull request, diff commit, Keyboard Prediktif, Palet Perintah, dan Snippet Kustom, plus tema Neon dan latar Flow. Proyek lokal tidak memerlukan akun atau langganan. Lite tidak punya kredit AI atau Emas; AI Chat-nya hanya bekerja dengan [agen lokal](./cli-acp).
- **Spck for NodeJS** (Android, bulanan atau seumur hidup): terminal dengan Node.js dan npm, plus pull request dan diff commit. Langganan Node juga memberi waktu CLI tanpa batas dengan 1 CLI sekaligus.

### <a name="remote-projects"></a>Proyek jarak jauh di Lite

Lite dapat membuka proyek di komputer atau server Anda melalui [Spck CLI](./cli-start). Lite tidak punya login, jadi batasnya mengikuti akun Spck **yang dipakai login di CLI**:

- **Akun gratis:** 30 menit sehari, 1 CLI sekaligus.
- **Pendukung atau Emas** (dibeli di aplikasi Spck Editor versi lengkap): waktu tanpa batas, lebih banyak CLI, dan Jalur Cepat.

Proyek lokal dan Git di Lite tetap termasuk dalam pembelian sekali bayar.

## <a name="ai"></a>Kredit AI

Fitur AI cloud (AI Chat, Buat dengan AI, draf PR) memakai kredit. Ada dua jenis:

| | Kredit bulanan | Kredit tambahan |
| --- | --- | --- |
| Cara mendapatkannya | Pendukung: 500, Emas: 1.250 setiap bulan | Beli dengan [koin Emas](#gold): 1 Emas = 1 kredit |
| Kredit yang tidak terpakai | Kembali ke jatah Anda setiap perpanjangan; tidak terbawa ke bulan berikutnya | Tidak pernah kedaluwarsa |
| Tanpa langganan | Tidak dapat dipakai | Tetap berfungsi |

Panel akun menampilkan kedua saldo dan kapan kredit bulanan direset. [Agen lokal](./cli-acp) (Claude Code, Codex, Gemini CLI) tidak memakai kredit; tagihannya dari penyedia AI Anda.

## <a name="gold"></a>Koin Emas

Emas adalah mata uang dalam aplikasi Spck. Anda punya satu saldo yang terikat pada akun Anda dan sama di setiap perangkat. Saldo ini ditampilkan di panel akun.

### <a name="earn-gold"></a>Mendapatkan Emas

| Cara | Jumlah |
| --- | --- |
| Membuat akun | 30 Emas |
| Langganan Pendukung | +15 Emas sehari (sekitar 450 sebulan) |
| Langganan Emas | +40 Emas sehari (sekitar 1.200 sebulan) |
| Tip dari komentar di lab Anda | Setengah dari setiap tip. Klaim di halaman lab Anda dengan menerima komentarnya. |
| Klon berbayar dari lab Anda | 1 Emas per klon, jika Anda mengaktifkan **Wajibkan Emas untuk mengklon** |

Emas harian ditambahkan saat Anda membuka Spck Editor selama berlangganan. Hari yang terlewat ditambahkan pada kunjungan berikutnya, hingga 30 hari ke belakang.

Emas tidak dapat dibeli dengan uang.

### <a name="spend-gold"></a>Membelanjakan Emas

| Untuk | Biaya |
| --- | --- |
| Komentar dengan tip di lab orang lain | 2, 10, 30, 50, atau 100 (Anda yang memilih) |
| Mempromosikan lab | 25 (1 hari), 60 (3 hari), atau 120 (7 hari) |
| Menerbitkan salinan lab lain, atau proyek yang diimpor | 40 |
| Mengklon lab yang mewajibkan Emas | 2 |
| Mengganti nama pengguna | 50 |
| Kredit AI tambahan | 1 per kredit |
| Buat dengan AI atau draf PR, saat kredit Anda habis | Ditagih per permintaan, sesuai model. Dikembalikan jika permintaan gagal. |

Setengah dari setiap tip dan biaya klon diberikan kepada pembuatnya; setengah lainnya dihapus untuk membatasi spam.

## <a name="subscription-ends"></a>Saat langganan berakhir

| | Yang terjadi |
| --- | --- |
| **Koin Emas** | **Saldo Anda tetap ada** dan masih bisa dibelanjakan. Emas harian berhenti. |
| Kredit AI tambahan | Tetap ada dan masih berfungsi. |
| Kredit AI bulanan | Tidak berfungsi lagi. |
| Fitur paket | Nonaktif: pull request dan diff commit, Keyboard Prediktif, Palet Perintah, menambah atau mengedit Snippet Kustom, dan Jalur Cepat. |
| Snippet Kustom | Snippet yang sudah Anda simpan tetap ada di perangkat dan masih muncul di autocomplete. |
| Spck CLI | Kembali ke batas gratis: 30 menit sehari, 1 CLI sekaligus. |
| Proyek dan file | Tidak terpengaruh. |

Buka Spck Editor sebelum langganan Anda berakhir untuk mengambil Emas harian yang terlewat. Jika nanti Anda berlangganan lagi, Emas harian dihitung mulai hari itu; hari tanpa langganan tidak dibayar.

Menghapus akun Spck Anda juga menghapus Emas Anda.

## <a name="faq"></a>Tanya jawab

**Apakah Emas saya tetap ada setelah langganan berakhir?** Ya. Koin Emas tidak pernah kedaluwarsa, dan Anda dapat membelanjakannya tanpa langganan. Hanya Emas harian yang berhenti.

**Apakah kredit AI bulanan terbawa ke bulan berikutnya?** Tidak. Kredit itu kembali ke jatah paket Anda setiap bulan. Untuk menyimpan kredit, tukarkan Emas menjadi kredit tambahan, yang tidak pernah kedaluwarsa.

**Apakah Emas berlaku di semua perangkat saya?** Ya. Emas disimpan bersama akun Anda. Login dengan akun yang sama.

**Bisakah saya membeli Emas?** Tidak. Anda mendapatkannya dari langganan atau dari tip dan klon lab Anda.

**Apakah pembelian Lite sudah termasuk langganan?** Tidak. Lite adalah pembelian sekali bayar. Proyek jarak jauh memakai paket dari akun yang dipakai login di CLI: akun gratis mendapat 30 menit sehari. Lihat [di atas](#remote-projects).
