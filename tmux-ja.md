# <a name="tmux"></a>Spck CLI で Tmux を使う

Tmux を使うと、ウィンドウを閉じたり SSH 接続が切れたりした後も、ターミナルのセッションが動き続けます。次のような用途に使えます。

- 実行中の AI エージェントなど、[1 つのセッションをコンピューターとスマートフォンで共有する](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile)。
- SSH が切断された後も、[リモートサーバーで CLI を動かし続ける](#use-case-2-persistent-cli-on-a-remote-server)。

## <a name="installation"></a>インストール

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

Tmux には Linux が必要です。管理者として開いた PowerShell から [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) をインストールし、その中に tmux をインストールします。

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>コンピューターとスマートフォンでセッションを共有する

1. コンピューターで名前付きのセッションを開始し、その中でツールを実行します。

   ```bash
   tmux new -s code
   claude
   ```

2. スマートフォンで Spck Editor を CLI に接続し、ターミナルを開いてアタッチします。

   ```bash
   tmux attach -t code
   ```

どちらの画面にも、スクロールバックを含めて同じセッションがリアルタイムに表示されます。コンピューターで再び作業を続けるには、`tmux attach -t code` を実行します。

> ターミナルを眺める代わりに、Claude Code、Codex、Gemini CLI とチャットしたい場合は、[ACP](./cli-acp) を使ってください。

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>サーバーで CLI を動かし続ける

SSH 経由で実行した CLI は、接続が切れると停止します。代わりに tmux の中で起動してください。

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

**Ctrl+B** を押してから **D** を押すと、デタッチします。これで SSH を閉じても CLI は動き続け、Spck Editor から引き続き接続できます。

後で戻るには：

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>別の方法：Linux サービスとして実行する

起動時に CLI を開始し、クラッシュしたら再起動させるには、systemd サービスとして実行します。[Claude スキル](./claude-skill)で自動的に設定することも、手動で設定することもできます。

1. CLI をグローバルにインストールし（`npm install -g spck`）、プロジェクトのフォルダーで `spck` を一度実行して、サインインと設定の保存を済ませます。
2. `/etc/systemd/system/spck-cli.service` を作成します。ユーザー名、プロジェクトのパス、`which spck` の出力は、自分の環境に合わせてください。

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

3. サービスを開始し、動いていることを確認します。

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Tmux のコマンド

| コマンド | 操作 |
| --- | --- |
| `tmux new -s name` | 名前付きのセッションを開始する |
| `tmux attach -t name` | セッションにアタッチする |
| `tmux ls` | セッションを一覧表示する |
| `tmux kill-session -t name` | セッションを終了する |
| Ctrl+B, D | デタッチする（セッションは動き続ける） |
| Ctrl+B, C / N / P | 新しい / 次の / 前のウィンドウ |
| Ctrl+B, [ | スクロールモード（Q で終了） |
