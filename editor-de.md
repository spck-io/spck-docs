# <a name="getting-started"></a>Erste Schritte

<a name="getting-started-overview"></a>

Spck Editor ist ein Code-Editor für Smartphones und Tablets, mit integriertem Git, Projektvorschau und KI.

## <a name="versions"></a>App herunterladen

| App | Plattformen | Was sie bietet |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [Browser](https://spck.io/editor) | Kostenlos, mit optionalen Fan- und Gold-Abos |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | Einmalkauf, der Premium-Werkzeuge für Bearbeitung und Git freischaltet |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | Bringt ein Terminal mit Node.js und npm mit |

Wie Sie den Editor in Ihre eigene Website einbauen, lesen Sie unter [Editor einbetten](./editor-embed). Einen Vergleich der Tarife und alles zu Gold und KI-Credits finden Sie unter [Tarife und Gold](./plans).

## <a name="getting-started-terminology"></a>Begriffe in dieser Dokumentation

| Begriff | Bedeutung |
| --- | --- |
| Zusätzliche Tastatur | Reihe mit Code-Symbolen über der Smartphone-Tastatur. Halten Sie eine Taste gedrückt, um weitere Symbole zu sehen. |
| Touch-Tastatur | Reihe mit Pfeiltasten, Tab und weiteren Bearbeitungstasten. |
| Touch-Aktionsleiste | Leiste mit Kopieren / Ausschneiden / Einfügen, die über markiertem Text erscheint. |
| Touch-Cursor | Griffe auf dem Bildschirm, mit denen Sie Cursor und Auswahl verschieben. |
| Tasten ⌘ / ⌥ | Strg (Command auf dem Mac) und Alt (Option auf dem Mac) auf der Touch-Tastatur. Aktivieren Sie sie unter **Einstellungen → Touch-Funktion**. |
| Dateimenü | Der Tab **Dateien** im Seitenmenü. |
| Tablet-Modus | Desktop-ähnliches Layout für große Bildschirme, unter **Einstellungen → Touch-Funktion**. |

## <a name="keyboard-shortcuts"></a>Tastaturkürzel

<a name="keyboard-shortcuts-overview"></a>

Diese Kürzel funktionieren mit einer physischen Tastatur oder mit den Tasten ⌘ und ⌥ der Touch-Tastatur. Alle Kürzel finden Sie unter **Einstellungen → Editor → Tastaturkürzel**.

### <a name="keyboard-shortcuts-editor"></a>Bearbeiten

| Kürzel | Aktion |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | Rückgängig / Wiederherstellen |
| ⌘ D | Zeile duplizieren |
| ⌘ / | Zeile ein- oder auskommentieren |
| ⌥ F | Code formatieren |
| ⌘ F | Suchen |
| ⌘ G / ⌘ ⇧ G | Nächster / vorheriger Treffer (verwendet den markierten Text) |
| ⌘ L | Zu Zeile springen |

### <a name="keyboard-shortcuts-quick-actions"></a>App

| Kürzel | Aktion |
| --- | --- |
| ⌘ O | Letzte Dateien |
| ⌘ M | Menü ein- oder ausblenden |
| ⌘ ⇧ C | Git-Commit |
| ⌘ ⇧ P | Projektvorschau starten |
| ⌘ ⌥ P | Projektvorschau ein- oder ausblenden |
| ⌘ P | Vorschau der aktuellen Datei (Markdown, SVG) |
| ⌘ ⇧ B | Browservorschau öffnen (Remote-Projekte) |
| ⌘ K | Befehlspalette (Fan, Gold oder Lite) |

<a name="screen-reader-support"></a>Zur Bedienung nur mit der Tastatur und mit Screenreader siehe [Screenreader-Unterstützung](./screen-reader-support).

## <a name="touch-settings"></a>Touch-Einstellungen

All diese Optionen finden Sie unter **Einstellungen → Touch-Funktion**:

| Einstellung | Funktion |
| --- | --- |
| <a name="touch-settings-extra"></a>Zusätzliche Tastatur | Code-Symbole über der Tastatur. |
| <a name="touch-settings-predictive"></a>Vorausschauende Tastatur | Ersetzt die Zusätzliche Tastatur durch Symbole, die Sie mit einem Tippen einfügen, sortiert danach, was Sie wahrscheinlich als Nächstes tippen. In Lite standardmäßig aktiviert. Erfordert Fan, Gold oder Lite. [Mehr](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>Touch-Tastatur | Pfeiltasten, Tab und mehr. Die Tasten lassen sich anpassen. |
| ⌘ anzeigen / ⌥ anzeigen | Ergänzt die Touch-Tastatur um Strg und Alt, für Tastaturkürzel und mehrere Cursor. |
| <a name="touch-settings-action-bar"></a>Touch-Aktionsleiste | Leiste mit Kopieren / Ausschneiden / Einfügen bei einer Auswahl. |
| <a name="touch-settings-cursors"></a>Touch-Cursor | Auswahlgriffe. Schalten Sie sie nur aus, wenn Sie eine Maus oder ein Trackpad verwenden. |
| Tablet-Modus | Desktop-ähnliches Layout für große Bildschirme. |

## <a name="file-navigation"></a>Zwischen Dateien wechseln

<a name="file-navigation-overview"></a>

- **Dateimenü:** durch das Projekt blättern. Tippen Sie auf das Symbol zum Lokalisieren, um zur geöffneten Datei zu springen.
- **Breadcrumb:** vom Ordner der aktuellen Datei aus navigieren.
- **Letzte Dateien (⌘ O):** Dateien nach Namen suchen.
- Menüs **Suchen** und **Quellcodeverwaltung**: Dateien aus Suchergebnissen oder Git-Änderungen öffnen.

### <a name="file-navigation-tabs"></a>Datei-Tabs

Der Tab einer neu geöffneten Datei ist vorläufig, bis Sie die Datei bearbeiten (**Einstellungen → Aussehen → Datei-Tab-Modus**: *Beim Bearbeiten pinnen*). Wählen Sie *Immer pinnen*, um jeden Tab zu behalten. Tabs lassen sich nach Name, Endung oder Pfad sortieren. Um die Tabs auszublenden, deaktivieren Sie **Einstellungen → Aussehen → Dateiregisterkarten**.

## <a name="advanced-editing"></a>Tipps zum Bearbeiten

- **Wort auswählen:** doppelt darauf tippen.
- **Auswahl umschließen** mit `()`, `[]`, `{}`, `''` oder `""`: Text markieren und dann das öffnende Zeichen tippen.
- **Block einrücken:** markieren und Tab drücken.
- <a name="multiple-cursors"></a>**Mehrere Cursor:** Aktivieren Sie die Taste ⌥, halten Sie ⌥ und ⌘ gedrückt und tippen Sie an jede Stelle, an der ein Cursor stehen soll. Oder verwenden Sie **Add Cursor Above** / **Add Cursor Below** in der Befehlspalette.

## <a name="zen-mode"></a>Zen-Modus: mehr Platz auf kleinen Bildschirmen

Schalten Sie diese Optionen aus, um dem Code mehr Platz zu geben:

1. **Einstellungen → Editor → Zeilennummern**
2. **Einstellungen → Aussehen → Dateiregisterkarten** (wechseln Sie Dateien stattdessen mit ⌘ O)
3. **Einstellungen → Touch-Funktion → Touch-Aktionsleiste** (verwenden Sie stattdessen die Zusätzliche Tastatur oder ⌘ C / ⌘ V)

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

Unter [Git-Unterstützung](./git-support) finden Sie alles zu [Tokens](./git-support#git-credentials), [Pull Requests](./git-support#pull-request-management), [Merge-Konflikten](./git-support#merge-conflict-resolution) und [Einschränkungen](./git-support#git-limitations).
