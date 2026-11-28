# <a name="cli-reference"></a>Referensi CLI

<a name="key-features"></a>

Baru mengenal CLI? Mulailah dengan [Memulai](./cli-start).

## <a name="commands"></a>Perintah

<a name="cli-commands"></a>

| Perintah | Fungsinya |
| --- | --- |
| `spck` | Menjalankan CLI di folder saat ini |
| `spck --setup` | Menjalankan wizard penyiapan lagi |
| `spck --account` | Menampilkan email akun dan langganan Anda |
| `spck --logout` | Logout serta menghapus kredensial dan pengaturan koneksi yang tersimpan |
| `spck -r <dir>`, `--root <dir>` | Menyajikan folder lain untuk sesi ini |
| `spck -c <file>`, `--config <file>` | Memakai [file konfigurasi](./cli-config) lain |
| `spck -s <host>`, `--server <host>` | Memakai [server relay](#relay-server) tertentu |
| `spck --no-language-server` | Mematikan server bahasa TypeScript dan Python jarak jauh |
| `spck --locale <code>` | Mengatur bahasa CLI, misalnya `en`, `ja`, atau `zh-Hans` |
| `spck -h`, `spck -v` | Menampilkan bantuan atau versi |

## <a name="dashboard"></a>Dasbor

Di terminal interaktif, `spck` membuka dasbor layar penuh. Dasbor menampilkan editor yang terhubung, ping, jenis koneksi (Relay atau Jalur Cepat), dan pengaturan. Saat dijalankan dari pipe atau sebagai layanan, CLI mencetak log teks biasa.

| Tampilan | Tombol |
| --- | --- |
| Utama | `l` log · `c` kode QR · `r` relay · `m` terminal · `w` cegah komputer tidur · `q` `q` keluar |
| Pengaturan (tampilan utama) | `t` terminal · `b` pratinjau browser · `a` agen AI · `s` server bahasa · `u` verifikasi pengguna · `f` Jalur Cepat · `p` prompt ringkas · `i` wajibkan PIN |
| Log | `↑` `↓` atau `j` `k` gulir · `PgUp` `PgDn` per halaman · `←` `→` geser · `g` `G` atas / bawah · `Esc` kembali |
| Terminal | `↑` `↓` atau `j` `k` pilih · `x` `x` tutup · `Esc` kembali |
| Relay | `↑` `↓` pilih · `Enter` ganti · `Esc` kembali |

`Ctrl+L` menggambar ulang layar. `Ctrl+C` keluar; tekan sekali lagi untuk langsung keluar.

## <a name="relay-server"></a>Server relay

CLI dan editor bertemu melalui server relay. Saat pertama kali dijalankan, CLI memilih relay tercepat dan mengingatnya.

| Relay | Host |
| --- | --- |
| Relay US | `cli-na-1.spck.io` |
| Relay EU | `cli-eu-1.spck.io` |
| Relay Asia | `cli-ea-1.spck.io` |

**Anda tidak memilih relay di editor.** Kode QR membawa relay milik CLI. Saat Anda memasukkan ID Klien secara manual, editor memulai dari relay terdekat, yang lalu meneruskannya ke relay milik CLI.

Untuk berganti, tekan `r` di dasbor untuk melihat ping setiap relay, atau mulai dengan `spck -s <host>`. Pilihan Anda disimpan. Host lama `cli-sa-1` dan `cli-sas-1` masih berfungsi dan mengarah ke Relay US dan Relay Asia.

## <a name="fast-lane"></a>Jalur Cepat (Fast Lane)

Jalur Cepat menghubungkan editor **langsung** ke CLI melalui WebRTC, alih-alih meneruskan setiap pesan lewat relay. Rata-rata sekitar 2× lebih cepat, sehingga file, pencarian, Git, dan terminal terasa lebih responsif. Relay tetap dipakai untuk menyiapkan koneksi.

**Memerlukan:** langganan Pendukung atau Emas pada akun yang dipakai login di CLI, Spck CLI 0.7.0+, dan dukungan WebRTC di kedua perangkat.

**Mengaktifkan atau menonaktifkan:**

- **Editor:** gunakan sakelar **⚡ Jalur Cepat** di **Hubungkan ke CLI**, atau saat mengedit koneksi. Sakelar ini aktif secara default untuk koneksi baru pada Pendukung dan Emas, dan nonaktif secara default di Lite.
- **CLI:** tekan `f` di dasbor, atau atur [`fastLane.enabled`](./cli-config#fast-lane-settings). Mulai ulang CLI untuk menerapkannya.

Panel Berkas menunjukkan koneksi yang sedang Anda pakai, misalnya `Fast Lane · 24 ms` atau `Relay · 80 ms`.

**Jika Jalur Cepat tidak dapat terhubung**, editor kembali ke relay dan memberi tahu alasannya. Penyebab umum: CLI versi lama (`npm i -g spck`), Jalur Cepat dimatikan di CLI, tidak ada WebRTC di salah satu sisi, atau jaringan yang memblokir lalu lintas peer-to-peer.

**Keamanan:** WebRTC mengenkripsi lalu lintas (DTLS), dan bukti login CLI terikat pada sesi tersebut. Permintaan tetap ditandatangani, sama seperti di relay.

## <a name="connection-limits"></a>Paket dan batasan

| Paket | CLI sekaligus | Waktu harian | Jalur Cepat |
| --- | :---: | :---: | :---: |
| Gratis | 1 | 30 menit | — |
| Pendukung | 2 | Tanpa batas | ✓ |
| Emas | 5 | Tanpa batas | ✓ |

- Batas harian gratis direset pukul 00:00 UTC.
- Setiap CLI yang berjalan memakai satu slot. Hanya satu editor yang dapat terhubung ke sebuah CLI dalam satu waktu.
- Batasan mengikuti akun yang dipakai login di **CLI**, termasuk saat Anda terhubung dari Lite. Lihat [Paket](./plans#remote-projects).
- Jalankan `spck --account` untuk melihat paket Anda.

## <a name="troubleshooting"></a>Pemecahan masalah

<a name="daily-workflow"></a>

| Masalah | Solusi |
| --- | --- |
| Editor tidak menemukan CLI | Pastikan keduanya memakai **relay yang sama**. Lalu coba `spck --logout` dan `spck`. Pastikan firewall Anda mengizinkan lalu lintas WebSocket di port 443. |
| "Jalur Cepat tidak tersedia … menggunakan relay" | Anda masih terhubung melalui relay. Lihat [Jalur Cepat](#fast-lane) untuk penyebabnya. |
| Kode QR tidak dapat dipindai | Pindai dari **Hubungkan ke CLI** di Spck Editor, atau perbesar terminal. Hindari aplikasi QR pihak ketiga: kode tersebut berisi rahasia Anda. |
| Direktori root tidak ditemukan | Jalankan `spck --setup`, atau `spck --root /correct/path`. |
| Pengaturan tampak rusak | Jalankan `spck --logout`, lalu `spck --setup`. |
| Git tidak berfungsi | Instal Git 2.20+ dan periksa dengan `git --version`. |
| Pencarian lambat | Instal ripgrep (`brew install ripgrep`, `sudo apt-get install ripgrep`, atau `choco install ripgrep`). CLI menemukannya secara otomatis. |
| Izin ditolak | Jalankan CLI sebagai pengguna pemilik file. Jangan memakai `sudo`. |
| "Batas maksimum X koneksi CLI tercapai" | Tutup CLI lain yang sedang berjalan, atau upgrade. Lihat [batasan](#connection-limits). |
| "Batas harian gratis … telah tercapai" | Tunggu reset pukul 00:00 UTC, atau upgrade ke Pendukung atau Emas. |

<a name="support"></a>Masih buntu? Kirim email ke [support@spck.io](mailto:support@spck.io) atau gunakan **Laporkan Masalah** di preferensi Spck Editor.
