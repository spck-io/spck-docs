# <a name="cli-configuration"></a>CLI-Konfiguration

<a name="configuration"></a>

Die Einstellungen jedes Projekts liegen in `.spck-editor/config/spck-cli.config.json`. Der Ordner `config` ist ein Link auf `~/.spck-editor/projects/<project-id>/`, damit Geheimnisse außerhalb Ihres Projekts bleiben.

Die meisten Schalter können Sie auch im [Dashboard](./cli#dashboard) umlegen, ohne die Datei zu bearbeiten.

## <a name="default-config"></a>Standardkonfiguration

```json
{
  "version": 1,
  "root": "/path/to/your/project",
  "name": "My Project",
  "terminal": {
    "enabled": true,
    "compactPrompt": true,
    "maxBufferedLines": 5000,
    "maxTerminals": 10
  },
  "security": {
    "userAuthenticationEnabled": false,
    "requirePin": false
  },
  "filesystem": {
    "maxFileSize": "10MB",
    "watchIgnorePatterns": [
      "**/.git/**",
      "**/.spck-editor/**",
      "**/node_modules/**",
      "**/*.log",
      "**/.DS_Store",
      "**/dist/**",
      "**/build/**"
    ]
  },
  "browserProxy": { "enabled": true },
  "acp": { "enabled": true }
}
```

Optionen, die in der Datei fehlen, verwenden ihre Standardwerte.

## <a name="options"></a>Optionen

### <a name="terminal"></a>Terminal

| Option | Standard | Beschreibung |
| --- | --- | --- |
| `terminal.enabled` | `true` | Terminals erlauben. Taste: `t`. |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | Kurzer Prompt in Bash, Zsh, Fish und PowerShell: `folder $`, oder `folder #` als root. Ihre Shell-Konfigurationsdateien werden nicht verändert. Gilt für neue Terminals. Taste: `p`. |
| `terminal.maxBufferedLines` | `5000` | Pro Terminal vorgehaltener Scrollback. |
| `terminal.maxTerminals` | `10` | Gleichzeitig geöffnete Terminals. |

### <a name="files"></a>Dateien

| Option | Standard | Beschreibung |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | Größte Datei, die der Editor lesen oder schreiben kann, etwa `"50MB"`. |
| `filesystem.watchIgnorePatterns` | Build- und Abhängigkeitsordner | Pfade, die nicht auf Änderungen überwacht werden. Fügen Sie weitere hinzu, um die CPU-Last zu senken. |
| `filesystem.followLinksOutsideRoot` | `false` | Symlinks und Junctions erlauben, die aus dem Stammordner herausführen. |

### <a name="features"></a>Funktionen

| Option | Standard | Beschreibung |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | Erlaubt dem Editor die Vorschau von Servern, die auf diesem Computer laufen. Taste: `b`. |
| <a name="acp-settings"></a>`acp.enabled` | `true` | Erlaubt dem Editor, einen lokalen [KI-Agenten](./cli-acp) auf diesem Computer auszuführen. Der Agent kann Befehle ausführen und Dateien bearbeiten. Taste: `a`. |
| `languageServer.enabled` | `true` | Remote-Sprachserver für TypeScript und Python. Taste: `s`, oder `--no-language-server`. Erfordert einen Neustart. |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | Erlaubt direkte Verbindungen über die [Schnellspur](./cli#fast-lane). Schalten Sie sie in Netzwerken aus, die Peer-to-Peer-Verkehr blockieren. Taste: `f`. Erfordert einen Neustart. |

### <a name="security-options"></a>Sicherheit

| Option | Standard | Beschreibung |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | Fragt nach einer PIN, wenn sich ein Editor verbindet. Taste: `i`. |
| `security.userAuthenticationEnabled` | `false` | Prüft zusätzlich das Spck-Konto des Editors. Von Lite nicht unterstützt. Taste: `u`. Siehe [unten](#user-authentication). |

## <a name="pin"></a>Verbindungs-PIN

Drücken Sie `i` im Dashboard, geben Sie dann eine 4–6-stellige PIN ein und bestätigen Sie sie. Editoren zeigen danach ein Tastenfeld an, bevor sie auf Dateien, Git, Terminals, Vorschau oder Agenten zugreifen können.

- Die PIN wird weder auf dem Smartphone gespeichert noch in den QR-Code aufgenommen. Die Konfiguration speichert nur einen gesalzenen Hash.
- Fünf falsche Versuche sperren die Eingabe für 60 Sekunden, auf allen Geräten.
- Sie gilt für neue Verbindungen und Wiederverbindungen. Bereits verbundene Editoren bleiben verbunden.
- Drücken Sie erneut `i`, um sie auszuschalten. Beim Wiedereinschalten wird eine neue PIN abgefragt.

## <a name="security"></a>Sicherheit

- **Verschlüsselt:** Der Relay-Verkehr verwendet TLS (WSS/HTTPS). Die [Schnellspur](./cli#fast-lane) verwendet WebRTC-Verschlüsselung (DTLS).
- **Signiert:** Jede Anfrage wird mit einem Geheimnis signiert, das auf Ihrem Computer erzeugt wird. Das Geheimnis wird nie über das Internet gesendet. Scannen Sie den QR-Code nicht mit Apps von Drittanbietern.

**Bewährte Vorgehensweisen:**

1. Behalten Sie `.spck-editor/` in der `.gitignore`. Die Einrichtung bietet an, es hinzuzufügen.
2. Stellen Sie nur den Ordner bereit, den Sie brauchen: `spck --root /path/to/project`, nicht Ihren Home-Ordner.
3. Schalten Sie ab, was Sie nicht nutzen: `terminal`, `browserProxy` oder `acp`.
4. Führen Sie auf gemeinsam genutzten Rechnern `spck --logout` aus, wenn Sie fertig sind.

## <a name="user-authentication"></a>Benutzerverifizierung

Anfragen werden immer signiert. Die Benutzerverifizierung ergänzt eine zweite Prüfung: Der Editor muss nachweisen, dass er bei Ihrem Spck-Konto angemeldet ist.

| | Aus (Standard) | An |
| --- | --- | --- |
| Schutz | Signierte Anfragen | Signierte Anfragen + Kontoprüfung |
| Erste Verbindung | Schnell | 2–20 Sekunden langsamer |
| Spck Editor Lite | Funktioniert | **Kann sich nicht verbinden** |
| Braucht Internet zum Erneuern des Tokens | Nein | Ja |

Schalten Sie sie ein, wenn die CLI auf einem aus dem Internet erreichbaren Server läuft und Sie Lite nicht verwenden:

```json
{ "security": { "userAuthenticationEnabled": true } }
```

