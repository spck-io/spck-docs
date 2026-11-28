# <a name="ai-coding-agents-acp"></a>Agen AI Coding di Ponsel (ACP)

Jalankan **Claude Code**, **OpenAI Codex**, atau **Gemini CLI** di komputer Anda dan kendalikan dari **AI Chat** Spck Editor di ponsel. Agen bekerja pada file asli Anda dengan langganan AI Anda sendiri. Spck CLI meneruskan pesannya menggunakan [Agent Client Protocol (ACP)](https://agentclientprotocol.com/) yang terbuka.

![Mengendalikan Claude Code dari ponsel melalui AI Chat Spck Editor](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>Penyiapan

1. **Instal dan jalankan [Spck CLI](./cli-start)** di folder proyek Anda (versi 0.8.0 atau lebih baru).
2. **Login ke agen** di komputer dan akun pengguna yang sama yang menjalankan CLI:

   | Agen | Instalasi | Login |
   | --- | --- | --- |
   | Claude Code | Disertakan dengan Spck CLI | `claude` |
   | OpenAI Codex | Disertakan dengan Spck CLI | `codex login` |
   | Gemini CLI | [Instal `gemini`](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. **Hubungkan Spck Editor** ke CLI, buka **AI Chat**, lalu pilih agen di pengalih.

Dasbor menampilkan daftar agen yang ditemukan. Tekan `l` untuk melihat detail jika ada yang tidak muncul.

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

Setiap agen menyimpan login-nya sendiri di komputer Anda. Spck Editor tidak pernah melihat kredensial tersebut. Jika Anda pindah ke komputer lain, login lagi di sana.

## <a name="acp-billing"></a>Tagihan dan batasan

Pemakaian agen ditagih oleh penyedia AI Anda (Anthropic, OpenAI, atau Google), bukan oleh Spck. Spck tidak mengenakan biaya tambahan dan tidak memakai jatah AI Spck Anda untuk obrolan ACP.

> **Claude Code:** saat Claude Code dikendalikan oleh alat pihak ketiga seperti Spck Editor, Anthropic menghitungnya pada **batas penggunaan terpisah** dari sesi `claude` interaktif Anda. Salah satunya bisa habis sementara yang lain masih tersisa. Periksa `/usage` di `claude`, [Anthropic Console](https://platform.claude.com/usage), dan [biaya Claude Code](https://code.claude.com/docs/en/costs).

- **Codex:** memakai login ChatGPT atau API key OpenAI Anda, dengan batasan yang sama seperti saat Anda menjalankan `codex` sendiri.
- **Gemini CLI:** memakai akun Google atau API key Gemini Anda. Lihat [batas penggunaan Gemini](https://ai.google.dev/gemini-api/docs/rate-limits).

**Paket Spck:** akun gratis (waktu CLI 30 menit sehari) sudah cukup, baik di aplikasi lengkap maupun di Lite. Lihat [Paket](./plans#feature-access).

## <a name="acp-vs-server-routed"></a>Agen lokal vs. AI Chat cloud

| | AI Chat cloud (tanpa CLI) | Agen lokal (ACP) |
| --- | --- | --- |
| Berjalan di | Server Spck | Komputer Anda |
| File | Proyek di editor | File asli di bawah root CLI |
| Dibayar dengan | Jatah AI paket Spck Anda | Akun penyedia AI Anda |
| Perlu CLI berjalan | Tidak | Ya |
| Permintaan izin di ponsel | Jika diperlukan | Ya |

Keduanya membaca file `AGENTS.md` di root proyek, jadi Anda dapat memberi instruksi tetap untuk obrolan. Agen lokal membacanya sendiri; obrolan cloud menambahkannya ke setiap prompt (hingga 20.000 karakter).

Anda dapat beralih di antara keduanya kapan saja di AI Chat.

## <a name="acp-configuration"></a>Mematikan ACP

ACP aktif secara default. Agar Spck Editor tidak menjalankan agen di sebuah komputer, tekan `a` di dasbor atau atur:

```json
{ "acp": { "enabled": false } }
```

Agen dideteksi setiap kali CLI dijalankan. Gemini CLI hanya muncul jika `gemini` sudah terinstal.

## <a name="acp-tmux"></a>Sesi yang berjalan lama

Jika koneksi terputus, agen tetap berjalan dan obrolan akan menyusul saat Anda terhubung kembali. Namun, menutup terminal CLI akan menghentikan semuanya. Untuk pekerjaan panjang, jalankan CLI di [tmux](./tmux), atau jalankan sebagai [layanan Linux](./claude-skill).

## <a name="acp-faq"></a>Tanya jawab

**Bisakah saya memakai Claude Code di ponsel?** Bisa. Login dengan `claude` di komputer Anda, jalankan `spck`, hubungkan dari Spck Editor, lalu pilih Claude Code di AI Chat.

**Bisakah agen dijalankan di server, bukan di laptop saya?** Bisa. Komputer Linux atau macOS mana pun yang menjalankan Spck CLI dapat dipakai.

**Apakah ini berfungsi dengan Lite?** Ya. Di Lite, AI Chat hanya memakai agen lokal. Biarkan [verifikasi pengguna](./cli-config#user-authentication) mati; Lite tidak dapat terhubung jika fitur itu aktif.

## <a name="acp-troubleshooting"></a>Pemecahan masalah

| Masalah | Solusi |
| --- | --- |
| Agen tidak muncul di AI Chat | Instal agennya (khusus Gemini), login ke agen tersebut, dan pastikan ACP aktif (`a` di dasbor). Mulai ulang CLI. |
| "ACP agent requires authentication" | Jalankan login agen di komputer CLI: `claude`, `codex login`, atau `gemini`. |
| Sesi tidak mau dimulai | Sama seperti di atas. Lalu periksa log di `.spck-editor/logs/`. |
| Error batas penggunaan | Pesannya berasal dari penyedia AI Anda. Periksa halaman pemakaiannya. Untuk Claude Code, ingat adanya [batas terpisah](#acp-billing). |
| CLI crash saat obrolan | Jalankan `tail -f .spck-editor/logs/spck-*.log` sambil memunculkan ulang masalahnya, lalu kirim output-nya ke [support@spck.io](mailto:support@spck.io). |
| Agen mengedit file di luar proyek | Agen dibatasi pada folder root CLI. Mohon laporkan hal ini, dan persempit akses dengan `spck --root`. |
