# <a name="cli-file-transfer"></a>Dateiübertragung zwischen Smartphone und Computer

<a name="overview"></a><a name="how-it-works"></a>

Läuft [Spck CLI](./cli-start), erscheint der Ordner Ihres Computers in Spck Editor neben den Projekten auf Ihrem Smartphone. Kopieren und fügen Sie Dateien oder ganze Ordner zwischen beiden ein, in beide Richtungen. Kein Kabel, kein AirDrop und kein Cloud-Speicher nötig.

Ordner werden mit ihrem gesamten Inhalt kopiert.

## <a name="desktop-to-mobile"></a>Computer → Smartphone

1. Starten Sie die CLI auf Ihrem Computer in dem Ordner, aus dem Sie kopieren möchten: `spck --root ~/projects`
2. Verbinden Sie Spck Editor damit.
3. Drücken Sie im Remote-Projekt lange auf eine Datei oder einen Ordner und tippen Sie auf **Kopieren**.
4. Öffnen Sie ein Projekt auf Ihrem Smartphone (oder erstellen Sie eines), drücken Sie lange auf den Zielordner und tippen Sie auf **Einfügen**.

## <a name="mobile-to-desktop"></a>Smartphone → Computer

1. Starten Sie die CLI auf Ihrem Computer in dem Ordner, in den Sie kopieren möchten: `spck --root ~/Desktop/from-phone`
2. Verbinden Sie Spck Editor damit.
3. Drücken Sie in einem Projekt auf Ihrem Smartphone lange auf eine Datei oder einen Ordner und tippen Sie auf **Kopieren**.
4. Öffnen Sie das Remote-Projekt, drücken Sie lange auf den Zielordner und tippen Sie auf **Einfügen**.

<a name="transferring-projects"></a>Um ein ganzes Projekt zu kopieren, kopieren Sie seinen Stammordner.

## <a name="tips"></a>Tipps

- **Große Dateien:** Die CLI akzeptiert standardmäßig Dateien bis 10 MB. Erhöhen Sie das mit `filesystem.maxFileSize`, zum Beispiel `"200MB"`. Siehe [Konfiguration](./cli-config#options).
- **Geschwindigkeit:** Dateien werden einzeln nacheinander kopiert, viele kleine Dateien dauern also länger als wenige große. Einige Hundert Quelldateien brauchen im heimischen WLAN meist nur Sekunden.
- **Mehrere Ordner:** Die CLI stellt einen Ordner bereit. Starten Sie eine zweite CLI mit einem anderen `--root`, um beide gleichzeitig verfügbar zu haben.
- **Sicherheit:** Übertragungen sind verschlüsselt und signiert wie der gesamte Datenverkehr der CLI. Siehe [Sicherheit](./cli-config#security).
