# <a name="plans"></a>Tarife und Gold

Spck Editor ist kostenlos. Abos bringen zusätzliche Funktionen, KI-Credits und tägliches Gold. Sie kaufen sie in der Spck Editor-App für iOS oder Android; sie verlängern sich monatlich, und Sie kündigen sie in Ihrem App Store. Die Preise finden Sie unter [spck.io/pricing](https://spck.io/pricing).

> **„Gold“ hat zwei Bedeutungen.** **Gold** ist der höchste Abo-Tarif. **Gold** ist außerdem die In-App-Währung von Spck (Münzen), die jedes Konto besitzt. Diese Seite behandelt beides.

## <a name="feature-access"></a>Was jeder Tarif enthält

Jeder Tarif enthält alles aus dem Tarif links daneben.

| | Kostenlos | Fan | Gold |
| --- | :---: | :---: | :---: |
| Bearbeiten, Autovervollständigung, Git, Suche, unbegrenzte Projekte | ✓ | ✓ | ✓ |
| [Pull Requests und Commit-Diffs](./git-support#enhanced-git-integration) | — | ✓ | ✓ |
| [Vorausschauende Tastatur](./editor-lite#predictive-keyboard) und Befehlspalette | — | ✓ | ✓ |
| [Benutzerdefinierte Snippets](./custom-snippets) | — | — | ✓ |
| [KI-Credits](#ai) pro Monat | — | 500 | 1.250 |
| [Gold-Münzen](#gold) pro Tag | — | +15 | +40 |
| Zeit mit der [Spck CLI](./cli-start) | 30 Min./Tag | Unbegrenzt | Unbegrenzt |
| Gleichzeitig verbundene CLIs | 1 | 2 | 5 |
| [Schnellspur](./cli#fast-lane) | — | ✓ | ✓ |

Ihr Tarif gehört zu Ihrem Spck-Konto und gilt daher auf jedem Gerät, auf dem Sie sich anmelden.

### <a name="other-apps"></a>Lite und Spck for NodeJS

Dies sind eigene Apps:

- **[Spck Editor Lite](./editor-lite)** (Einmalkauf): Pull Requests, Commit-Diffs, Vorausschauende Tastatur, Befehlspalette und Benutzerdefinierte Snippets, dazu das Neon-Thema und der Flow-Hintergrund. Für lokale Projekte sind weder Konto noch Abo nötig. Lite hat keine KI-Credits und kein Gold; der KI-Chat funktioniert dort nur mit [lokalen Agenten](./cli-acp).
- **Spck for NodeJS** (Android, monatlich oder auf Lebenszeit): ein Terminal mit Node.js und npm, dazu Pull Requests und Commit-Diffs. Das Node-Abo bietet außerdem unbegrenzte CLI-Zeit mit 1 CLI gleichzeitig.

### <a name="remote-projects"></a>Remote-Projekte in Lite

Lite kann über [Spck CLI](./cli-start) Projekte auf Ihrem Computer oder einem Server öffnen. Lite hat keine Anmeldung, daher richten sich die Limits nach dem Spck-Konto, **mit dem die CLI angemeldet ist**:

- **Kostenloses Konto:** 30 Minuten pro Tag, 1 CLI gleichzeitig.
- **Fan oder Gold** (gekauft in der Vollversion von Spck Editor): unbegrenzte Zeit, mehr CLIs und Schnellspur.

Lokale Projekte und Git bleiben in Lite mit dem Einmalkauf enthalten.

## <a name="ai"></a>KI-Credits

Cloud-KI-Funktionen (KI-Chat, Mit KI erstellen, PR-Entwürfe) verbrauchen Credits. Es gibt zwei Arten:

| | Monatliche Credits | Zusätzliche Credits |
| --- | --- | --- |
| So erhalten Sie sie | Fan: 500, Gold: 1.250 pro Monat | Kauf mit [Gold-Münzen](#gold): 1 Gold = 1 Credit |
| Nicht verbrauchte Credits | Werden bei jeder Verlängerung auf Ihr Kontingent zurückgesetzt und nicht übertragen | Verfallen nie |
| Ohne Abo | Nicht nutzbar | Funktionieren weiterhin |

Ihr Kontobereich zeigt beide Guthaben und wann die monatlichen Credits zurückgesetzt werden. [Lokale Agenten](./cli-acp) (Claude Code, Codex, Gemini CLI) verbrauchen keine Credits; sie werden von Ihrem KI-Anbieter abgerechnet.

## <a name="gold"></a>Gold-Münzen

Gold ist die In-App-Währung von Spck. Sie haben ein einziges Guthaben, das an Ihr Konto gebunden und auf jedem Gerät gleich ist. Es wird im Kontobereich angezeigt.

### <a name="earn-gold"></a>Gold verdienen

| Wie | Menge |
| --- | --- |
| Konto erstellen | 30 Gold |
| Fan-Abo | +15 Gold pro Tag (etwa 450 pro Monat) |
| Gold-Abo | +40 Gold pro Tag (etwa 1.200 pro Monat) |
| Trinkgelder aus Kommentaren zu Ihren Labs | Die Hälfte jedes Trinkgelds. Fordern Sie es auf der Seite Ihres Labs an, indem Sie dessen Kommentare annehmen. |
| Kostenpflichtige Klone Ihrer Labs | Je 1 Gold, wenn Sie **Gold zum Klonen verlangen** aktivieren |

Das tägliche Gold wird gutgeschrieben, wenn Sie Spck Editor mit aktivem Abo öffnen. Verpasste Tage werden beim nächsten Mal nachgetragen, bis zu 30 Tage rückwirkend.

Gold kann nicht mit Geld gekauft werden.

### <a name="spend-gold"></a>Gold ausgeben

| Wofür | Kosten |
| --- | --- |
| Ein Kommentar mit Trinkgeld zum Lab einer anderen Person | 2, 10, 30, 50 oder 100 (nach Wahl) |
| Ein Lab bewerben | 25 (1 Tag), 60 (3 Tage) oder 120 (7 Tage) |
| Eine Kopie eines anderen Labs oder ein importiertes Projekt veröffentlichen | 40 |
| Ein Lab klonen, das Gold verlangt | 2 |
| Nutzernamen ändern | 50 |
| Zusätzliche KI-Credits | 1 pro Credit |
| Mit KI erstellen oder ein PR-Entwurf, wenn Ihre Credits aufgebraucht sind | Abrechnung pro Anfrage, je nach Modell. Wird erstattet, wenn die Anfrage fehlschlägt. |

Die Hälfte jedes Trinkgelds und jeder Klongebühr geht an den Autor; die andere Hälfte wird entfernt, um Spam einzudämmen.

## <a name="subscription-ends"></a>Wenn ein Abo endet

| | Was passiert |
| --- | --- |
| **Gold-Münzen** | **Ihr Guthaben bleibt erhalten**, und Sie können es weiter ausgeben. Das tägliche Gold entfällt. |
| Zusätzliche KI-Credits | Bleiben erhalten und funktionieren weiter. |
| Monatliche KI-Credits | Funktionieren nicht mehr. |
| Tariffunktionen | Werden deaktiviert: Pull Requests und Commit-Diffs, Vorausschauende Tastatur, Befehlspalette, das Hinzufügen oder Bearbeiten Benutzerdefinierter Snippets und Schnellspur. |
| Benutzerdefinierte Snippets | Gespeicherte Snippets bleiben auf Ihrem Gerät und erscheinen weiterhin in der Autovervollständigung. |
| Spck CLI | Zurück zu den kostenlosen Limits: 30 Minuten pro Tag, 1 CLI gleichzeitig. |
| Projekte und Dateien | Nicht betroffen. |

Öffnen Sie Spck Editor, bevor Ihr Abo endet, um verpasstes tägliches Gold einzusammeln. Wenn Sie später wieder ein Abo abschließen, beginnt das tägliche Gold ab diesem Tag; Tage ohne Abo werden nicht ausgezahlt.

Wenn Sie Ihr Spck-Konto löschen, wird auch Ihr Gold gelöscht.

## <a name="faq"></a>FAQ

**Behalte ich mein Gold, wenn mein Abo endet?** Ja. Gold-Münzen verfallen nie, und Sie können sie ohne Abo ausgeben. Nur das tägliche Gold entfällt.

**Werden monatliche KI-Credits übertragen?** Nein. Sie werden jeden Monat auf das Kontingent Ihres Tarifs zurückgesetzt. Um Credits zu behalten, tauschen Sie Gold in zusätzliche Credits um, die nie verfallen.

**Funktioniert Gold auf allen meinen Geräten?** Ja. Es ist in Ihrem Konto gespeichert. Melden Sie sich mit demselben Konto an.

**Kann ich Gold kaufen?** Nein. Sie erhalten es über ein Abo oder über Trinkgelder und Klone Ihrer Labs.

**Enthält ein Lite-Kauf ein Abo?** Nein. Lite ist ein Einmalkauf. Remote-Projekte nutzen den Tarif des Kontos, mit dem die CLI angemeldet ist: Kostenlose Konten erhalten 30 Minuten pro Tag. Siehe [oben](#remote-projects).
