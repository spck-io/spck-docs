# <a name="tmux"></a>Tmux mit Spck CLI verwenden

Tmux hält Terminalsitzungen am Laufen, auch wenn Sie das Fenster schließen oder Ihre SSH-Verbindung abbricht. Nutzen Sie es, um:

- [eine Sitzung zwischen Computer und Smartphone zu teilen](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile), etwa einen laufenden KI-Agenten.
- [die CLI auf einem entfernten Server weiterlaufen zu lassen](#use-case-2-persistent-cli-on-a-remote-server), wenn SSH die Verbindung trennt.

## <a name="installation"></a>Installieren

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

Tmux braucht Linux. Installieren Sie [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) über PowerShell als Administrator und installieren Sie tmux dann darin:

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>Eine Sitzung zwischen Computer und Smartphone teilen

1. Starten Sie auf Ihrem Computer eine benannte Sitzung und führen Sie Ihr Werkzeug darin aus:

   ```bash
   tmux new -s code
   claude
   ```

2. Verbinden Sie auf Ihrem Smartphone Spck Editor mit der CLI, öffnen Sie ein Terminal und hängen Sie sich an die Sitzung an:

   ```bash
   tmux attach -t code
   ```

Beide Bildschirme zeigen dieselbe Live-Sitzung, einschließlich Scrollback. Führen Sie `tmux attach -t code` auf Ihrem Computer aus, um dort weiterzumachen.

> Um mit Claude Code, Codex oder Gemini CLI zu chatten, statt nur das Terminal zu verfolgen, verwenden Sie [ACP](./cli-acp).

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>Die CLI auf einem Server weiterlaufen lassen

Über SSH stoppt die CLI, sobald die Verbindung endet. Starten Sie sie stattdessen in tmux:

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

Drücken Sie **Ctrl+B** und dann **D**, um sich von der Sitzung zu trennen (Detach). Jetzt können Sie SSH schließen; die CLI läuft weiter, und Spck Editor kann sich weiterhin verbinden.

Um später zurückzukehren:

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>Alternative: als Linux-Dienst ausführen

Damit die CLI beim Systemstart startet und nach einem Absturz neu startet, führen Sie sie als systemd-Dienst aus. Der [Claude Skill](./claude-skill) kann das für Sie einrichten, oder Sie erledigen es von Hand:

1. Installieren Sie die CLI global (`npm install -g spck`) und führen Sie `spck` dann einmal im Projektordner aus, damit sie sich anmeldet und Ihre Einstellungen speichert.
2. Erstellen Sie `/etc/systemd/system/spck-cli.service`. Verwenden Sie Ihren Benutzernamen, Ihren Projektpfad und die Ausgabe von `which spck`:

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

3. Starten Sie den Dienst und prüfen Sie, ob er läuft:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Tmux-Befehle

| Befehl | Aktion |
| --- | --- |
| `tmux new -s name` | Eine benannte Sitzung starten |
| `tmux attach -t name` | An eine Sitzung anhängen |
| `tmux ls` | Sitzungen auflisten |
| `tmux kill-session -t name` | Eine Sitzung beenden |
| Ctrl+B, D | Trennen (die Sitzung läuft weiter) |
| Ctrl+B, C / N / P | Neues / nächstes / vorheriges Fenster |
| Ctrl+B, [ | Scrollmodus (Q zum Beenden) |
