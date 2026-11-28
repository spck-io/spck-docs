# <a name="tmux"></a>Menggunakan Tmux dengan Spck CLI

Tmux membuat sesi terminal tetap berjalan setelah Anda menutup jendela atau koneksi SSH terputus. Gunakan untuk:

- [Berbagi satu sesi antara komputer dan ponsel](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile), misalnya agen AI yang sedang berjalan.
- [Menjaga CLI tetap berjalan di server jarak jauh](#use-case-2-persistent-cli-on-a-remote-server) setelah SSH terputus.

## <a name="installation"></a>Instalasi

<div class="ptabs">
  <div class="ptabs-nav">
    <button type="button" class="ptabs-btn" data-tab="mac">macOS</button>
    <button type="button" class="ptabs-btn" data-tab="linux">Linux</button>
    <button type="button" class="ptabs-btn" data-tab="windows">Windows (WSL)</button>
  </div>
  <div class="ptabs-body">
    <div class="ptabs-pane" data-tab="mac">

```bash
brew install tmux
```

</div>
    <div class="ptabs-pane" data-tab="linux">

```bash
sudo apt-get install tmux   # Ubuntu / Debian
sudo dnf install tmux       # Fedora / RHEL
sudo pacman -S tmux         # Arch
```

</div>
    <div class="ptabs-pane" data-tab="windows">

Tmux memerlukan Linux. Instal [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) dari PowerShell sebagai Administrator, lalu instal tmux di dalamnya:

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>Berbagi sesi antara komputer dan ponsel

1. Di komputer, mulai sesi bernama dan jalankan alat Anda di dalamnya:

   ```bash
   tmux new -s code
   claude
   ```

2. Di ponsel, hubungkan Spck Editor ke CLI, buka terminal, lalu attach:

   ```bash
   tmux attach -t code
   ```

Kedua layar menampilkan sesi langsung yang sama, termasuk riwayat gulirnya. Jalankan `tmux attach -t code` di komputer untuk melanjutkannya lagi.

> Untuk mengobrol dengan Claude Code, Codex, atau Gemini CLI alih-alih menonton terminalnya, gunakan [ACP](./cli-acp).

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>Menjaga CLI tetap berjalan di server

Melalui SSH, CLI berhenti saat koneksi berakhir. Sebagai gantinya, jalankan CLI di dalam tmux:

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

Tekan **Ctrl+B**, lalu **D** untuk detach. Sekarang Anda dapat menutup SSH; CLI tetap berjalan dan Spck Editor masih dapat terhubung.

Untuk kembali ke sesi itu nanti:

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>Alternatif: jalankan sebagai layanan Linux

Agar CLI berjalan saat komputer menyala dan dimulai ulang jika crash, jalankan sebagai layanan systemd. [Claude Skill](./claude-skill) dapat menyiapkannya untuk Anda, atau lakukan secara manual:

1. Instal CLI secara global (`npm install -g spck`), lalu jalankan `spck` sekali di folder proyek agar CLI login dan menyimpan pengaturan Anda.
2. Buat `/etc/systemd/system/spck-cli.service`. Gunakan nama pengguna Anda, path proyek Anda, dan output dari `which spck`:

   ```ini
   [Unit]
   Description=Spck CLI
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=simple
   User=your-username
   WorkingDirectory=/path/to/your/project
   ExecStart=/usr/local/bin/spck
   Restart=on-failure
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

3. Jalankan layanannya, lalu pastikan layanan itu berjalan:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Perintah tmux

| Perintah | Tindakan |
| --- | --- |
| `tmux new -s name` | Memulai sesi bernama |
| `tmux attach -t name` | Attach ke sesi |
| `tmux ls` | Menampilkan daftar sesi |
| `tmux kill-session -t name` | Mengakhiri sesi |
| Ctrl+B, D | Detach (sesi tetap berjalan) |
| Ctrl+B, C / N / P | Jendela baru / berikutnya / sebelumnya |
| Ctrl+B, [ | Mode gulir (Q untuk keluar) |
