# Integrar el editor

Coloca Spck Editor en un iframe para crear ejemplos editables, tutoriales o herramientas de código. El wrapper `SpckEditor` se comunica con el iframe mediante `postMessage`, así que tu página no necesita acceder a su DOM.

- Código fuente y tipos de TypeScript: [spckio/spck-embed](https://github.com/spckio/spck-embed). Usa el wrapper actual con el editor actual; las versiones antiguas, como `spck-embed@0.2.0`, tienen errores en los eventos y las promesas.
- El editor integrado no activa automáticamente el [modo de lector de pantalla](./screen-reader-support#screen-reader-limitations).

## <a name="quick-start"></a>Inicio rápido

Esta página crea un editor, establece su texto y muestra cada edición. Sírvela desde un servidor web (no desde `file://`).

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

- Registra los manejadores con `on()` antes de `connect()` para capturar los eventos de arranque.
- Espera a `connect()` antes de hacer otras llamadas, y espera a `send()` cuando el siguiente paso dependa de ello. Ambos devuelven promesas; no se admiten callbacks.

## <a name="loading-the-wrapper"></a>Cargar el wrapper

**HTML simple:** carga el script alojado como arriba. Define un `SpckEditor` global.

**Bundlers:** instala el wrapper desde una copia local de su repositorio:

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

Después usa su exportación con nombre en código que se ejecute en el navegador:

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

CommonJS también funciona: `const { SpckEditor } = require('spck-embed')`. Pasa un selector de un iframe existente o el propio elemento iframe.

## <a name="iframe-url-options"></a>Opciones de la URL del iframe

| Parámetro | Comportamiento |
| --- | --- |
| `files` | Muestra el menú de archivos si está presente, salvo que su valor sea `0`. Oculto si se omite. |
| `preview` | Activa los controles de ejecución y vista previa si está presente, salvo que su valor sea `0`. Ocultos si se omite. |
| `touch` | Activa el modo táctil solo si su valor es `1`. |
| `theme` | Selecciona el tema inicial. |
| `project` | Establece el nombre del proyecto inicial; por defecto, `main`. |
| `config_url` | Carga una configuración inicial desde una URL JSON. Consulta [Configuración inicial](#initial-configuration). |

Los temas admitidos en la URL son `chrome`, `xcode`, `ayu-light`, `dracula`, `monokai`, `ayu-mirage`, `one-light`, `one-dark` y `github-dark`.

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

Usa `files=0&preview=0` para ocultar explícitamente ambas funciones. Las opciones de la URL se leen cuando se carga el iframe; configura el texto y la apariencia del editor con `send()` después de conectarte.

## <a name="connection-and-custom-origins"></a>Conexión y orígenes personalizados

`new SpckEditor(iframeOrSelector, origin?)` usa por defecto el origen del editor `https://embed.spck.io`. Si alojas el editor tú mismo, pasa el origen del iframe, con su esquema y su puerto, sin ruta de URL:

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

El iframe debe servir una compilación del editor integrado. El segundo argumento del constructor identifica el origen **del editor**; el almacenamiento de los proyectos se separa según el origen **de la página padre**.

`connect()` hace por defecto 20 intentos, con 500 milisegundos entre ellos. Se resuelve con `{ tries }` cuando el editor está inicializado y se ha aplicado la configuración inicial. Se rechaza si fallan los intentos de conexión o la inicialización. Si navegas a otra página en el iframe o lo sustituyes, crea un wrapper para el nuevo iframe y vuelve a conectarte.

## <a name="projects-and-files"></a>Proyectos y archivos

Todas las propiedades de `send()` son opcionales. Su promesa se resuelve con `{ success: true }` cuando terminan las operaciones solicitadas, o se rechaza con un `Error` si falla el procesamiento. Un mismo mensaje puede crear un proyecto, escribir archivos, abrir pestañas y configurar el editor.

| Propiedad | Tipo | Significado |
| --- | --- | --- |
| `project` | `string` | Crea o abre este proyecto. Si `appendFiles` se omite o es `false`, sustituye sus archivos existentes. |
| `appendFiles` | `boolean` | Con un proyecto con nombre, `true` conserva los archivos existentes y solo escribe o sobrescribe las rutas indicadas. |
| `files` | `{ path, text?, url? }[]` | Escribe archivos en el proyecto actual o en el indicado, y crea las carpetas padre que hagan falta. |
| `open` | `string` o `string[]` | Abre un archivo relativo al proyecto, o establece la lista de pestañas y activa el primer archivo del array. Un array vacío no cambia las pestañas. |
| `clearProjects` | `boolean` o `string[]` | `true` borra los proyectos de este origen padre; un array elimina solo los proyectos indicados. |
| `editor` | `object` | Actualiza el búfer activo del editor y sus ajustes. Consulta [Ajustes del editor](#editor-settings). |

### <a name="create-a-web-project"></a>Crear un proyecto web

Con `files=1&preview=1` en la URL del iframe, este ejemplo proporciona una página HTML de entrada, CSS y JavaScript. Usa el control de ejecución del editor para previsualizar el proyecto.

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

La cadena HTML de arriba debe ir en un módulo JavaScript o en un archivo de script externo. Si la colocas dentro de un elemento `<script>` de HTML, escapa la etiqueta de cierre incrustada como `<\/script>` para que el navegador no termine antes de tiempo el script exterior.

### <a name="update-files-without-replacing-the-project"></a>Actualizar archivos sin sustituir el proyecto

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

Si se omite `project`, los archivos se escriben en el proyecto activo y no lo sustituyen. Si no hay ningún proyecto activo para este origen padre, el editor crea `main` para las solicitudes de archivos y de apertura. Indicar un nombre de proyecto sin archivos y sin `appendFiles: true` sigue sustituyendo ese proyecto, así que usa `appendFiles: true` para volver a abrir un proyecto que quieras conservar.

### <a name="load-a-file-from-a-url"></a>Cargar un archivo desde una URL

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

El iframe del editor descarga la URL. Si es de otro origen, la respuesta debe permitir el acceso desde el origen del editor mediante CORS. Si se indican tanto `url` como `text`, prevalece el contenido descargado.

### <a name="storage-and-paths"></a>Almacenamiento y rutas

Los proyectos se guardan en el sistema de archivos del navegador del editor, bajo una raíz para cada origen padre, con su esquema y su puerto. Los distintos orígenes no se sobrescriben entre sí los proyectos con el mismo nombre. Las integraciones del mismo origen padre comparten este almacenamiento, así que usa nombres de proyecto distintos para ejemplos independientes. La configuración de almacenamiento del navegador determina si los datos se conservan entre visitas.

`files[].path` y `open` reciben rutas relativas al proyecto, como `src/index.js`. Se rechazan las rutas absolutas, los esquemas de URL, las barras invertidas y los segmentos de ruta `..`. En cambio, los eventos y `get('currentFile')` devuelven rutas internas completas. Trátalas como identificadores y conviértelas en rutas relativas al proyecto antes de volver a enviarlas como entrada.

La implementación actualizada usa nuevas raíces por origen. Los proyectos creados por compilaciones antiguas en la raíz compartida no se migran automáticamente.

### <a name="clear-projects"></a>Borrar proyectos

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

Estas operaciones eliminan los archivos de proyecto guardados. Ninguna de las dos formas elimina los proyectos de otro origen padre.

## <a name="editor-settings"></a>Ajustes del editor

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

| Ajuste | Tipo | Significado |
| --- | --- | --- |
| `mode` | `string` | Modo de lenguaje de Ace, como `javascript`, `typescript`, `html`, `css`, `json` o `markdown`. |
| `text` | `string` | Sustituye el búfer activo; `''` lo vacía. No escribe ningún archivo del proyecto ni emite `textChange`. Usa `files` para escribir el contenido guardado de los archivos. |
| `fontSize` | `string` | Tamaño de la fuente, como `14px`. |
| `tabSize` | `number` | Tamaño positivo de la sangría, como `2` o `4`. |
| `gutter` | `boolean` | Muestra u oculta los números de línea; se admite `false`. |
| `theme` | `string` | Cambia el tema del editor. |
| `position` | `{ row, column }` | Mueve el cursor y desplaza la vista hasta esa fila. Ambas coordenadas empiezan en cero. |

Los ajustes se aplican después de crear y abrir los archivos. Si un mensaje incluye tanto `open` como `editor.text`, el texto sustituye al del búfer recién abierto. Léelo explícitamente con `getText()` si la interfaz de tu página necesita el resultado de una actualización de texto por código.

## <a name="read-editor-state"></a>Leer el estado del editor

| Método | Valor resuelto |
| --- | --- |
| `getText()` | Texto del búfer activo. |
| `getMode()` | Nombre del modo de lenguaje. |
| `getTheme()` | Nombre del tema. |
| `getTabSize()` | Número del tamaño de tabulación. |
| `getPosition()` | `{ row, column }`, con coordenadas que empiezan en cero. |
| `get('currentFile')` | Ruta interna completa del archivo activo, o ninguna ruta en una sesión en blanco. |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

El `get()` genérico también acepta `text`, `mode`, `theme`, `tabSize` y `position`. Los nombres de propiedad no admitidos se rechazan con un error.

## <a name="subscribe-to-events"></a>Suscribirse a eventos

Pasa a `on()` solo los manejadores que necesites. Cada manejador nuevo sustituye al anterior del mismo evento; los manejadores de los demás eventos siguen registrados.

| Evento | Argumentos del callback |
| --- | --- |
| `textChange` | `(text, path)`; el búfer activo completo y su ruta interna completa, o `null` en una sesión en blanco. |
| `positionChange` | `({ row, column })`. |
| `selectionChange` | `({ selectedText, selectionRanges })`; cada rango tiene las posiciones `start` y `end`. |
| `fileOpen` | `(path)`; una cadena con la ruta interna completa, no un objeto de archivo. |
| `projectOpen` | `(project)`; un objeto de proyecto con una propiedad `dir`, no una cadena con el nombre del proyecto. |
| `projectClose` | Sin argumentos. |
| `focus` | Sin argumentos. |
| `blur` | Sin argumentos. |

Este ejemplo convierte un evento de archivo en una ruta relativa y muestra el texto seleccionado. Regístralo antes de `connect()` para capturar también los eventos de arranque.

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

`textChange` informa de las ediciones interactivas, no confirma que se haya guardado un archivo. Un manejador se ejecuta de forma síncrona en la página anfitriona cuando llega su mensaje; aplica debounce al trabajo costoso de la página, como enviar las ediciones a tu servidor.

## <a name="initial-configuration"></a>Configuración inicial

Usa `config_url` para cargar automáticamente un mensaje JSON cuando arranca el iframe, en lugar de enviar el proyecto inicial desde el JavaScript de tu página. Un iframe simple funciona sin el wrapper y sin llamar a `connect()`. El JSON acepta las mismas propiedades que `send()`:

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

Construye la URL del iframe con `URLSearchParams` para que la URL de configuración se codifique correctamente:

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

El iframe del editor debe poder leer la URL del JSON, con los permisos CORS que hagan falta. Su `project` prevalece sobre el parámetro de consulta `project` del iframe. Si ninguno indica un nombre, el proyecto inicial es `main`. La configuración inicial conserva por defecto los archivos existentes (`appendFiles: true`); establece `appendFiles: false` explícitamente para empezar con un proyecto nuevo al cargar. En cambio, un `send({ project: ... })` posterior sustituye el proyecto por defecto.

## <a name="troubleshooting"></a>Solución de problemas

- **La conexión falla:** comprueba que el iframe haya cargado una compilación integrable, que el origen del constructor coincida exactamente con el suyo y que el navegador admita `MessageChannel`. Permite más intentos si la carga tarda más que el periodo de reintentos por defecto.
- **Esperar a `send()` se queda colgado o faltan argumentos en los eventos:** usa juntos el iframe y el wrapper actualizados. Las compilaciones antiguas no confirman las solicitudes de configuración y envían datos de eventos incompatibles.
- **Los archivos desaparecen al abrir un proyecto:** incluye `appendFiles: true` al enviar el nombre de un proyecto existente.
- **No se puede abrir un archivo:** usa su ruta relativa al proyecto, con las carpetas, y espera antes a la solicitud que lo crea.
- **No se cargan los archivos remotos o la configuración:** comprueba la URL y los permisos CORS desde el origen del iframe, no solo desde tu página.
- **Establecer el texto no actualiza la vista previa de la página:** `editor.text` es silencioso; actualiza la interfaz de tu página con `await editor.getText()` cuando se resuelva `send()`.
