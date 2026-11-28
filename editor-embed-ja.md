# エディターの埋め込み

Spck Editor を iframe に入れると、編集できるサンプル、チュートリアル、コード用ツールを作れます。`SpckEditor` ラッパーは `postMessage` で iframe とやり取りするため、ページから iframe の DOM にアクセスする必要はありません。

- ソースと TypeScript の型：[spckio/spck-embed](https://github.com/spckio/spck-embed)。最新のラッパーは最新のエディターと組み合わせて使ってください。`spck-embed@0.2.0` などの古いリリースには、イベントと Promise のバグがあります。
- 埋め込みエディターでは、[スクリーンリーダーモード](./screen-reader-support#screen-reader-limitations)は自動的にはオンになりません。

## <a name="quick-start"></a>クイックスタート

このページは、エディターを作成してテキストを設定し、編集のたびにその内容を表示します。（`file://` ではなく）ウェブサーバーから配信してください。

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

- 起動時のイベントを受け取るには、`connect()` の前に `on()` でハンドラーを登録します。
- ほかの呼び出しの前に `connect()` を await し、次の処理が結果に依存する場合は `send()` も await します。どちらも Promise を返します。コールバックには対応していません。

## <a name="loading-the-wrapper"></a>ラッパーの読み込み

**通常の HTML：** 上の例のように、ホストされているスクリプトを読み込みます。グローバルな `SpckEditor` が定義されます。

**バンドラー：** リポジトリをチェックアウトして、そこからラッパーをインストールします。

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

次に、ブラウザーで動くコードで、名前付きエクスポートを使います。

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

CommonJS も使えます：`const { SpckEditor } = require('spck-embed')`。既存の iframe のセレクター、または iframe 要素そのものを渡します。

## <a name="iframe-url-options"></a>iframe の URL オプション

| パラメーター | 動作 |
| --- | --- |
| `files` | 指定すると、値が `0` でない限りファイルメニューを表示します。省略すると非表示です。 |
| `preview` | 指定すると、値が `0` でない限り実行 / プレビューのコントロールを有効にします。省略すると非表示です。 |
| `touch` | 値が `1` の場合にだけ、タッチモードを有効にします。 |
| `theme` | 最初のテーマを選びます。 |
| `project` | 最初のプロジェクト名を設定します。デフォルトは `main` です。 |
| `config_url` | JSON の URL から初期設定を読み込みます。[初期設定](#initial-configuration)をご覧ください。 |

URL で指定できるテーマは `chrome`、`xcode`、`ayu-light`、`dracula`、`monokai`、`ayu-mirage`、`one-light`、`one-dark`、`github-dark` です。

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

両方の機能を明示的に非表示にするには、`files=0&preview=0` を使います。URL オプションは iframe の読み込み時に読み取られます。エディターのテキストや外観は、接続後に `send()` で設定してください。

## <a name="connection-and-custom-origins"></a>接続とカスタムオリジン

`new SpckEditor(iframeOrSelector, origin?)` は、デフォルトでエディターのオリジン `https://embed.spck.io` を使います。エディターを自分でホストする場合は、iframe のオリジンを、スキームとポートを含め、URL のパスなしで渡します。

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

iframe では、埋め込み用のエディタービルドを配信する必要があります。コンストラクターの 2 番目の引数は **エディターの** オリジンを示します。プロジェクトのストレージは、それとは別に **親ページの** オリジンごとに分けられます。

`connect()` のデフォルトは、500 ミリ秒間隔で 20 回の試行です。エディターが初期化され、初期設定が適用されると、`{ tries }` で resolve します。接続の試行や初期化に失敗すると reject します。iframe を遷移させたり置き換えたりした場合は、新しい iframe 用のラッパーを作成して、もう一度接続してください。

## <a name="projects-and-files"></a>プロジェクトとファイル

`send()` のプロパティはすべて省略できます。返される Promise は、要求した操作が完了すると `{ success: true }` で resolve し、処理に失敗すると `Error` で reject します。1 つのメッセージで、プロジェクトの作成、ファイルの書き込み、タブを開く操作、エディターの設定をまとめて行えます。

| プロパティ | 型 | 意味 |
| --- | --- | --- |
| `project` | `string` | このプロジェクトを作成するか、開きます。`appendFiles` を省略するか `false` にすると、既存のファイルを置き換えます。 |
| `appendFiles` | `boolean` | プロジェクト名を指定した場合、`true` にすると既存のファイルを残し、指定したパスだけを書き込むか上書きします。 |
| `files` | `{ path, text?, url? }[]` | 現在のプロジェクトまたは指定したプロジェクトにファイルを書き込みます。親フォルダーは必要に応じて作成されます。 |
| `open` | `string` または `string[]` | プロジェクトからの相対パスでファイルを開くか、タブの一覧を設定して配列の最初のファイルをアクティブにします。空の配列ではタブは変わりません。 |
| `clearProjects` | `boolean` または `string[]` | `true` にすると、この親オリジンのプロジェクトを消去します。配列を渡すと、指定したプロジェクトだけを削除します。 |
| `editor` | `object` | アクティブなエディターのバッファーと設定を更新します。[エディターの設定](#editor-settings)をご覧ください。 |

### <a name="create-a-web-project"></a>ウェブプロジェクトを作成する

iframe の URL に `files=1&preview=1` を付けた状態で、この例は HTML のエントリーページ、CSS、JavaScript を渡します。エディターの実行コントロールで、プロジェクトをプレビューできます。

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

上の HTML 文字列は、JavaScript モジュールか外部スクリプトファイルに書くものです。HTML の `<script>` 要素の中に置く場合は、埋め込まれた終了タグを `<\/script>` とエスケープしてください。そうしないと、ブラウザーが外側のスクリプトを途中で終了してしまいます。

### <a name="update-files-without-replacing-the-project"></a>プロジェクトを置き換えずにファイルを更新する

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

`project` を省略すると、ファイルの書き込みにはアクティブなプロジェクトが使われ、プロジェクトは置き換えられません。この親オリジンにアクティブなプロジェクトがない場合、ファイルの書き込みや open の要求に対して、エディターは `main` を作成します。ファイルを指定せず、`appendFiles: true` も付けずにプロジェクト名を渡すと、そのプロジェクトは置き換えられます。残しておきたいプロジェクトを開き直すときは、`appendFiles: true` を使ってください。

### <a name="load-a-file-from-a-url"></a>URL からファイルを読み込む

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

URL はエディターの iframe が取得します。クロスオリジンの場合、レスポンスは CORS でエディターのオリジンからのアクセスを許可している必要があります。`url` と `text` の両方を指定した場合は、取得した内容が優先されます。

### <a name="storage-and-paths"></a>ストレージとパス

プロジェクトは、エディターのブラウザー内ファイルシステムに、親オリジン（スキームとポートを含む）ごとのルートの下に保存されます。オリジンが異なれば、同じ名前のプロジェクトがお互いを上書きすることはありません。同じ親オリジンの埋め込みはこのストレージを共有するため、独立したサンプルにはそれぞれ別のプロジェクト名を使ってください。訪問をまたいでデータが残るかどうかは、ブラウザーのストレージ設定によって決まります。

`files[].path` と `open` には、`src/index.js` のようなプロジェクトからの相対パスを渡します。絶対パス、URL スキーム、バックスラッシュ、`..` を含むパスは拒否されます。一方、イベントと `get('currentFile')` は内部の完全なパスを返します。これらのパスは識別子として扱い、入力として送り返す前にプロジェクトからの相対パスに変換してください。

更新された実装では、オリジンごとの新しいルートを使います。以前のビルドで共有ルートに作成されたプロジェクトは、自動的には移行されません。

### <a name="clear-projects"></a>プロジェクトを消去する

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

これらの操作は、保存されているプロジェクトのファイルを削除します。どちらの形式でも、ほかの親オリジンのプロジェクトは削除されません。

## <a name="editor-settings"></a>エディターの設定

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

| 設定 | 型 | 意味 |
| --- | --- | --- |
| `mode` | `string` | Ace の言語モード（`javascript`、`typescript`、`html`、`css`、`json`、`markdown` など）。 |
| `text` | `string` | アクティブなバッファーを置き換えます。`''` で空にします。プロジェクトのファイルには書き込まず、`textChange` も発生しません。保存されるファイルの内容を書き込むには `files` を使います。 |
| `fontSize` | `string` | フォントサイズ（例：`14px`）。 |
| `tabSize` | `number` | 正の数のインデント幅（例：`2`、`4`）。 |
| `gutter` | `boolean` | 行番号を表示 / 非表示にします。`false` も使えます。 |
| `theme` | `string` | エディターのテーマを変更します。 |
| `position` | `{ row, column }` | カーソルを移動し、その行までスクロールします。どちらの座標も 0 から始まります。 |

設定は、ファイルの作成と、ファイルを開く処理の後に適用されます。メッセージに `open` と `editor.text` の両方が含まれる場合、テキストの置き換えは新しく開いたバッファーに対して行われます。プログラムでテキストを更新した結果がホストの UI で必要な場合は、`getText()` で明示的に読み取ってください。

## <a name="read-editor-state"></a>エディターの状態を読み取る

| メソッド | resolve される値 |
| --- | --- |
| `getText()` | アクティブなバッファーのテキスト。 |
| `getMode()` | 言語モードの名前。 |
| `getTheme()` | テーマの名前。 |
| `getTabSize()` | タブサイズの数値。 |
| `getPosition()` | 0 から始まる座標の `{ row, column }`。 |
| `get('currentFile')` | アクティブなファイルの内部の完全なパス。空のセッションではパスなし。 |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

汎用の `get()` には、`text`、`mode`、`theme`、`tabSize`、`position` も渡せます。対応していないプロパティ名を渡すと、エラーで reject します。

## <a name="subscribe-to-events"></a>イベントを購読する

`on()` には、必要なハンドラーだけを渡します。新しいハンドラーは、同じイベントの以前のハンドラーを置き換えます。ほかのイベントのハンドラーは登録されたままです。

| イベント | コールバックの引数 |
| --- | --- |
| `textChange` | `(text, path)`。アクティブなバッファー全体と、その内部の完全なパス（空のセッションでは `null`）。 |
| `positionChange` | `({ row, column })`。 |
| `selectionChange` | `({ selectedText, selectionRanges })`。各範囲には `start` と `end` の位置があります。 |
| `fileOpen` | `(path)`。ファイルオブジェクトではなく、内部の完全なパスの文字列。 |
| `projectOpen` | `(project)`。プロジェクト名の文字列ではなく、`dir` プロパティを持つプロジェクトオブジェクト。 |
| `projectClose` | 引数なし。 |
| `focus` | 引数なし。 |
| `blur` | 引数なし。 |

この例では、ファイルのイベントを相対パスに変換し、選択したテキストを表示します。起動時のイベントも受け取るには、`connect()` の前に登録してください。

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

`textChange` が知らせるのは対話的な編集で、ファイル保存の確認ではありません。ハンドラーは、メッセージが届いた時点でホスト側で同期的に実行されます。編集をサーバーに送るなど、ホスト側の重い処理にはデバウンスをかけてください。

## <a name="initial-configuration"></a>初期設定

ホストの JavaScript から最初のプロジェクトを送る代わりに、`config_url` を使うと、iframe の起動時に JSON メッセージを自動的に読み込めます。ラッパーも `connect()` の呼び出しもない、通常の iframe で動作します。JSON には `send()` と同じプロパティを指定できます。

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

設定の URL が正しくエンコードされるように、iframe の URL は `URLSearchParams` で組み立ててください。

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

JSON の URL は、必要な CORS の許可も含めて、エディターの iframe から読み取れる必要があります。JSON の `project` は、iframe の `project` クエリパラメーターより優先されます。どちらにも名前がない場合、最初のプロジェクトは `main` になります。初期設定では、デフォルトで既存のファイルが残されます（`appendFiles: true`）。読み込み時に新しいプロジェクトにするには、`appendFiles: false` を明示的に設定してください。これに対して、後から呼ぶ `send({ project: ... })` は、デフォルトでプロジェクトを置き換えます。

## <a name="troubleshooting"></a>トラブルシューティング

- **接続に失敗する：** iframe が埋め込み用のビルドを読み込んでいるか、コンストラクターのオリジンが iframe のオリジンと完全に一致しているか、ブラウザーが `MessageChannel` に対応しているかを確認します。読み込みにデフォルトの再試行時間より長くかかる場合は、試行回数を増やしてください。
- **`send()` の await が終わらない、またはイベントの引数が足りない：** 更新された iframe とラッパーを組み合わせて使ってください。以前のビルドは設定の要求に応答せず、互換性のないイベントのペイロードを送ります。
- **プロジェクトを開くとファイルが消える：** 既存のプロジェクト名を送るときは、`appendFiles: true` を含めてください。
- **ファイルを開けない：** フォルダーを含めたプロジェクトからの相対パスを使い、先にそのファイルを作成する要求を await してください。
- **リモートのファイルや設定を読み込めない：** ホストのページからだけでなく、iframe のオリジンから見た URL と CORS の許可を確認してください。
- **テキストを設定してもホストのプレビューが更新されない：** `editor.text` はイベントを発生させません。`send()` が resolve した後に、`await editor.getText()` の結果でホストの UI を更新してください。
