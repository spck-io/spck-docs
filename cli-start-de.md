# <a name="getting-started"></a>Erste Schritte mit Spck CLI

<a name="overview"></a>

Spck CLI verbindet Spck Editor auf Ihrem Smartphone oder Tablet mit einem Ordner auf Ihrem Computer oder Server. Sie bearbeiten die echten Dateien und nutzen Git, Terminals, die Vorschau lokaler Server und lokale KI-Agenten von Ihrem Smartphone aus. Der Datenverkehr läuft über ein verschlüsseltes Relay oder mit Fan und Gold direkt über die [Schnellspur](./cli#fast-lane).

![Ein Remote-Projekt in Spck Editor bearbeiten](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[Das Promo-Video ansehen](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>Voraussetzungen

| Voraussetzung | Details |
| --- | --- |
| Node.js | 22.22.2+, 24.15.0+ oder 26.0.0+ |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) oder [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Spck-Konto | Kostenlose Konten erhalten 30 Minuten pro Tag. Fan und Gold sind unbegrenzt. Lite nutzt den Tarif des Kontos, mit dem die CLI angemeldet ist ([Details](./plans#remote-projects)). |
| Git 2.20+ (optional) | Für Git in Remote-Projekten |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (optional) | Macht die Projektsuche deutlich schneller |

## <a name="installation"></a>Installieren

Ohne Installation ausführen:

```bash
npx spck@latest
```

Oder global installieren und dann `spck` ausführen:

```bash
npm install -g spck
```

Eine globale Installation aktualisieren Sie mit `npm install -g spck@latest`.

## <a name="first-time-setup"></a>Erster Start

Führen Sie `spck` in Ihrem Projektordner aus. Der Einrichtungsassistent:

1. **Meldet Sie an.** Drücken Sie Enter, um den Browser zu öffnen und sich bei Ihrem Spck-Konto anzumelden. Erreicht der Browser diesen Computer nicht, scannen Sie den QR-Code zur Anmeldung oder öffnen Sie den angezeigten Link auf einem anderen Gerät.
2. **Legt das Projekt fest.** Wählen Sie den Stammordner, auf den der Editor zugreifen darf (Standard: der aktuelle Ordner), und einen Anzeigenamen.
3. **Schützt Geheimnisse.** Hat der Ordner eine `.gitignore`, bietet der Assistent an, `.spck-editor/` hinzuzufügen. Wählen Sie **Y** – dieser Ordner verweist auf die Geheimnisse Ihrer Verbindung.

Ihre Anmeldung wird in `~/.spck-editor/.credentials.json` gespeichert. Mit `spck --setup` ändern Sie diese Einstellungen später.

## <a name="connecting"></a>Aus Spck Editor verbinden

1. Öffnen Sie in Spck Editor **Projekte → Mit der CLI verbinden**.
2. Tippen Sie auf das QR-Symbol und scannen Sie den Code im Terminal. Sie können ihn auch mit der Kamera-App Ihres Smartphones scannen.
3. Fragt die CLI nach einer [PIN](./cli-config#connection-pin), geben Sie sie ein.

Scannen klappt nicht? Geben Sie im selben Dialog die im Terminal angezeigte **Client-ID** und das **Geheimnis** ein und tippen Sie auf **Verbinden**.

Der QR-Code wird angezeigt, bis sich zum ersten Mal ein Editor verbindet. Danach öffnet `spck` das [Dashboard](./cli#dashboard); drücken Sie `c`, um den Code erneut anzuzeigen. Passt der Code nicht ins Fenster, vergrößern Sie das Terminal.

## <a name="next-steps"></a>Nächste Schritte

- [CLI-Referenz](./cli): Befehle, Dashboard-Tasten, Relays, Schnellspur, Limits, Fehlerbehebung
- [Konfiguration](./cli-config): Einstellungen für Terminal, Dateien, Sicherheit und PIN
- [KI-Coding-Agenten (ACP)](./cli-acp): Claude Code, Codex oder Gemini CLI vom Smartphone aus steuern
- [Dateiübertragung](./cli-file-transfer): Dateien zwischen Smartphone und Computer kopieren
- [Tmux verwenden](./tmux): Sitzungen nach dem Trennen weiterlaufen lassen
