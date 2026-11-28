# <a name="cli-reference"></a>CLI-Referenz

<a name="key-features"></a>

Neu bei der CLI? Beginnen Sie mit [Erste Schritte](./cli-start).

## <a name="commands"></a>Befehle

<a name="cli-commands"></a>

| Befehl | Funktion |
| --- | --- |
| `spck` | Startet die CLI im aktuellen Ordner |
| `spck --setup` | Startet den Einrichtungsassistenten erneut |
| `spck --account` | Zeigt die E-Mail-Adresse und das Abo Ihres Kontos |
| `spck --logout` | Meldet Sie ab und löscht gespeicherte Zugangsdaten und Verbindungseinstellungen |
| `spck -r <dir>`, `--root <dir>` | Stellt für diesen Lauf einen anderen Ordner bereit |
| `spck -c <file>`, `--config <file>` | Verwendet eine andere [Konfigurationsdatei](./cli-config) |
| `spck -s <host>`, `--server <host>` | Verwendet einen bestimmten [Relay-Server](#relay-server) |
| `spck --no-language-server` | Schaltet die Remote-Sprachserver für TypeScript und Python aus |
| `spck --locale <code>` | Legt die Sprache der CLI fest, etwa `en`, `ja` oder `zh-Hans` |
| `spck -h`, `spck -v` | Zeigt Hilfe oder Version |

## <a name="dashboard"></a>Dashboard

In einem interaktiven Terminal öffnet `spck` ein Dashboard im Vollbild. Es zeigt verbundene Editoren, den Ping, den Verbindungstyp (Relay oder Schnellspur) und die Einstellungen. Läuft es über eine Pipe oder als Dienst, gibt es stattdessen einfache Logs aus.

| Ansicht | Tasten |
| --- | --- |
| Hauptansicht | `l` Logs · `c` QR-Code · `r` Relays · `m` Terminals · `w` Computer wach halten · `q` `q` beenden |
| Einstellungen (Hauptansicht) | `t` Terminal · `b` Browservorschau · `a` KI-Agenten · `s` Sprachserver · `u` Benutzerverifizierung · `f` Schnellspur · `p` kompakter Prompt · `i` PIN verlangen |
| Logs | `↑` `↓` oder `j` `k` scrollen · `PgUp` `PgDn` seitenweise · `←` `→` seitlich verschieben · `g` `G` Anfang / Ende · `Esc` zurück |
| Terminals | `↑` `↓` oder `j` `k` auswählen · `x` `x` schließen · `Esc` zurück |
| Relays | `↑` `↓` auswählen · `Enter` wechseln · `Esc` zurück |

`Ctrl+L` zeichnet den Bildschirm neu. `Ctrl+C` beendet die CLI; drücken Sie es erneut, um sofort zu beenden.

## <a name="relay-server"></a>Relay-Server

Die CLI und der Editor treffen sich über einen Relay-Server. Beim ersten Start wählt die CLI den schnellsten aus und merkt ihn sich.

| Relay | Host |
| --- | --- |
| Relay US | `cli-na-1.spck.io` |
| Relay EU | `cli-eu-1.spck.io` |
| Relay Asia | `cli-ea-1.spck.io` |

**Im Editor wählen Sie kein Relay aus.** Der QR-Code enthält das Relay der CLI. Wenn Sie die Client-ID von Hand eingeben, startet der Editor beim nächstgelegenen Relay, das ihn an das Relay der CLI weiterleitet.

Zum Wechseln drücken Sie `r` im Dashboard, um den Ping jedes Relays zu sehen, oder starten Sie mit `spck -s <host>`. Ihre Wahl wird gespeichert. Die älteren Hosts `cli-sa-1` und `cli-sas-1` funktionieren weiterhin und verweisen auf Relay US und Relay Asia.

## <a name="fast-lane"></a>Schnellspur

Die Schnellspur verbindet den Editor per WebRTC **direkt** mit der CLI, statt jede Nachricht über das Relay zu leiten. Sie ist im Durchschnitt etwa 2× schneller, sodass Dateien, Suche, Git und Terminals spürbar flüssiger reagieren. Für den Verbindungsaufbau wird weiterhin das Relay verwendet.

**Voraussetzungen:** ein Fan- oder Gold-Abo für das Konto, mit dem die CLI angemeldet ist, Spck CLI 0.7.0+ und WebRTC-Unterstützung auf beiden Geräten.

**Ein- und ausschalten:**

- **Editor:** Verwenden Sie den Schalter **⚡ Schnellspur** unter **Mit der CLI verbinden** oder beim Bearbeiten einer Verbindung. Bei neuen Verbindungen mit Fan und Gold ist er standardmäßig an, in Lite standardmäßig aus.
- **CLI:** Drücken Sie `f` im Dashboard oder setzen Sie [`fastLane.enabled`](./cli-config#fast-lane-settings). Starten Sie die CLI neu, damit die Änderung wirkt.

Das Dateien-Panel zeigt, welche Verbindung Sie nutzen, zum Beispiel `Fast Lane · 24 ms` oder `Relay · 80 ms`.

**Kann die Schnellspur keine Verbindung herstellen**, wechselt der Editor zum Relay und nennt Ihnen den Grund. Häufige Ursachen: eine veraltete CLI (`npm i -g spck`), eine in der CLI deaktivierte Schnellspur, fehlendes WebRTC auf einer Seite oder ein Netzwerk, das Peer-to-Peer-Verkehr blockiert.

**Sicherheit:** WebRTC verschlüsselt den Datenverkehr (DTLS), und der Anmeldenachweis der CLI ist an genau diese Sitzung gebunden. Anfragen werden weiterhin signiert, wie beim Relay.

## <a name="connection-limits"></a>Tarife und Limits

| Tarif | Gleichzeitige CLIs | Zeit pro Tag | Schnellspur |
| --- | :---: | :---: | :---: |
| Kostenlos | 1 | 30 Minuten | — |
| Fan | 2 | Unbegrenzt | ✓ |
| Gold | 5 | Unbegrenzt | ✓ |

- Das kostenlose Tageslimit wird um 00:00 UTC zurückgesetzt.
- Jede laufende CLI belegt einen Platz. Mit einer CLI kann sich jeweils nur ein Editor verbinden.
- Die Limits richten sich nach dem Konto, mit dem die **CLI** angemeldet ist, auch wenn Sie sich aus Lite verbinden. Siehe [Tarife](./plans#remote-projects).
- Mit `spck --account` sehen Sie Ihren Tarif.

## <a name="troubleshooting"></a>Fehlerbehebung

<a name="daily-workflow"></a>

| Problem | Lösung |
| --- | --- |
| Editor findet die CLI nicht | Prüfen Sie, ob beide **dasselbe Relay** verwenden. Versuchen Sie dann `spck --logout` und `spck`. Stellen Sie sicher, dass Ihre Firewall WebSocket-Verkehr auf Port 443 zulässt. |
| „Schnellspur für … nicht verfügbar, Relay wird verwendet“ | Sie sind weiterhin über das Relay verbunden. Die Ursachen finden Sie unter [Schnellspur](#fast-lane). |
| QR-Code lässt sich nicht scannen | Scannen Sie über **Mit der CLI verbinden** in Spck Editor, oder vergrößern Sie das Terminal. Meiden Sie QR-Apps von Drittanbietern: Der Code enthält Ihr Geheimnis. |
| Stammverzeichnis nicht gefunden | Führen Sie `spck --setup` oder `spck --root /correct/path` aus. |
| Einstellungen wirken beschädigt | Führen Sie `spck --logout` und dann `spck --setup` aus. |
| Git funktioniert nicht | Installieren Sie Git 2.20+ und prüfen Sie es mit `git --version`. |
| Suche ist langsam | Installieren Sie ripgrep (`brew install ripgrep`, `sudo apt-get install ripgrep` oder `choco install ripgrep`). Die CLI findet es automatisch. |
| Zugriff verweigert | Führen Sie die CLI als der Benutzer aus, dem die Dateien gehören. Verwenden Sie kein `sudo`. |
| „Maximum of X CLI connections reached“ | Schließen Sie eine andere laufende CLI, oder wechseln Sie zu einem höheren Tarif. Siehe [Limits](#connection-limits). |
| „Daily free tier limit … reached“ | Warten Sie auf das Zurücksetzen um 00:00 UTC, oder wechseln Sie zu Fan oder Gold. |

<a name="support"></a>Kommen Sie nicht weiter? Schreiben Sie an [support@spck.io](mailto:support@spck.io) oder verwenden Sie **Ein Problem melden** in den Einstellungen von Spck Editor.
