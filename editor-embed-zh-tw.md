# 嵌入編輯器

將 Spck Editor 放進 iframe，即可製作可編輯的範例、教學或程式碼工具。`SpckEditor` 包裝器透過 `postMessage` 與 iframe 溝通，因此您的頁面不需要存取 iframe 的 DOM。

- 原始碼與 TypeScript 型別：[spckio/spck-embed](https://github.com/spckio/spck-embed)。請搭配目前版本的編輯器使用目前版本的包裝器；`spck-embed@0.2.0` 等舊版本有事件和 promise 方面的錯誤。
- 嵌入式編輯器不會自動開啟[螢幕閱讀器模式](./screen-reader-support#screen-reader-limitations)。

## <a name="quick-start"></a>快速開始

這個頁面會建立一個編輯器、設定其文字，並顯示每次編輯的結果。請從網頁伺服器提供此頁面（不要使用 `file://`）。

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

- 請在 `connect()` 之前用 `on()` 註冊處理常式，才能接收啟動時的事件。
- 呼叫其他方法前請先 await `connect()`；當下一步需要等它完成時，也請 await `send()`。兩者都會回傳 promise，不支援回呼函式。

## <a name="loading-the-wrapper"></a>載入包裝器

**純 HTML：** 如上例載入託管的指令碼。它會定義全域的 `SpckEditor`。

**打包工具：** 從包裝器存放庫的本機副本安裝：

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

接著在瀏覽器中執行的程式碼裡使用其具名匯出：

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

也支援 CommonJS：`const { SpckEditor } = require('spck-embed')`。可以傳入現有 iframe 的選擇器，或直接傳入 iframe 元素。

## <a name="iframe-url-options"></a>Iframe URL 選項

| 參數 | 行為 |
| --- | --- |
| `files` | 有此參數時顯示檔案選單，除非其值為 `0`。省略時隱藏。 |
| `preview` | 有此參數時啟用執行/預覽控制項，除非其值為 `0`。省略時隱藏。 |
| `touch` | 只有在值為 `1` 時才啟用觸控模式。 |
| `theme` | 選擇初始主題。 |
| `project` | 設定初始專案名稱；預設為 `main`。 |
| `config_url` | 從 JSON URL 載入初始設定。請參閱[初始設定](#initial-configuration)。 |

URL 支援的主題有 `chrome`、`xcode`、`ayu-light`、`dracula`、`monokai`、`ayu-mirage`、`one-light`、`one-dark` 和 `github-dark`。

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

使用 `files=0&preview=0` 可明確隱藏這兩項功能。URL 選項會在 iframe 載入時讀取；編輯器的文字和外觀請在連線後用 `send()` 設定。

## <a name="connection-and-custom-origins"></a>連線與自訂來源

`new SpckEditor(iframeOrSelector, origin?)` 預設使用編輯器來源 `https://embed.spck.io`。自行託管編輯器時，請傳入 iframe 的來源，包含通訊協定和連接埠，但不含 URL 路徑：

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

iframe 必須提供嵌入式編輯器的建置版本。建構函式的第二個參數指定的是**編輯器**的來源；專案儲存空間則另外依**父頁面**的來源區分。

`connect()` 預設嘗試 20 次，每次間隔 500 毫秒。編輯器初始化完成並套用初始設定後，它會以 `{ tries }` 解析。若連線嘗試失敗或初始化失敗，則會拒絕。若您讓 iframe 導覽到其他頁面或替換了 iframe，請為新的 iframe 建立包裝器並重新連線。

## <a name="projects-and-files"></a>專案與檔案

`send()` 中的所有屬性都是選用的。所要求的操作完成後，其 promise 會以 `{ success: true }` 解析；處理失敗時則以 `Error` 拒絕。一則訊息可以同時建立專案、寫入檔案、開啟分頁並設定編輯器。

| 屬性 | 型別 | 意思 |
| --- | --- | --- |
| `project` | `string` | 建立或開啟此專案。省略 `appendFiles` 或設為 `false` 時，會取代其現有檔案。 |
| `appendFiles` | `boolean` | 指定專案名稱時，`true` 會保留現有檔案，只寫入或覆寫所提供的路徑。 |
| `files` | `{ path, text?, url? }[]` | 在目前或指定的專案中寫入檔案，並視需要建立上層資料夾。 |
| `open` | `string` 或 `string[]` | 開啟相對於專案的檔案，或設定分頁清單並啟用陣列中的第一個檔案。空陣列不會改變分頁。 |
| `clearProjects` | `boolean` 或 `string[]` | `true` 會清除此父頁面來源的專案；陣列則只刪除所列名稱的專案。 |
| `editor` | `object` | 更新使用中的編輯器緩衝區和設定。請參閱[編輯器設定](#editor-settings)。 |

### <a name="create-a-web-project"></a>建立網頁專案

在 iframe URL 中加上 `files=1&preview=1` 後，此範例會提供 HTML 入口頁面、CSS 和 JavaScript。使用編輯器的執行控制項即可預覽專案。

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

上面的 HTML 字串應放在 JavaScript 模組或外部指令碼檔案中。若放在 HTML 的 `<script>` 元素內，請將其中的結束標籤跳脫為 `<\/script>`，以免瀏覽器提前結束外層的指令碼。

### <a name="update-files-without-replacing-the-project"></a>更新檔案而不取代專案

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

省略 `project` 時，寫入檔案會使用目前使用中的專案，且不會取代它。若此父頁面來源沒有使用中的專案，編輯器會為檔案/開啟請求建立 `main`。若提供專案名稱但沒有檔案，也沒有 `appendFiles: true`，仍會取代該專案；因此若要重新開啟想保留的專案，請使用 `appendFiles: true`。

### <a name="load-a-file-from-a-url"></a>從 URL 載入檔案

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

URL 由編輯器 iframe 擷取。若為跨來源請求，回應必須透過 CORS 允許編輯器的來源存取。若同時提供 `url` 和 `text`，則以擷取到的內容為準。

### <a name="storage-and-paths"></a>儲存空間與路徑

專案儲存在編輯器的瀏覽器檔案系統中，每個父頁面來源（包含通訊協定和連接埠）各有一個根目錄。不同來源的同名專案不會互相覆寫。同一個父頁面來源上的嵌入會共用這個儲存空間，因此獨立的範例請使用不同的專案名稱。資料能否在多次造訪之間保留，取決於瀏覽器的儲存設定。

`files[].path` 和 `open` 是相對於專案的輸入，例如 `src/index.js`。絕對路徑、URL 通訊協定、反斜線和 `..` 路徑片段都會被拒絕。事件和 `get('currentFile')` 則會回傳完整的內部路徑。請將這些路徑視為識別碼；要當作輸入傳回之前，請先轉換成相對於專案的路徑。

更新後的實作改用新的依來源區分的根目錄。舊版建置在共用根目錄中建立的專案不會自動遷移。

### <a name="clear-projects"></a>清除專案

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

這些操作會刪除已儲存的專案檔案。兩種形式都不會刪除其他父頁面來源的專案。

## <a name="editor-settings"></a>編輯器設定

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

| 設定 | 型別 | 意思 |
| --- | --- | --- |
| `mode` | `string` | Ace 語言模式，例如 `javascript`、`typescript`、`html`、`css`、`json` 或 `markdown`。 |
| `text` | `string` | 取代使用中的緩衝區；`''` 會清空它。這不會寫入專案檔案，也不會發出 `textChange`。若要寫入儲存的檔案內容，請使用 `files`。 |
| `fontSize` | `string` | 字型大小，例如 `14px`。 |
| `tabSize` | `number` | 正數的縮排大小，例如 `2` 或 `4`。 |
| `gutter` | `boolean` | 顯示或隱藏行號；支援 `false`。 |
| `theme` | `string` | 變更編輯器主題。 |
| `position` | `{ row, column }` | 移動游標並捲動到該列。兩個座標都從零開始。 |

設定會在建立和開啟檔案之後套用。若一則訊息同時包含 `open` 和 `editor.text`，取代的文字會作用在新開啟的緩衝區上。若您的主頁面介面需要程式化更新文字後的結果，請用 `getText()` 明確讀取。

## <a name="read-editor-state"></a>讀取編輯器狀態

| 方法 | 解析值 |
| --- | --- |
| `getText()` | 使用中緩衝區的文字。 |
| `getMode()` | 語言模式名稱。 |
| `getTheme()` | 主題名稱。 |
| `getTabSize()` | Tab 大小的數字。 |
| `getPosition()` | `{ row, column }`，使用從零開始的座標。 |
| `get('currentFile')` | 使用中檔案的完整內部路徑；空白工作階段則沒有路徑。 |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

通用的 `get()` 也接受 `text`、`mode`、`theme`、`tabSize` 和 `position`。不支援的屬性名稱會以錯誤拒絕。

## <a name="subscribe-to-events"></a>訂閱事件

只需將需要的處理常式傳給 `on()`。每個新的處理常式會取代同一事件先前的處理常式；其他事件的處理常式則保持註冊。

| 事件 | 回呼參數 |
| --- | --- |
| `textChange` | `(text, path)`；完整的使用中緩衝區及其完整內部路徑，空白工作階段則為 `null`。 |
| `positionChange` | `({ row, column })`。 |
| `selectionChange` | `({ selectedText, selectionRanges })`；每個範圍都有 `start` 和 `end` 位置。 |
| `fileOpen` | `(path)`；完整內部路徑的字串，而不是檔案物件。 |
| `projectOpen` | `(project)`；具有 `dir` 屬性的專案物件，而不是專案名稱字串。 |
| `projectClose` | 沒有參數。 |
| `focus` | 沒有參數。 |
| `blur` | 沒有參數。 |

此範例將檔案事件轉換為相對路徑，並顯示選取的文字。請在 `connect()` 之前註冊，才能一併接收啟動時的事件。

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

`textChange` 回報的是互動式編輯，而不是檔案儲存的確認。訊息抵達時，處理常式會在主頁面上同步執行；成本較高的主頁面工作（例如將編輯內容傳送到您的伺服器）請加上防抖動處理。

## <a name="initial-configuration"></a>初始設定

使用 `config_url` 可在 iframe 啟動時自動載入一則 JSON 訊息，而不必從主頁面的 JavaScript 傳送初始專案。單純的 iframe 即可運作，不需要包裝器，也不需要呼叫 `connect()`。此 JSON 接受與 `send()` 相同的屬性：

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

請用 `URLSearchParams` 組出 iframe URL，讓設定 URL 能正確編碼：

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

JSON URL 必須能被編輯器 iframe 讀取，包括所需的 CORS 權限。其中的 `project` 優先於 iframe 的 `project` 查詢參數。若兩者都沒有提供名稱，初始專案為 `main`。初始設定預設會保留現有檔案（`appendFiles: true`）；若要在載入時使用全新的專案，請明確設定 `appendFiles: false`。相較之下，之後的 `send({ project: ... })` 預設會取代專案。

## <a name="troubleshooting"></a>疑難排解

- **連線失敗：** 請確認 iframe 載入的是嵌入式建置版本、建構函式的來源與其來源完全相符，且瀏覽器支援 `MessageChannel`。若載入時間超過預設的重試時間，請增加嘗試次數。
- **await `send()` 卡住或事件參數缺漏：** 請一併使用更新後的 iframe 和包裝器。舊版建置不會確認設定請求，且會傳送不相容的事件資料。
- **開啟專案後檔案消失：** 傳送現有專案名稱時，請加上 `appendFiles: true`。
- **無法開啟檔案：** 請使用包含資料夾在內的相對於專案的路徑，並先 await 建立該檔案的請求。
- **遠端檔案或設定無法載入：** 請從 iframe 的來源驗證 URL 和 CORS 權限，而不只是從您的主頁面驗證。
- **設定文字後主頁面的預覽沒有更新：** `editor.text` 不會發出通知；請在 `send()` 解析後，用 `await editor.getText()` 更新您的主頁面介面。
