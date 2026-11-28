# <a name="screen-reader-support"></a>Screenreader-Unterstützung (experimentell)

Die Screenreader-Unterstützung ist **experimentell**. Sie deckt die wichtigsten Bearbeitungsabläufe ab, und die Ergebnisse hängen von Gerät, Betriebssystem und Screenreader ab.

## <a name="screen-reader-activation"></a>Einschalten

Schalten Sie den Screenreader Ihres Geräts ein (TalkBack oder VoiceOver). In den Apps für Android und iOS erkennt Spck das und schaltet die geöffnete Datei auf ein barrierefreies Textfeld um. In Spck müssen Sie keine Einstellung ändern.

In diesem Modus können Sie Text wie gewohnt lesen, markieren und bearbeiten. Automatisches Speichern, Rückgängig und Wiederherstellen funktionieren weiterhin, und schreibgeschützte Dateien bleiben schreibgeschützt. Schalten Sie den Screenreader aus, um zum normalen Editor zurückzukehren.

## <a name="screen-reader-navigation"></a>Was funktioniert

- Schaltflächen, Tabs, Datei-Tabs, Suche und Git-Aktionen haben Beschriftungen in der Sprache Ihrer App.
- Datei- und Projektzeilen lassen sich mit dem Screenreader oder einer Tastatur öffnen. Ordner melden, ob sie aufgeklappt sind.
- Die Git-Statusbuchstaben werden zusammen mit den Dateinamen vorgelesen, Sie brauchen also die Farben nicht.
- Einstellungen melden ihre Beschriftung und ihren Zustand. Formulare melden Fehler.
- Dialoge halten den Fokus, solange sie geöffnet sind, und geben ihn beim Schließen zurück.

**Mit einer physischen Tastatur:** **Tab** wechselt zwischen Steuerelementen, **Enter** oder **Leertaste** aktiviert, **Escape** schließt Menüs, und **←** / **→** klappen Ordner zu und auf.

## <a name="screen-reader-limitations"></a>Einschränkungen

- Das barrierefreie Textfeld schaltet sich nur in den Apps für Android und iOS ein. Browser und eingebetteter Editor wechseln nicht automatisch.
- Erweiterte Bearbeitungsfunktionen und einige andere Bildschirme funktionieren eventuell nicht mit jedem Screenreader gut.

## <a name="screen-reader-feedback"></a>Feedback senden

Wenn ein Steuerelement keine Beschriftung hat, der Fokus verloren geht oder Lesen oder Bearbeiten nicht funktioniert, schreiben Sie an [support@spck.io](mailto:support@spck.io). Geben Sie Ihre App-Version, Ihr Gerät, die Version des Betriebssystems, den Screenreader und die Schritte zum Nachstellen an.
