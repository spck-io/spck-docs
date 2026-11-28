# <a name="tmux"></a>配合 Spck CLI 使用 Tmux

即使关闭了窗口或 SSH 连接断开，Tmux 也能让终端会话继续运行。您可以用它来：

- [在电脑和手机之间共享同一个会话](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile)，例如正在运行的 AI 代理。
- 在 SSH 断开后[让 CLI 在远程服务器上继续运行](#use-case-2-persistent-cli-on-a-remote-server)。

## <a name="installation"></a>安装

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

Tmux 需要 Linux。请以管理员身份在 PowerShell 中安装 [WSL](https://learn.microsoft.com/en-us/windows/wsl/install)，然后在 WSL 中安装 tmux：

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>在电脑和手机之间共享会话

1. 在电脑上启动一个命名会话，并在其中运行您的工具：

   ```bash
   tmux new -s code
   claude
   ```

2. 在手机上，用 Spck Editor 连接到 CLI，打开终端，然后连接到该会话：

   ```bash
   tmux attach -t code
   ```

两个屏幕会显示同一个实时会话，包括回滚内容。在电脑上运行 `tmux attach -t code` 即可重新接手。

> 如果想与 Claude Code、Codex 或 Gemini CLI 聊天，而不是盯着它的终端，请使用 [ACP](./cli-acp)。

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>让 CLI 在服务器上持续运行

通过 SSH 运行时，连接一断开 CLI 就会停止。请改为在 tmux 中启动它：

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

按 **Ctrl+B**，然后按 **D** 分离会话。现在可以关闭 SSH；CLI 会继续运行，Spck Editor 仍然可以连接。

以后要回到该会话：

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>另一种方式：作为 Linux 服务运行

要在开机时启动 CLI，并在崩溃时自动重启，请把它作为 systemd 服务运行。[Claude 技能](./claude-skill)可以帮您完成设置，您也可以手动操作：

1. 全局安装 CLI（`npm install -g spck`），然后在项目文件夹中运行一次 `spck`，完成登录并保存设置。
2. 创建 `/etc/systemd/system/spck-cli.service`。填入您的用户名、项目路径以及 `which spck` 的输出：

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

3. 启动服务，并检查它是否正在运行：

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Tmux 命令

| 命令 | 操作 |
| --- | --- |
| `tmux new -s name` | 启动命名会话 |
| `tmux attach -t name` | 连接到会话 |
| `tmux ls` | 列出会话 |
| `tmux kill-session -t name` | 结束会话 |
| Ctrl+B, D | 分离（会话继续运行） |
| Ctrl+B, C / N / P | 新建 / 下一个 / 上一个窗口 |
| Ctrl+B, [ | 滚动模式（按 Q 退出） |
