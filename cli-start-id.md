# <a name="getting-started"></a>Memulai dengan Spck CLI

<a name="overview"></a>

Spck CLI menghubungkan Spck Editor di ponsel atau tablet Anda ke sebuah folder di komputer atau server Anda. Anda mengedit file aslinya dan memakai Git, terminal, pratinjau server lokal, serta agen AI lokal dari ponsel. Lalu lintas data melewati relay terenkripsi, atau langsung melalui [Jalur Cepat](./cli#fast-lane) pada paket Pendukung dan Emas.

![Mengedit proyek jarak jauh di Spck Editor](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[Tonton video promosinya](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>Persyaratan

| Persyaratan | Detail |
| --- | --- |
| Node.js | 22.22.2+, 24.15.0+, atau 26.0.0+ |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) atau [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Akun Spck | Akun gratis mendapat 30 menit sehari. Pendukung dan Emas tanpa batas. Lite memakai paket dari akun yang dipakai login di CLI ([detail](./plans#remote-projects)). |
| Git 2.20+ (opsional) | Untuk Git di proyek jarak jauh |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (opsional) | Membuat pencarian proyek jauh lebih cepat |

## <a name="installation"></a>Instalasi

Jalankan tanpa menginstal:

```bash
npx spck@latest
```

Atau instal secara global, lalu jalankan `spck`:

```bash
npm install -g spck
```

Perbarui instalasi global dengan `npm install -g spck@latest`.

## <a name="first-time-setup"></a>Pertama kali dijalankan

Jalankan `spck` di folder proyek Anda. Wizard penyiapan akan:

1. **Memasukkan Anda ke akun.** Tekan Enter untuk membuka browser dan login ke akun Spck Anda. Jika browser tidak dapat menjangkau komputer ini, pindai kode QR login atau buka tautan yang ditampilkan di perangkat lain.
2. **Menetapkan proyek.** Pilih folder root yang dapat diakses editor (default: folder saat ini) dan nama tampilan.
3. **Melindungi rahasia.** Jika folder memiliki `.gitignore`, wizard menawarkan untuk menambahkan `.spck-editor/`. Pilih **Y** — folder itu menautkan ke rahasia koneksi Anda.

Login Anda disimpan di `~/.spck-editor/.credentials.json`. Jalankan `spck --setup` untuk mengubah pengaturan ini nanti.

## <a name="connecting"></a>Menghubungkan dari Spck Editor

1. Di Spck Editor, buka **Proyek → Hubungkan ke CLI**.
2. Ketuk ikon QR dan pindai kode di terminal. Anda juga dapat memindainya dengan aplikasi Kamera ponsel.
3. Jika CLI meminta [PIN](./cli-config#connection-pin), masukkan PIN tersebut.

Tidak bisa memindai? Di dialog yang sama, masukkan **ID Klien** dan **Rahasia** yang ditampilkan di terminal, lalu ketuk **Hubungkan**.

Kode QR ditampilkan sampai ada editor yang terhubung untuk pertama kalinya. Setelah itu, `spck` membuka [dasbor](./cli#dashboard); tekan `c` untuk menampilkan kodenya lagi. Jika kodenya tidak muat, perbesar terminal.

## <a name="next-steps"></a>Langkah berikutnya

- [Referensi CLI](./cli): perintah, tombol dasbor, relay, Jalur Cepat, batasan, pemecahan masalah
- [Konfigurasi](./cli-config): pengaturan terminal, file, keamanan, dan PIN
- [Agen AI Coding (ACP)](./cli-acp): kendalikan Claude Code, Codex, atau Gemini CLI dari ponsel
- [Transfer File](./cli-file-transfer): salin file antara ponsel dan komputer
- [Menggunakan Tmux](./tmux): biarkan sesi tetap berjalan setelah Anda memutuskan koneksi
