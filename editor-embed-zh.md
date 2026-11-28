# 嵌入编辑器

把 Spck Editor 放进 iframe，即可制作可编辑的示例、教程或代码工具。`SpckEditor` 包装器通过 `postMessage` 与 iframe 通信，因此您的页面无需访问 iframe 的 DOM。

- 源代码和 TypeScript 类型：[spckio/spck-embed](https://github.com/spckio/spck-embed)。请将最新的包装器与最新的编辑器搭配使用；`spck-embed@0.2.0` 等旧版本存在事件和 Promise 方面的缺陷。
- 嵌入式编辑器不会自动开启[屏幕阅读器模式](./screen-reader-support#screen-reader-limitations)。

## <a name="quick-start"></a>快速入门

下面的页面会创建一个编辑器，设置其文本，并显示每次编辑。请通过 Web 服务器提供该页面（不要用 `file://`）。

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

- 在 `connect()` 之前用 `on()` 注册处理程序，以便捕获启动期间的事件。
- 在其他调用之前先 await `connect()`；当下一步依赖其结果时，也要 await `send()`。两者都返回 Promise，不支持回调。

## <a name="loading-the-wrapper"></a>加载包装器

**纯 HTML：** 像上面那样加载托管的脚本。它会定义全局的 `SpckEditor`。

**打包工具：** 从包装器仓库的本地检出中安装它：

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

然后在浏览器中运行的代码里使用它的命名导出：

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

也可以使用 CommonJS：`const { SpckEditor } = require('spck-embed')`。可以传入现有 iframe 的选择器，也可以直接传入 iframe 元素。

## <a name="iframe-url-options"></a>iframe URL 选项

| 参数 | 行为 |
| --- | --- |
| `files` | 只要存在就显示文件菜单，除非其值为 `0`。省略时隐藏。 |
| `preview` | 只要存在就启用运行/预览控件，除非其值为 `0`。省略时隐藏。 |
| `touch` | 仅当其值为 `1` 时启用触控模式。 |
| `theme` | 选择初始主题。 |
| `project` | 设置初始项目名称；默认为 `main`。 |
| `config_url` | 从 JSON URL 加载初始配置。请参阅[初始配置](#initial-configuration)。 |

支持的 URL 主题有 `chrome`、`xcode`、`ayu-light`、`dracula`、`monokai`、`ayu-mirage`、`one-light`、`one-dark` 和 `github-dark`。

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

使用 `files=0&preview=0` 可明确隐藏这两项功能。URL 选项在 iframe 加载时读取；连接之后，请用 `send()` 配置编辑器的文本和外观。

## <a name="connection-and-custom-origins"></a>连接与自定义源

`new SpckEditor(iframeOrSelector, origin?)` 默认使用编辑器源 `https://embed.spck.io`。如果自行托管编辑器，请传入 iframe 的源，包括协议和端口，但不要包含 URL 路径：

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

iframe 必须提供嵌入式编辑器构建。构造函数的第二个参数标识的是**编辑器的**源；项目存储则按**父页面的**源单独划分。

`connect()` 默认尝试 20 次，每次间隔 500 毫秒。编辑器初始化完成并应用初始配置后，它会以 `{ tries }` 解析。如果连接尝试失败或初始化失败，它会拒绝。如果导航或替换了 iframe，请为新的 iframe 创建包装器并重新连接。

## <a name="projects-and-files"></a>项目与文件

`send()` 中的所有属性都是可选的。请求的操作完成后，它的 Promise 会以 `{ success: true }` 解析；处理失败时，则以 `Error` 拒绝。一条消息可以同时创建项目、写入文件、打开选项卡并配置编辑器。

| 属性 | 类型 | 含义 |
| --- | --- | --- |
| `project` | `string` | 创建或打开此项目。省略 `appendFiles` 或为 `false` 时，会替换项目中已有的文件。 |
| `appendFiles` | `boolean` | 对于指定的项目，`true` 会保留已有文件，只写入或覆盖所提供的路径。 |
| `files` | `{ path, text?, url? }[]` | 在当前项目或指定项目中写入文件，并按需创建父文件夹。 |
| `open` | `string` 或 `string[]` | 打开相对于项目的文件，或者设置选项卡列表并激活数组中的第一个文件。空数组不会改变选项卡。 |
| `clearProjects` | `boolean` 或 `string[]` | `true` 会清除此父页面源的所有项目；数组则只删除指定的项目。 |
| `editor` | `object` | 更新当前编辑器缓冲区和设置。请参阅[编辑器设置](#editor-settings)。 |

### <a name="create-a-web-project"></a>创建 Web 项目

在 iframe URL 中加入 `files=1&preview=1` 后，这个示例会提供 HTML 入口页面、CSS 和 JavaScript。使用编辑器的运行控件即可预览项目。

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

上面的 HTML 字符串应放在 JavaScript 模块或外部脚本文件中。如果把它放在 HTML 的 `<script>` 元素里，请把其中的结束标签转义为 `<\/script>`，以免浏览器提前结束外层脚本。

### <a name="update-files-without-replacing-the-project"></a>更新文件而不替换项目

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

省略 `project` 时，写入的文件会进入当前项目，且不会替换该项目。如果此父页面源还没有当前项目，编辑器会为文件写入或打开请求创建 `main`。提供项目名称但没有文件、且未设置 `appendFiles: true` 时，仍会替换该项目，因此要重新打开想保留的项目，请使用 `appendFiles: true`。

### <a name="load-a-file-from-a-url"></a>从 URL 加载文件

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

编辑器 iframe 会获取该 URL。如果是跨源请求，响应必须通过 CORS 允许编辑器的源访问。如果同时提供了 `url` 和 `text`，以获取到的内容为准。

### <a name="storage-and-paths"></a>存储与路径

项目存储在编辑器的浏览器文件系统中，每个父页面源（包括协议和端口）都有各自的根目录。不同的源不会互相覆盖同名项目。同一父页面源上的嵌入会共享此存储，因此相互独立的示例请使用不同的项目名称。数据能否在多次访问之间保留，取决于浏览器的存储设置。

`files[].path` 和 `open` 是相对于项目的输入，例如 `src/index.js`。绝对路径、URL 协议、反斜杠和 `..` 路径段都会被拒绝。事件和 `get('currentFile')` 返回的则是完整的内部路径。请把这些路径当作标识符；在作为输入发回之前，先把它们转换为相对于项目的路径。

更新后的实现使用新的按源划分的根目录。旧版构建在共享根目录中创建的项目不会自动迁移。

### <a name="clear-projects"></a>清除项目

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

这些操作会删除已存储的项目文件。两种写法都不会删除其他父页面源的项目。

## <a name="editor-settings"></a>编辑器设置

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

| 设置 | 类型 | 含义 |
| --- | --- | --- |
| `mode` | `string` | Ace 语言模式，例如 `javascript`、`typescript`、`html`、`css`、`json` 或 `markdown`。 |
| `text` | `string` | 替换当前缓冲区；`''` 会将其清空。这不会写入项目文件，也不会触发 `textChange`。要写入存储的文件内容，请使用 `files`。 |
| `fontSize` | `string` | 字体大小，例如 `14px`。 |
| `tabSize` | `number` | 正整数缩进大小，例如 `2` 或 `4`。 |
| `gutter` | `boolean` | 显示或隐藏行号；支持 `false`。 |
| `theme` | `string` | 更改编辑器主题。 |
| `position` | `{ row, column }` | 移动光标并滚动到该行。两个坐标都从零开始。 |

设置会在创建和打开文件之后应用。如果一条消息同时包含 `open` 和 `editor.text`，文本替换会作用于新打开的缓冲区。如果宿主界面需要以编程方式更新文本后的结果，请用 `getText()` 明确读取。

## <a name="read-editor-state"></a>读取编辑器状态

| 方法 | 解析值 |
| --- | --- |
| `getText()` | 当前缓冲区的文本。 |
| `getMode()` | 语言模式名称。 |
| `getTheme()` | 主题名称。 |
| `getTabSize()` | Tab 大小（数字）。 |
| `getPosition()` | `{ row, column }`，使用从零开始的坐标。 |
| `get('currentFile')` | 当前文件的完整内部路径；空白会话则没有路径。 |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

通用的 `get()` 还接受 `text`、`mode`、`theme`、`tabSize` 和 `position`。不支持的属性名会以错误拒绝。

## <a name="subscribe-to-events"></a>订阅事件

只需把需要的处理程序传给 `on()`。每个新处理程序都会替换同一事件之前的处理程序；其他事件的处理程序保持注册。

| 事件 | 回调参数 |
| --- | --- |
| `textChange` | `(text, path)`；当前缓冲区的完整内容及其完整内部路径，空白会话则为 `null`。 |
| `positionChange` | `({ row, column })`。 |
| `selectionChange` | `({ selectedText, selectionRanges })`；每个范围都有 `start` 和 `end` 位置。 |
| `fileOpen` | `(path)`；完整的内部路径字符串，而不是文件对象。 |
| `projectOpen` | `(project)`；带有 `dir` 属性的项目对象，而不是项目名称字符串。 |
| `projectClose` | 无参数。 |
| `focus` | 无参数。 |
| `blur` | 无参数。 |

这个示例把文件事件转换为相对路径，并显示选中的文本。请在 `connect()` 之前注册，以便同时捕获启动期间的事件。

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

`textChange` 报告的是交互式编辑，而不是文件保存确认。消息到达时，处理程序会在宿主页面上同步运行；对于开销较大的宿主端工作（例如把编辑内容发送到您的服务器），请做防抖处理。

## <a name="initial-configuration"></a>初始配置

使用 `config_url`，可以在 iframe 启动时自动加载一条 JSON 消息，而不必从宿主 JavaScript 发送初始项目。普通 iframe 即可使用，无需包装器，也无需调用 `connect()`。该 JSON 接受与 `send()` 相同的属性：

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

请用 `URLSearchParams` 构造 iframe URL，以便正确编码配置 URL：

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

编辑器 iframe 必须能够读取该 JSON URL，包括所需的 CORS 权限。其中的 `project` 优先于 iframe 的 `project` 查询参数。如果两者都未提供名称，初始项目为 `main`。初始配置默认保留已有文件（`appendFiles: true`）；如需在加载时得到全新的项目，请明确设置 `appendFiles: false`。相比之下，之后的 `send({ project: ... })` 默认会替换项目。

## <a name="troubleshooting"></a>故障排除

- **连接失败：** 检查 iframe 是否加载了嵌入式构建、构造函数中的源是否与其源完全一致，以及浏览器是否支持 `MessageChannel`。如果加载时间超过默认的重试时长，请增加尝试次数。
- **await `send()` 一直挂起，或事件参数缺失：** 请同时使用更新后的 iframe 和包装器。旧版构建不会确认配置请求，发送的事件数据也不兼容。
- **打开项目后文件消失：** 发送已有的项目名称时，请包含 `appendFiles: true`。
- **打开文件失败：** 使用它相对于项目的路径（包括文件夹），并先 await 创建该文件的请求。
- **远程文件或配置无法加载：** 从 iframe 的源（而不仅是宿主页面）验证 URL 和 CORS 权限。
- **设置文本后宿主预览没有更新：** `editor.text` 不会触发事件；请在 `send()` 解析后，用 `await editor.getText()` 更新宿主界面。
