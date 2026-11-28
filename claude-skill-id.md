# <a name="claude-skill"></a>Claude Skill: Menjalankan Spck CLI sebagai Layanan Linux

[Skill Claude Code](https://docs.claude.com/en/docs/claude-code/skills) ini menyiapkan Spck CLI sebagai layanan `systemd`, sehingga CLI berjalan saat komputer menyala dan dimulai ulang jika crash. Minta Claude Code untuk "jalankan spck sebagai layanan", lalu ia memeriksa sistem Anda, menulis file unit dengan path Anda yang sebenarnya, memasangnya, dan memastikan layanan berjalan.

Skill ini melakukan pekerjaan yang sama dengan [penyiapan manual](./tmux#linux-service), ditambah pemeriksaan yang mudah terlewat jika dikerjakan sendiri.

## <a name="download"></a><a name="installation"></a>Instalasi

Instal skill ini **di mesin Linux yang akan menjalankan `spck`**. Untuk server jarak jauh, jalankan Claude Code di server tersebut melalui SSH.

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

Atau unduh <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> dan simpan di folder tersebut. Lalu jalankan Claude Code dan ketik `/skills` untuk memastikan `spck-cli-service` ada di daftar. Jika tidak ada, mulai ulang Claude Code.

Sebelum memakai skill ini, jalankan `spck` sekali secara interaktif agar CLI login.

## <a name="usage"></a>Menggunakannya

Minta dengan bahasa sehari-hari, misalnya:

- "Pasang spck sebagai layanan systemd"
- "Buat Spck CLI berjalan otomatis saat komputer menyala"
- "spck-cli.service saya terus restart, bisa bantu debug?"

Claude Code meminta izin sebelum setiap perintah. Periksa perintahnya, terutama perintah `sudo` yang menulis ke `/etc/systemd/system/`.

## <a name="what-the-skill-does"></a>Yang diperiksa

<a name="why-a-skill-instead-of-copy-paste"></a>

- Mesin menjalankan Linux dengan `systemd`.
- `ExecStart` memakai path absolut ke `spck`. `PATH` dari login shell tidak tersedia bagi systemd.
- Node tidak diinstal melalui `nvm`, yang path-nya berubah setiap kali Node di-upgrade sehingga merusak layanan.
- Anda sudah login (`~/.spck-editor/.credentials.json` ada). Tanpa itu, layanan berhenti tanpa pesan.
- Pengguna layanan memiliki folder proyek. Jika tidak, CLI gagal dengan `EACCES` dan terus restart.
- Layanan pengguna di server tanpa layar (headless) memakai `loginctl enable-linger`, sehingga tetap berjalan tanpa sesi login.

Setelah itu skill memilih **layanan pengguna** (`~/.config/systemd/user/spck-cli.service`, tanpa `sudo`) atau **layanan sistem** (`/etc/systemd/system/spck-cli.service`), mengaktifkannya, dan memeriksa log untuk memastikan CLI berhasil terhubung ke relay. Jika layanan rusak di kemudian hari, skill membantu Claude Code mendiagnosisnya alih-alih sekadar menulis ulang file.

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>Menghapus instalasi

```bash
# User service
systemctl --user disable --now spck-cli
rm ~/.config/systemd/user/spck-cli.service
systemctl --user daemon-reload

# System service
sudo systemctl disable --now spck-cli
sudo rm /etc/systemd/system/spck-cli.service
sudo systemctl daemon-reload

# The skill itself
rm -rf ~/.claude/skills/spck-cli-service
```
