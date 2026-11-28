# <a name="tmux"></a>搭配 Spck CLI 使用 Tmux

Tmux 可以在您關閉視窗或 SSH 連線中斷後，讓終端機工作階段繼續執行。您可以用它來：

- [在電腦和手機之間共用同一個工作階段](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile)，例如正在執行的 AI 代理。
- [在遠端伺服器上讓 CLI 持續執行](#use-case-2-persistent-cli-on-a-remote-server)，即使 SSH 已中斷。

## <a name="installation"></a>安裝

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

Tmux 需要 Linux。請以系統管理員身分在 PowerShell 中安裝 [WSL](https://learn.microsoft.com/en-us/windows/wsl/install)，再於其中安裝 tmux：

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>在電腦和手機之間共用工作階段

1. 在電腦上啟動一個具名的工作階段，並在其中執行您的工具：

   ```bash
   tmux new -s code
   claude
   ```

2. 在手機上將 Spck Editor 連接到 CLI，開啟終端機，然後附加到該工作階段：

   ```bash
   tmux attach -t code
   ```

兩個螢幕會顯示同一個即時工作階段，包括捲動記錄。在電腦上執行 `tmux attach -t code` 即可重新接手。

> 若想與 Claude Code、Codex 或 Gemini CLI 對話，而不是看著它的終端機，請使用 [ACP](./cli-acp)。

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>讓 CLI 在伺服器上持續執行

透過 SSH 執行時，連線結束 CLI 就會停止。請改為在 tmux 中啟動它：

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

按 **Ctrl+B**，再按 **D** 即可分離。現在您可以關閉 SSH；CLI 會繼續執行，Spck Editor 仍可連線。

之後若要回到該工作階段：

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>替代方案：作為 Linux 服務執行

若要在開機時啟動 CLI，並在當機時自動重新啟動，請將它作為 systemd 服務執行。[Claude Skill](./claude-skill) 可以替您完成設定，您也可以手動設定：

1. 全域安裝 CLI（`npm install -g spck`），然後在專案資料夾中執行一次 `spck`，讓它登入並儲存您的設定。
2. 建立 `/etc/systemd/system/spck-cli.service`。請填入您的使用者名稱、專案路徑，以及 `which spck` 的輸出：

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

3. 啟動服務，並確認它正在執行：

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Tmux 指令

| 指令 | 動作 |
| --- | --- |
| `tmux new -s name` | 啟動具名的工作階段 |
| `tmux attach -t name` | 附加到工作階段 |
| `tmux ls` | 列出工作階段 |
| `tmux kill-session -t name` | 結束工作階段 |
| Ctrl+B, D | 分離（工作階段繼續執行） |
| Ctrl+B, C / N / P | 新增 / 下一個 / 上一個視窗 |
| Ctrl+B, [ | 捲動模式（按 Q 離開） |
