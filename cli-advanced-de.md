# <a name="cli-advanced-usage"></a>Erweiterte Nutzung der CLI

<a name="cli-commands"></a>Alle Befehle und Dashboard-Tasten finden Sie in der [CLI-Referenz](./cli#commands).

## <a name="advanced-usage"></a>Mehrere Projekte

Starten Sie eine CLI pro Projekt, jede in ihrem eigenen Terminal. Jede behält ihre eigene Konfiguration und Verbindung, und jede belegt einen der [CLI-Plätze](./cli#connection-limits) Ihres Tarifs.

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

Beide erscheinen im Bereich **Projekte** von Spck Editor. So [kopieren Sie auch Dateien zwischen Ordnern](./cli-file-transfer).

## <a name="custom-config"></a>Eigene Konfigurationsdateien

Halten Sie getrennte Konfigurationen für verschiedene Setups bereit und wählen Sie eine mit `-c` aus:

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

Auf einem aus dem Internet erreichbaren Server könnten Sie zum Beispiel Terminals ausschalten und die [Benutzerverifizierung](./cli-config#user-authentication) einschalten:

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>CPU-Last senken

Belastet die CLI die CPU stark, überwacht sie meist zu viele Dateien. Fügen Sie generierte Ordner zu `watchIgnorePatterns` hinzu:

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

Sie können auch `terminal.maxTerminals` verringern.

## <a name="mobile-prompt"></a>Kurzer Shell-Prompt

Lange Prompts brechen auf einem Smartphone-Bildschirm um. Die CLI verwendet in Bash, Zsh, Fish und PowerShell bereits einen [kompakten Prompt](./cli-config#compact-prompt) (`folder $`). Für andere Shells oder einen eigenen Prompt legen Sie ihn selbst fest:

| Shell | Ergänzen Sie | Anwenden mit |
| --- | --- | --- |
| Bash (`~/.bashrc`) | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh (`~/.zshrc`) | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell (`$PROFILE`) | `function prompt { "$ " }` | `. $PROFILE` |
| Eingabeaufforderung | `PROMPT $$` | Nur für die aktuelle Sitzung. Um ihn dauerhaft zu setzen, legen Sie eine Umgebungsvariable `PROMPT` mit dem Wert `$$` an. |

Wenn Sie einen eigenen Prompt festlegen, schalten Sie den integrierten mit `p` im Dashboard aus.

## <a name="ai-coding-agents"></a>KI-Agenten und lange Sitzungen

- [KI-Coding-Agenten (ACP)](./cli-acp): Claude Code, Codex oder Gemini CLI aus dem KI-Chat von Spck Editor ausführen.
- [Tmux verwenden](./tmux): die CLI und Agenten nach dem Trennen weiterlaufen lassen.
- [Claude Skill: Linux-Dienst](./claude-skill): die CLI beim Systemstart automatisch starten.
