# <a name="editor-lite"></a>Spck Editor Lite

<a name="overview"></a>

Spck Editor Lite ist eine eigene App für [Android](https://play.google.com/store/apps/details?id=io.spck.lite) und [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286). Ein einziger Kauf schaltet Premium-Werkzeuge für Bearbeitung und Git dauerhaft frei, ohne Konto und ohne Abo.

Sie enthält alles aus der kostenlosen App und zusätzlich:

- [Vorausschauende Tastatur](#predictive-keyboard): Symbole mit einem Tippen, sortiert nach der Position Ihres Cursors
- [Benutzerdefinierte Snippets](#custom-snippets): Ihre eigenen Code-Vorlagen in der Autovervollständigung
- **Befehlspalette** (⌘ K): jede Editor-Aktion finden und ausführen
- [Pull Requests und Commit-Diffs](#enhanced-git-integration)
- [Neon-Thema](#neon-theme) und den animierten Flow-Hintergrund, nur in Lite
- [Unterstützung für iPhone Duo](./iphone-duo) unter iOS

## <a name="comparison"></a>Lite und Vollversion im Vergleich

| | Lite | Vollversion |
| --- | --- | --- |
| Preis | Einmalkauf | Kostenlos oder ein monatlicher Tarif |
| Vorausschauende Tastatur, Befehlspalette | ✓ | Fan oder Gold |
| Benutzerdefinierte Snippets | ✓ | Gold |
| Pull Requests und Commit-Diffs | ✓ | Fan, Gold oder Node |
| Neon-Thema, Flow-Hintergrund | ✓ | — |
| KI-Chat | Nur [lokale Agenten](./cli-acp) | Cloud-KI mit Credits sowie lokale Agenten |
| Labs (Community-Projekte) und Gold-Münzen | — | ✓ |
| [Remote-Projekte](#remote-projects) | Kostenlos 30 Min./Tag, oder unbegrenzt mit einem Tarif auf dem Konto der CLI | Kostenlos 30 Min./Tag, oder unbegrenzt mit einem Tarif |

Die Tarife der Vollversion finden Sie unter [Tarife und Gold](./plans).

## <a name="remote-projects"></a>Remote-Projekte

Lite kann über [Spck CLI](./cli-start) Projekte auf Ihrem Computer oder einem Server bearbeiten. Lite hat keine Anmeldung, daher richten sich die Limits nach dem Spck-Konto, **mit dem die CLI angemeldet ist**. Ein kostenloses Konto erhält 30 Minuten pro Tag. Für unbegrenzte Zeit und Schnellspur braucht dieses Konto Fan oder Gold, gekauft in der Vollversion von Spck Editor. Siehe [Tarife: Remote-Projekte in Lite](./plans#remote-projects).

## <a name="predictive-keyboard"></a>Vorausschauende Tastatur

Statt Tasten der Zusätzlichen Tastatur gedrückt zu halten, zeigt Ihnen die Vorausschauende Tastatur die Symbole, die Sie an der aktuellen Cursorposition am wahrscheinlichsten brauchen. Sie lernt daraus, wie oft jedes Symbol an dieser Stelle in echtem Code vorkommt.

Unterstützte Sprachen: JavaScript, TypeScript, Python, HTML, CSS, JSON, Java, C++, Go, Markdown und reiner Text.

In Lite ist sie standardmäßig aktiviert. Deaktivieren Sie sie unter **Einstellungen → Touch-Funktion → Vorausschauende Tastatur**, um die normale Zusätzliche Tastatur zurückzubekommen. Sie erscheint nur mit der Bildschirmtastatur, nicht mit einer physischen Tastatur.

## <a name="custom-snippets"></a>Benutzerdefinierte Snippets

Snippets sind Vorlagen, die in der Autovervollständigung erscheinen, wenn Sie ihren Namen tippen. Jedes gehört zu einer Sprache, JavaScript-Snippets erscheinen also nicht in Python-Dateien.

**Snippet hinzufügen:**

1. Öffnen Sie **Einstellungen → Editor → Individuelle Snippets**.
2. Wählen Sie die Sprache und tippen Sie auf **+**.
3. Geben Sie den **Auslöser** ein, den Sie tippen werden, und den **Inhalt**, der eingefügt wird.

Mit **Platzhaltern** springen Sie per Tab durch das Snippet:

| Syntax | Bedeutung |
| --- | --- |
| `$1`, `$2`, … | Tabstopps, in dieser Reihenfolge |
| `${1:text}` | Tabstopp mit markiertem Standardtext |
| `$0` | Wo der Cursor am Ende steht |

Zum Beispiel der Auslöser `forloop` mit diesem Inhalt:

```
for (let ${1:i} = 0; ${1:i} < ${2:array}.length; ${1:i}++) {
  $0
}
```

Sie können Ihre Snippets in eine Datei exportieren und auf einem anderen Gerät importieren. Fertige Pakete für React, Vue, Django und mehr finden Sie unter [Benutzerdefinierte Snippets](./custom-snippets).

## <a name="neon-theme"></a>Neon-Thema und Flow-Hintergrund

Neon ist ein dunkles Thema mit leuchtenden Akzenten und in Lite voreingestellt. Ändern Sie es unter **Einstellungen → Aussehen → Thema**. Den animierten Flow-Hintergrund stellen Sie unter **Einstellungen → Aussehen → Hintergrund** ein.

## <a name="enhanced-git-integration"></a>Pull Requests und Commit-Diffs

Lite enthält Erweitertes Git für lokale Projekte:

- Pull Requests auf GitHub, GitLab, Bitbucket Cloud und Azure DevOps erstellen, prüfen, zusammenführen und schließen.
- Die in einem beliebigen Commit geänderten Dateien und ihre Diffs ansehen.

Sie brauchen weiterhin ein Token Ihres Git-Anbieters. Die Einrichtung finden Sie unter [Git-Unterstützung](./git-support#git-credentials). In Lite verwenden Entwürfe mit **Mit KI generieren** einen [lokalen Agenten](./cli-acp) über Spck CLI.

## <a name="iphone-duo"></a>iPhone Duo

Auf dem iPhone Duo passt sich Lite an Falten, Drehen und die Tastatur an und ergänzt eine Aktionsleiste. Siehe [Unterstützung für iPhone Duo](./iphone-duo).
