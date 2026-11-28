# <a name="cli-advanced-usage"></a>Penggunaan Lanjutan CLI

<a name="cli-commands"></a>Untuk semua perintah dan tombol dasbor, lihat [Referensi CLI](./cli#commands).

## <a name="advanced-usage"></a>Beberapa proyek

Jalankan satu CLI per proyek, masing-masing di terminalnya sendiri. Setiap CLI menyimpan konfigurasi dan koneksinya sendiri, dan masing-masing memakai satu [slot CLI](./cli#connection-limits) dari paket Anda.

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

Keduanya muncul di panel **Proyek** Spck Editor. Cara ini juga yang dipakai untuk [menyalin file antar-folder](./cli-file-transfer).

## <a name="custom-config"></a>File konfigurasi kustom

Simpan konfigurasi terpisah untuk setiap penyiapan dan pilih salah satunya dengan `-c`:

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

Misalnya, di server yang terhubung ke internet Anda mungkin ingin mematikan terminal dan mengaktifkan [verifikasi pengguna](./cli-config#user-authentication):

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>Mengurangi pemakaian CPU

Jika CLI memakai banyak CPU, biasanya karena terlalu banyak file yang dipantau. Tambahkan folder hasil generate ke `watchIgnorePatterns`:

```json
{
  "filesystem": {
    "watchIgnorePatterns": [
      "**/.git/**", "**/.spck-editor/**", "**/node_modules/**",
      "**/dist/**", "**/build/**", "**/.next/**", "**/coverage/**", "**/.cache/**"
    ]
  }
}
```

Anda juga dapat menurunkan `terminal.maxTerminals`.

## <a name="mobile-prompt"></a>Prompt shell pendek

Prompt yang panjang akan terpotong ke baris baru di layar ponsel. CLI sudah memakai [prompt ringkas](./cli-config#compact-prompt) (`folder $`) di Bash, Zsh, Fish, dan PowerShell. Untuk shell lain, atau prompt buatan Anda sendiri, atur sendiri:

| Shell | Tambahkan ini | Terapkan dengan |
| --- | --- | --- |
| Bash (`~/.bashrc`) | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh (`~/.zshrc`) | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell (`$PROFILE`) | `function prompt { "$ " }` | `. $PROFILE` |
| Command Prompt | `PROMPT $$` | Hanya untuk sesi saat ini. Agar permanen, tambahkan variabel lingkungan `PROMPT` dengan nilai `$$`. |

Jika Anda mengatur prompt sendiri, matikan prompt bawaan dengan `p` di dasbor.

## <a name="ai-coding-agents"></a>Agen AI dan sesi panjang

- [Agen AI Coding (ACP)](./cli-acp): jalankan Claude Code, Codex, atau Gemini CLI dari AI Chat Spck Editor.
- [Menggunakan Tmux](./tmux): biarkan CLI dan agen tetap berjalan setelah Anda memutuskan koneksi.
- [Claude Skill: Layanan Linux](./claude-skill): jalankan CLI secara otomatis saat komputer menyala.
