# <a name="claude-skill"></a>Claude Skill: Spck CLI als Linux-Dienst ausführen

Dieser [Claude Code Skill](https://docs.claude.com/en/docs/claude-code/skills) richtet Spck CLI als `systemd`-Dienst ein, sodass sie beim Systemstart startet und nach einem Absturz neu startet. Bitten Sie Claude Code, „spck als Dienst auszuführen“, und es prüft Ihr System, schreibt die Unit-Datei mit Ihren echten Pfaden, installiert sie und bestätigt, dass der Dienst läuft.

Er erledigt dasselbe wie die [manuelle Einrichtung](./tmux#linux-service), dazu die Prüfungen, die man von Hand leicht übersieht.

## <a name="download"></a><a name="installation"></a>Installieren

Installieren Sie den Skill **auf dem Linux-Rechner, auf dem `spck` laufen soll**. Bei einem entfernten Server führen Sie Claude Code per SSH auf diesem Server aus.

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

Oder laden Sie <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> herunter und speichern Sie die Datei in diesem Ordner. Starten Sie dann Claude Code und führen Sie `/skills` aus, um zu prüfen, ob `spck-cli-service` aufgeführt ist. Falls nicht, starten Sie Claude Code neu.

Führen Sie `spck` vor der Nutzung des Skills einmal interaktiv aus, damit sich die CLI anmeldet.

## <a name="usage"></a>Verwenden

Fragen Sie in natürlicher Sprache, zum Beispiel:

- „Installiere spck als systemd-Dienst“
- „Lass die Spck CLI beim Systemstart starten“
- „Mein spck-cli.service startet ständig neu, kannst du das debuggen?“

Claude Code fragt vor jedem Befehl nach. Prüfen Sie die Befehle, besonders `sudo`-Befehle, die nach `/etc/systemd/system/` schreiben.

## <a name="what-the-skill-does"></a>Was er prüft

<a name="why-a-skill-instead-of-copy-paste"></a>

- Der Rechner läuft unter Linux mit `systemd`.
- `ExecStart` verwendet den absoluten Pfad zu `spck`. Der `PATH` einer Login-Shell steht systemd nicht zur Verfügung.
- Node ist nicht über `nvm` installiert, dessen Pfade sich mit jedem Node-Upgrade ändern und den Dienst lahmlegen.
- Sie haben sich angemeldet (`~/.spck-editor/.credentials.json` existiert). Ohne diese Datei beendet sich der Dienst stillschweigend.
- Der Benutzer des Dienstes besitzt den Projektordner. Andernfalls scheitert die CLI mit `EACCES` und startet in einer Schleife neu.
- Benutzerdienste auf Servern ohne Bildschirm haben `loginctl enable-linger`, damit sie ohne Login-Sitzung laufen.

Danach wählt er einen **Benutzerdienst** (`~/.config/systemd/user/spck-cli.service`, ohne `sudo`) oder einen **Systemdienst** (`/etc/systemd/system/spck-cli.service`), aktiviert ihn und prüft anhand der Logs, ob die CLI das Relay erreicht hat. Funktioniert der Dienst später nicht mehr, hilft der Skill Claude Code bei der Diagnose, statt die Datei einfach neu zu schreiben.

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>Deinstallieren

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
