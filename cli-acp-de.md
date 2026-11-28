# <a name="ai-coding-agents-acp"></a>KI-Coding-Agenten auf dem Smartphone (ACP)

Führen Sie **Claude Code**, **OpenAI Codex** oder **Gemini CLI** auf Ihrem Computer aus und steuern Sie den Agenten über den **KI-Chat** von Spck Editor auf Ihrem Smartphone. Der Agent arbeitet mit Ihren echten Dateien und Ihrem eigenen KI-Abo. Spck CLI überträgt die Nachrichten über das offene [Agent Client Protocol (ACP)](https://agentclientprotocol.com/).

![Claude Code vom Smartphone aus über den KI-Chat von Spck Editor steuern](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>Einrichten

1. **Installieren und starten Sie [Spck CLI](./cli-start)** in Ihrem Projektordner (Version 0.8.0 oder neuer).
2. **Melden Sie sich beim Agenten an**, auf demselben Computer und mit demselben Benutzerkonto, unter dem die CLI läuft:

   | Agent | Installation | Anmeldung |
   | --- | --- | --- |
   | Claude Code | In Spck CLI enthalten | `claude` |
   | OpenAI Codex | In Spck CLI enthalten | `codex login` |
   | Gemini CLI | [`gemini` installieren](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. **Verbinden Sie Spck Editor** mit der CLI, öffnen Sie den **KI-Chat** und wählen Sie den Agenten in der Auswahl.

Das Dashboard listet die gefundenen Agenten auf. Fehlt einer, drücken Sie `l` für Details.

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

Jeder Agent behält seine eigene Anmeldung auf Ihrem Computer. Spck Editor sieht diese Zugangsdaten nie. Wenn Sie auf einen anderen Rechner wechseln, melden Sie sich dort erneut an.

## <a name="acp-billing"></a>Abrechnung und Limits

Die Nutzung des Agenten rechnet Ihr KI-Anbieter ab (Anthropic, OpenAI oder Google), nicht Spck. Spck berechnet nichts zusätzlich und verbraucht für ACP-Chats nicht das KI-Kontingent Ihres Spck-Tarifs.

> **Claude Code:** Wenn Claude Code von einem Drittanbieter-Tool wie Spck Editor gesteuert wird, rechnet Anthropic die Nutzung auf ein **separates Rate-Limit** an, getrennt von Ihren interaktiven `claude`-Sitzungen. Eines kann erschöpft sein, während das andere noch Spielraum hat. Prüfen Sie `/usage` in `claude`, die [Anthropic Console](https://platform.claude.com/usage) und die [Kosten von Claude Code](https://code.claude.com/docs/en/costs).

- **Codex:** verwendet Ihre ChatGPT-Anmeldung oder Ihren OpenAI-API-Schlüssel, mit denselben Limits, als würden Sie `codex` selbst ausführen.
- **Gemini CLI:** verwendet Ihr Google-Konto oder Ihren Gemini-API-Schlüssel. Siehe [Rate-Limits von Gemini](https://ai.google.dev/gemini-api/docs/rate-limits).

**Spck-Tarif:** Ein kostenloses Konto (30 Minuten CLI-Zeit pro Tag) genügt, in der Vollversion wie in Lite. Siehe [Tarife](./plans#feature-access).

## <a name="acp-vs-server-routed"></a>Lokaler Agent oder Cloud-KI-Chat

| | Cloud-KI-Chat (ohne CLI) | Lokaler Agent (ACP) |
| --- | --- | --- |
| Läuft auf | Den Servern von Spck | Ihrem Computer |
| Dateien | Das Projekt im Editor | Echte Dateien unter dem Stammordner der CLI |
| Bezahlt mit | KI-Kontingent Ihres Spck-Tarifs | Ihrem Konto beim KI-Anbieter |
| CLI muss laufen | Nein | Ja |
| Berechtigungsabfragen auf Ihrem Smartphone | Wo nötig | Ja |

Beide lesen eine Datei `AGENTS.md` im Projektstammordner, sodass Sie dem Chat dauerhafte Anweisungen geben können. Lokale Agenten lesen sie selbst; der Cloud-Chat fügt sie jedem Prompt hinzu (bis zu 20.000 Zeichen).

Sie können im KI-Chat jederzeit zwischen beiden wechseln.

## <a name="acp-configuration"></a>ACP ausschalten

ACP ist standardmäßig an. Damit Spck Editor auf einem Computer keine Agenten ausführt, drücken Sie `a` im Dashboard oder setzen Sie:

```json
{ "acp": { "enabled": false } }
```

Agenten werden bei jedem Start der CLI erkannt. Gemini CLI erscheint nur, wenn `gemini` installiert ist.

## <a name="acp-tmux"></a>Lang laufende Sitzungen

Bricht die Verbindung ab, läuft der Agent weiter, und der Chat holt beim erneuten Verbinden auf. Schließen Sie aber das Terminal der CLI, stoppt alles. Für lange Aufgaben starten Sie die CLI in [tmux](./tmux) oder führen sie als [Linux-Dienst](./claude-skill) aus.

## <a name="acp-faq"></a>FAQ

**Kann ich Claude Code auf meinem Smartphone nutzen?** Ja. Melden Sie sich auf Ihrem Computer mit `claude` an, führen Sie `spck` aus, verbinden Sie sich aus Spck Editor und wählen Sie im KI-Chat Claude Code.

**Kann ich den Agenten statt auf meinem Laptop auf einem Server ausführen?** Ja. Jeder Linux- oder macOS-Rechner, auf dem Spck CLI läuft, funktioniert.

**Funktioniert es mit Lite?** Ja. In Lite verwendet der KI-Chat nur lokale Agenten. Lassen Sie die [Benutzerverifizierung](./cli-config#user-authentication) ausgeschaltet; ist sie an, kann sich Lite nicht verbinden.

## <a name="acp-troubleshooting"></a>Fehlerbehebung

| Problem | Lösung |
| --- | --- |
| Agent fehlt im KI-Chat | Installieren Sie ihn (nur Gemini), melden Sie sich an und prüfen Sie, ob ACP an ist (`a` im Dashboard). Starten Sie die CLI neu. |
| „ACP agent requires authentication“ | Führen Sie die Anmeldung des Agenten auf dem Computer der CLI aus: `claude`, `codex login` oder `gemini`. |
| Sitzung startet nicht | Wie oben. Prüfen Sie dann die Logs in `.spck-editor/logs/`. |
| Fehler wegen Rate-Limits | Die Meldung stammt von Ihrem KI-Anbieter. Prüfen Sie dessen Nutzungsseite. Denken Sie bei Claude Code an das [separate Limit](#acp-billing). |
| CLI stürzt während eines Chats ab | Führen Sie beim Nachstellen `tail -f .spck-editor/logs/spck-*.log` aus und senden Sie die Ausgabe an [support@spck.io](mailto:support@spck.io). |
| Agent bearbeitet Dateien außerhalb des Projekts | Agenten sind auf den Stammordner der CLI beschränkt. Bitte melden Sie das, und schränken Sie den Zugriff mit `spck --root` ein. |
