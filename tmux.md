# <a name="tmux"></a>Using Tmux with Spck CLI

Tmux keeps terminal sessions running after you close the window or lose your SSH connection. Use it to:

- [Share one session between your computer and phone](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile), such as a running AI agent.
- [Keep the CLI running on a remote server](#use-case-2-persistent-cli-on-a-remote-server) after SSH disconnects.

## <a name="installation"></a>Install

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

Tmux needs Linux. Install [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) from PowerShell as Administrator, then install tmux inside it:

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>Share a session between computer and phone

1. On your computer, start a named session and run your tool in it:

   ```bash
   tmux new -s code
   claude
   ```

2. On your phone, connect Spck Editor to the CLI, open a terminal, and attach:

   ```bash
   tmux attach -t code
   ```

Both screens show the same live session, including scrollback. Run `tmux attach -t code` on your computer to pick it up again.

> To chat with Claude Code, Codex, or Gemini CLI instead of watching its terminal, use [ACP](./cli-acp).

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>Keep the CLI running on a server

Over SSH, the CLI stops when the connection ends. Start it inside tmux instead:

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

Press **Ctrl+B**, then **D** to detach. You can now close SSH; the CLI keeps running and Spck Editor can still connect.

To get back to it later:

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>Alternative: run as a Linux service

To start the CLI on boot and restart it if it crashes, run it as a systemd service. The [Claude Skill](./claude-skill) can set this up for you, or do it by hand:

1. Install the CLI globally (`npm install -g spck`), then run `spck` once in the project folder so it signs in and saves your settings.
2. Create `/etc/systemd/system/spck-cli.service`. Use your user name, your project path, and the output of `which spck`:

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

3. Start it, and check that it's running:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Tmux commands

| Command | Action |
| --- | --- |
| `tmux new -s name` | Start a named session |
| `tmux attach -t name` | Attach to a session |
| `tmux ls` | List sessions |
| `tmux kill-session -t name` | End a session |
| Ctrl+B, D | Detach (session keeps running) |
| Ctrl+B, C / N / P | New / next / previous window |
| Ctrl+B, [ | Scroll mode (Q to exit) |
