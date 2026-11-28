# <a name="cli-configuration"></a>Konfigurasi CLI

<a name="configuration"></a>

Pengaturan setiap proyek disimpan di `.spck-editor/config/spck-cli.config.json`. Folder `config` itu adalah tautan ke `~/.spck-editor/projects/<project-id>/`, sehingga rahasia tetap berada di luar proyek Anda.

Sebagian besar sakelar juga dapat diubah dari [dasbor](./cli#dashboard) tanpa mengedit file.

## <a name="default-config"></a>Konfigurasi default

```json
{
  "version": 1,
  "root": "/path/to/your/project",
  "name": "My Project",
  "terminal": {
    "enabled": true,
    "compactPrompt": true,
    "maxBufferedLines": 5000,
    "maxTerminals": 10
  },
  "security": {
    "userAuthenticationEnabled": false,
    "requirePin": false
  },
  "filesystem": {
    "maxFileSize": "10MB",
    "watchIgnorePatterns": [
      "**/.git/**",
      "**/.spck-editor/**",
      "**/node_modules/**",
      "**/*.log",
      "**/.DS_Store",
      "**/dist/**",
      "**/build/**"
    ]
  },
  "browserProxy": { "enabled": true },
  "acp": { "enabled": true }
}
```

Opsi yang tidak ada di file memakai nilai default-nya.

## <a name="options"></a>Opsi

### <a name="terminal"></a>Terminal

| Opsi | Default | Deskripsi |
| --- | --- | --- |
| `terminal.enabled` | `true` | Mengizinkan terminal. Tombol: `t`. |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | Prompt pendek di Bash, Zsh, Fish, dan PowerShell: `folder $`, atau `folder #` sebagai root. File konfigurasi shell Anda tidak diubah. Berlaku untuk terminal baru. Tombol: `p`. |
| `terminal.maxBufferedLines` | `5000` | Riwayat gulir yang disimpan per terminal. |
| `terminal.maxTerminals` | `10` | Jumlah terminal yang terbuka sekaligus. |

### <a name="files"></a>File

| Opsi | Default | Deskripsi |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | Ukuran file terbesar yang dapat dibaca atau ditulis editor, misalnya `"50MB"`. |
| `filesystem.watchIgnorePatterns` | Folder build dan dependensi | Path yang tidak dipantau perubahannya. Tambahkan lebih banyak untuk mengurangi pemakaian CPU. |
| `filesystem.followLinksOutsideRoot` | `false` | Mengizinkan symlink dan junction yang mengarah ke luar folder root. |

### <a name="features"></a>Fitur

| Opsi | Default | Deskripsi |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | Mengizinkan editor mempratinjau server yang berjalan di komputer ini. Tombol: `b`. |
| <a name="acp-settings"></a>`acp.enabled` | `true` | Mengizinkan editor menjalankan [agen AI](./cli-acp) lokal di komputer ini. Agen dapat menjalankan perintah dan mengedit file. Tombol: `a`. |
| `languageServer.enabled` | `true` | Server bahasa TypeScript dan Python jarak jauh. Tombol: `s`, atau `--no-language-server`. Mulai ulang untuk menerapkan. |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | Mengizinkan koneksi langsung [Jalur Cepat](./cli#fast-lane). Matikan di jaringan yang memblokir lalu lintas peer-to-peer. Tombol: `f`. Mulai ulang untuk menerapkan. |

### <a name="security-options"></a>Keamanan

| Opsi | Default | Deskripsi |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | Meminta PIN saat editor terhubung. Tombol: `i`. |
| `security.userAuthenticationEnabled` | `false` | Juga memverifikasi akun Spck milik editor. Tidak didukung oleh Lite. Tombol: `u`. Lihat [di bawah](#user-authentication). |

## <a name="pin"></a>PIN koneksi

Tekan `i` di dasbor, lalu masukkan dan konfirmasi PIN 4–6 digit. Editor kemudian menampilkan papan angka sebelum dapat mengakses file, Git, terminal, pratinjau, atau agen.

- PIN tidak disimpan di ponsel dan tidak dimasukkan ke kode QR. Konfigurasi hanya menyimpan hash dengan salt.
- Lima kali salah akan mengunci input selama 60 detik, di semua perangkat.
- PIN berlaku untuk koneksi baru dan koneksi ulang. Editor yang sudah terhubung tetap terhubung.
- Tekan `i` lagi untuk mematikannya. Menyalakannya kembali akan meminta PIN baru.

## <a name="security"></a>Keamanan

- **Terenkripsi:** lalu lintas relay memakai TLS (WSS/HTTPS). [Jalur Cepat](./cli#fast-lane) memakai enkripsi WebRTC (DTLS).
- **Ditandatangani:** setiap permintaan ditandatangani dengan rahasia yang dibuat di komputer Anda. Rahasia ini tidak pernah dikirim lewat internet. Jangan memindai kode QR dengan aplikasi pihak ketiga.

**Praktik yang baik:**

1. Simpan `.spck-editor/` di `.gitignore`. Penyiapan menawarkan untuk menambahkannya.
2. Sajikan hanya folder yang Anda perlukan: `spck --root /path/to/project`, bukan folder home Anda.
3. Matikan yang tidak Anda pakai: `terminal`, `browserProxy`, atau `acp`.
4. Di komputer bersama, jalankan `spck --logout` setelah selesai.

## <a name="user-authentication"></a>Verifikasi pengguna

Permintaan selalu ditandatangani. Verifikasi pengguna menambahkan pemeriksaan kedua: editor harus membuktikan bahwa ia login ke akun Spck Anda.

| | Mati (default) | Aktif |
| --- | --- | --- |
| Perlindungan | Permintaan bertanda tangan | Permintaan bertanda tangan + pemeriksaan akun |
| Koneksi pertama | Cepat | 2–20 detik lebih lambat |
| Spck Editor Lite | Berfungsi | **Tidak dapat terhubung** |
| Perlu internet untuk memperbarui token | Tidak | Ya |

Aktifkan jika CLI berjalan di server yang terhubung ke internet dan Anda tidak memakai Lite:

```json
{ "security": { "userAuthenticationEnabled": true } }
```

