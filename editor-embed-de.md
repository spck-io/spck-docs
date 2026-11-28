# Editor einbetten

Binden Sie Spck Editor in einen iframe ein, um bearbeitbare Beispiele, Tutorials oder Code-Werkzeuge anzubieten. Der Wrapper `SpckEditor` kommuniziert per `postMessage` mit dem iframe, Ihre Seite braucht also keinen Zugriff auf dessen DOM.

- Quellcode und TypeScript-Typen: [spckio/spck-embed](https://github.com/spckio/spck-embed). Verwenden Sie den aktuellen Wrapper mit dem aktuellen Editor; ältere Versionen wie `spck-embed@0.2.0` haben Fehler bei Ereignissen und Promises.
- Der eingebettete Editor schaltet den [Screenreader-Modus](./screen-reader-support#screen-reader-limitations) nicht automatisch ein.

## <a name="quick-start"></a>Schnellstart

Diese Seite erstellt einen Editor, setzt seinen Text und zeigt jede Änderung an. Liefern Sie sie über einen Webserver aus (nicht über `file://`).

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Spck Editor example</title>
</head>
<body>
  <iframe
    id="editor"
    title="JavaScript editor"
    src="https://embed.spck.io/?theme=dracula"
    style="width:100%;height:420px;border:0"
  ></iframe>
  <p id="status">Connecting…</p>
  <pre id="output"></pre>

  <script src="https://embed.spck.io/embed/spck-embed.min.js"></script>
  <script>
    const editor = new SpckEditor('#editor');
    const output = document.getElementById('output');
    const status = document.getElementById('status');

    editor.on({
      textChange: (text) => { output.textContent = text; }
    });

    async function initialize() {
      await editor.connect();
      await editor.send({
        editor: {
          mode: 'javascript',
          text: 'console.log("Hello from Spck!");',
          fontSize: '14px',
          tabSize: 2,
          gutter: true
        }
      });
      output.textContent = await editor.getText();
      status.textContent = 'Ready';
    }

    initialize().catch((error) => {
      status.textContent = error.message || String(error);
    });
  </script>
</body>
</html>
```

- Registrieren Sie Handler mit `on()` vor `connect()`, um auch Ereignisse beim Start zu erhalten.
- Warten Sie auf `connect()`, bevor Sie andere Aufrufe machen, und auf `send()`, wenn der nächste Schritt davon abhängt. Beide geben Promises zurück; Callbacks werden nicht unterstützt.

## <a name="loading-the-wrapper"></a>Den Wrapper laden

**Reines HTML:** Laden Sie das gehostete Skript wie oben. Es definiert eine globale Variable `SpckEditor`.

**Bundler:** Installieren Sie den Wrapper aus einem Checkout seines Repositorys:

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

Verwenden Sie dann seinen benannten Export in Code, der im Browser läuft:

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

CommonJS funktioniert ebenfalls: `const { SpckEditor } = require('spck-embed')`. Übergeben Sie einen Selektor für einen vorhandenen iframe oder das iframe-Element selbst.

## <a name="iframe-url-options"></a>Iframe-URL-Optionen

| Parameter | Verhalten |
| --- | --- |
| `files` | Zeigt das Dateimenü an, wenn vorhanden, außer der Wert ist `0`. Ausgeblendet, wenn er fehlt. |
| `preview` | Aktiviert die Steuerelemente für Ausführen/Vorschau, wenn vorhanden, außer der Wert ist `0`. Ausgeblendet, wenn er fehlt. |
| `touch` | Aktiviert den Touch-Modus nur, wenn der Wert `1` ist. |
| `theme` | Wählt das anfängliche Thema. |
| `project` | Legt den anfänglichen Projektnamen fest; Standard ist `main`. |
| `config_url` | Lädt eine Anfangskonfiguration von einer JSON-URL. Siehe [Anfangskonfiguration](#initial-configuration). |

Unterstützte URL-Themen sind `chrome`, `xcode`, `ayu-light`, `dracula`, `monokai`, `ayu-mirage`, `one-light`, `one-dark` und `github-dark`.

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

Mit `files=0&preview=0` blenden Sie beide Funktionen ausdrücklich aus. URL-Optionen werden beim Laden des iframes gelesen; Text und Aussehen des Editors konfigurieren Sie nach dem Verbinden mit `send()`.

## <a name="connection-and-custom-origins"></a>Verbindung und eigene Origins

`new SpckEditor(iframeOrSelector, origin?)` verwendet standardmäßig den Editor-Origin `https://embed.spck.io`. Wenn Sie den Editor selbst hosten, übergeben Sie den Origin des iframes einschließlich Schema und Port, ohne URL-Pfad:

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

Der iframe muss einen Build des eingebetteten Editors ausliefern. Das zweite Konstruktorargument gibt den Origin des **Editors** an; der Projektspeicher wird separat nach dem Origin der **übergeordneten Seite** getrennt.

`connect()` macht standardmäßig 20 Versuche im Abstand von 500 Millisekunden. Es wird mit `{ tries }` erfüllt, sobald der Editor initialisiert und die Anfangskonfiguration angewendet ist. Es wird abgelehnt, wenn die Verbindungsversuche oder die Initialisierung fehlschlagen. Wenn Sie den iframe neu laden oder ersetzen, erstellen Sie einen Wrapper für den neuen iframe und verbinden Sie sich erneut.

## <a name="projects-and-files"></a>Projekte und Dateien

Alle Eigenschaften in `send()` sind optional. Das Promise wird mit `{ success: true }` erfüllt, sobald die angeforderten Vorgänge abgeschlossen sind, oder mit einem `Error` abgelehnt, wenn die Verarbeitung fehlschlägt. Eine Nachricht kann gleichzeitig ein Projekt erstellen, Dateien schreiben, Tabs öffnen und den Editor konfigurieren.

| Eigenschaft | Typ | Bedeutung |
| --- | --- | --- |
| `project` | `string` | Erstellt oder öffnet dieses Projekt. Wenn `appendFiles` fehlt oder `false` ist, werden die vorhandenen Dateien ersetzt. |
| `appendFiles` | `boolean` | Bei einem benannten Projekt behält `true` die vorhandenen Dateien und schreibt oder überschreibt nur die angegebenen Pfade. |
| `files` | `{ path, text?, url? }[]` | Schreibt Dateien in das aktuelle oder das benannte Projekt und legt übergeordnete Ordner nach Bedarf an. |
| `open` | `string` oder `string[]` | Öffnet eine projektrelative Datei oder legt die Tab-Liste fest und aktiviert die erste Datei im Array. Ein leeres Array lässt die Tabs unverändert. |
| `clearProjects` | `boolean` oder `string[]` | `true` löscht die Projekte dieses übergeordneten Origins; ein Array löscht nur die genannten Projekte. |
| `editor` | `object` | Aktualisiert den aktiven Editor-Puffer und die Einstellungen. Siehe [Editor-Einstellungen](#editor-settings). |

### <a name="create-a-web-project"></a>Ein Webprojekt erstellen

Mit `files=1&preview=1` in der iframe-URL liefert dieses Beispiel eine HTML-Einstiegsseite, CSS und JavaScript. Über das Ausführen-Steuerelement des Editors zeigen Sie eine Vorschau des Projekts an.

```javascript
await editor.send({
  project: 'web-demo',
  files: [
    {
      path: 'index.html',
      text: '<!doctype html><html><head><link rel="stylesheet" href="style.css"></head><body><h1 id="greeting"></h1><script src="index.js"></script></body></html>'
    },
    { path: 'style.css', text: 'body { font-family: sans-serif; padding: 2rem; }' },
    { path: 'index.js', text: 'document.getElementById("greeting").textContent = "Hello!";' }
  ],
  open: ['index.html', 'index.js', 'style.css']
});
```

Der HTML-String oben gehört in ein JavaScript-Modul oder eine externe Skriptdatei. Wenn Sie ihn in ein HTML-Element `<script>` setzen, maskieren Sie das enthaltene schließende Tag als `<\/script>`, damit der Browser das äußere Skript nicht vorzeitig beendet.

### <a name="update-files-without-replacing-the-project"></a>Dateien aktualisieren, ohne das Projekt zu ersetzen

```javascript
await editor.send({
  project: 'web-demo',
  appendFiles: true,
  files: [{ path: 'src/helpers.js', text: 'export const double = n => n * 2;' }],
  open: 'src/helpers.js'
});

// Open another existing file without writing files or replacing the project.
await editor.send({ open: 'index.js' });
```

Fehlt `project`, schreiben Dateivorgänge in das aktive Projekt, ohne es zu ersetzen. Gibt es für diesen übergeordneten Origin kein aktives Projekt, erstellt der Editor für Datei- und Öffnen-Anfragen `main`. Ein Projektname ohne Dateien und ohne `appendFiles: true` ersetzt dieses Projekt trotzdem; verwenden Sie also `appendFiles: true`, um ein Projekt erneut zu öffnen, das Sie behalten möchten.

### <a name="load-a-file-from-a-url"></a>Eine Datei von einer URL laden

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

Der Editor-iframe ruft die URL ab. Liegt sie auf einem anderen Origin, muss die Antwort den Zugriff vom Origin des Editors per CORS erlauben. Sind sowohl `url` als auch `text` angegeben, haben die abgerufenen Inhalte Vorrang.

### <a name="storage-and-paths"></a>Speicher und Pfade

Projekte werden im Browser-Dateisystem des Editors unter einem eigenen Stammverzeichnis für jeden übergeordneten Origin gespeichert, einschließlich Schema und Port. Verschiedene Origins überschreiben gleichnamige Projekte der jeweils anderen nicht. Einbettungen auf demselben übergeordneten Origin teilen sich diesen Speicher; verwenden Sie daher für unabhängige Beispiele unterschiedliche Projektnamen. Ob Daten über Besuche hinweg erhalten bleiben, hängt von den Speichereinstellungen des Browsers ab.

`files[].path` und `open` sind projektrelative Eingaben wie `src/index.js`. Absolute Pfade, URL-Schemata, Backslashes und Pfadsegmente `..` werden abgelehnt. Ereignisse und `get('currentFile')` geben dagegen vollständige interne Pfade zurück. Behandeln Sie diese Pfade als Kennungen; wandeln Sie sie in projektrelative Pfade um, bevor Sie sie wieder als Eingaben senden.

Die aktualisierte Implementierung verwendet neue Stammverzeichnisse pro Origin. Projekte, die ältere Builds im gemeinsamen Stammverzeichnis angelegt haben, werden nicht automatisch migriert.

### <a name="clear-projects"></a>Projekte löschen

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

Diese Vorgänge löschen gespeicherte Projektdateien. Keine der beiden Formen löscht die Projekte eines anderen übergeordneten Origins.

## <a name="editor-settings"></a>Editor-Einstellungen

```javascript
await editor.send({
  editor: {
    mode: 'javascript',
    text: 'const answer = 42;\nconsole.log(answer);',
    fontSize: '16px',
    tabSize: 2,
    gutter: false,
    theme: 'dracula',
    position: { row: 1, column: 0 }
  }
});
```

| Einstellung | Typ | Bedeutung |
| --- | --- | --- |
| `mode` | `string` | Ace-Sprachmodus, etwa `javascript`, `typescript`, `html`, `css`, `json` oder `markdown`. |
| `text` | `string` | Ersetzt den aktiven Puffer; `''` leert ihn. Dabei wird keine Projektdatei geschrieben und kein `textChange` ausgelöst. Verwenden Sie `files`, um gespeicherte Dateiinhalte zu schreiben. |
| `fontSize` | `string` | Schriftgröße, etwa `14px`. |
| `tabSize` | `number` | Positive Einrückungsgröße, etwa `2` oder `4`. |
| `gutter` | `boolean` | Blendet Zeilennummern ein oder aus; `false` wird unterstützt. |
| `theme` | `string` | Ändert das Thema des Editors. |
| `position` | `{ row, column }` | Setzt den Cursor und scrollt zu dieser Zeile. Beide Koordinaten beginnen bei null. |

Einstellungen werden nach dem Erstellen und Öffnen von Dateien angewendet. Enthält eine Nachricht sowohl `open` als auch `editor.text`, betrifft die Textersetzung den neu geöffneten Puffer. Lesen Sie ihn ausdrücklich mit `getText()` aus, wenn Ihre Host-Oberfläche das Ergebnis einer programmatischen Textänderung braucht.

## <a name="read-editor-state"></a>Editor-Zustand lesen

| Methode | Erfüllter Wert |
| --- | --- |
| `getText()` | Text des aktiven Puffers. |
| `getMode()` | Name des Sprachmodus. |
| `getTheme()` | Name des Themas. |
| `getTabSize()` | Tab-Größe als Zahl. |
| `getPosition()` | `{ row, column }`, mit Koordinaten ab null. |
| `get('currentFile')` | Vollständiger interner Pfad der aktiven Datei, oder kein Pfad bei einer leeren Sitzung. |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

Das generische `get()` akzeptiert außerdem `text`, `mode`, `theme`, `tabSize` und `position`. Nicht unterstützte Eigenschaftsnamen werden mit einem Fehler abgelehnt.

## <a name="subscribe-to-events"></a>Ereignisse abonnieren

Übergeben Sie an `on()` nur die Handler, die Sie brauchen. Jeder neue Handler ersetzt den vorherigen Handler für dasselbe Ereignis; Handler für andere Ereignisse bleiben registriert.

| Ereignis | Callback-Argumente |
| --- | --- |
| `textChange` | `(text, path)`; der vollständige aktive Puffer und sein vollständiger interner Pfad, oder `null` bei einer leeren Sitzung. |
| `positionChange` | `({ row, column })`. |
| `selectionChange` | `({ selectedText, selectionRanges })`; jeder Bereich hat die Positionen `start` und `end`. |
| `fileOpen` | `(path)`; ein vollständiger interner Pfad als String, kein Dateiobjekt. |
| `projectOpen` | `(project)`; ein Projektobjekt mit der Eigenschaft `dir`, kein String mit dem Projektnamen. |
| `projectClose` | Keine Argumente. |
| `focus` | Keine Argumente. |
| `blur` | Keine Argumente. |

Dieses Beispiel wandelt ein Dateiereignis in einen relativen Pfad um und zeigt markierten Text an. Registrieren Sie es vor `connect()`, um auch Ereignisse beim Start zu erfassen.

```javascript
let projectDir = '';

editor.on({
  projectOpen: (project) => { projectDir = project.dir; },
  projectClose: () => { projectDir = ''; },
  fileOpen: (path) => {
    const prefix = projectDir + '/';
    const relativePath = projectDir && path.startsWith(prefix)
      ? path.slice(prefix.length)
      : path;
    console.log('Opened:', relativePath);
  },
  positionChange: ({ row, column }) => {
    console.log(`Line ${row + 1}, column ${column + 1}`);
  },
  selectionChange: ({ selectedText, selectionRanges }) => {
    console.log('Selection:', selectedText, selectionRanges);
  }
});
```

`textChange` meldet interaktive Änderungen, keine Bestätigung, dass eine Datei gespeichert wurde. Ein Handler läuft synchron im Host, sobald seine Nachricht eintrifft; entprellen Sie aufwendige Arbeit auf der Host-Seite, etwa das Senden von Änderungen an Ihren Server.

## <a name="initial-configuration"></a>Anfangskonfiguration

Mit `config_url` lädt der iframe beim Start automatisch eine JSON-Nachricht, statt dass Sie das Anfangsprojekt aus dem JavaScript Ihres Hosts senden. Ein einfacher iframe funktioniert dann ohne Wrapper und ohne Aufruf von `connect()`. Das JSON akzeptiert dieselben Eigenschaften wie `send()`:

```json
{
  "project": "configured-demo",
  "appendFiles": true,
  "files": [
    { "path": "index.js", "text": "console.log('Configured demo');" }
  ],
  "open": "index.js",
  "editor": { "fontSize": "14px", "tabSize": 2 }
}
```

Bauen Sie die iframe-URL mit `URLSearchParams` auf, damit die Konfigurations-URL korrekt kodiert wird:

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

Die JSON-URL muss für den Editor-iframe lesbar sein, einschließlich einer gegebenenfalls nötigen CORS-Freigabe. Ihr `project` hat Vorrang vor dem Abfrageparameter `project` des iframes. Liefert keines von beiden einen Namen, heißt das Anfangsprojekt `main`. Die Anfangskonfiguration behält standardmäßig vorhandene Dateien (`appendFiles: true`); setzen Sie `appendFiles: false` ausdrücklich, um beim Laden ein frisches Projekt zu erhalten. Ein späteres `send({ project: ... })` ersetzt dagegen standardmäßig.

## <a name="troubleshooting"></a>Fehlerbehebung

- **Verbindung schlägt fehl:** Prüfen Sie, ob der iframe einen Embed-Build geladen hat, ob der Origin im Konstruktor genau mit seinem Origin übereinstimmt und ob der Browser `MessageChannel` unterstützt. Erlauben Sie mehr Versuche, wenn das Laden länger dauert als das Standard-Wiederholungsfenster.
- **Das Warten auf `send()` hängt oder Ereignisargumente fehlen:** Verwenden Sie den aktualisierten iframe und Wrapper zusammen. Ältere Builds bestätigen Konfigurationsanfragen nicht und senden inkompatible Ereignisdaten.
- **Dateien verschwinden nach dem Öffnen eines Projekts:** Geben Sie `appendFiles: true` mit, wenn Sie einen vorhandenen Projektnamen senden.
- **Öffnen einer Datei schlägt fehl:** Verwenden Sie ihren projektrelativen Pfad einschließlich Ordnern, und warten Sie zuerst auf die Anfrage, die sie erstellt.
- **Entfernte Dateien oder Konfiguration werden nicht geladen:** Prüfen Sie die URL und die CORS-Freigaben vom Origin des iframes aus, nicht nur von Ihrer Host-Seite.
- **Das Setzen von Text aktualisiert die Vorschau im Host nicht:** `editor.text` löst kein Ereignis aus; aktualisieren Sie Ihre Host-Oberfläche mit `await editor.getText()`, nachdem `send()` erfüllt ist.
