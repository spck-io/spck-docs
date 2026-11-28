# 편집기 임베드

Spck Editor를 iframe에 넣어 편집 가능한 예제, 튜토리얼, 코드 도구를 만들 수 있습니다. `SpckEditor` 래퍼는 `postMessage`로 iframe과 통신하므로, 페이지에서 iframe의 DOM에 접근할 필요가 없습니다.

- 소스와 TypeScript 타입: [spckio/spck-embed](https://github.com/spckio/spck-embed). 최신 편집기에는 최신 래퍼를 사용하세요. `spck-embed@0.2.0` 같은 이전 릴리스에는 이벤트와 프로미스 버그가 있습니다.
- 임베드 편집기는 [스크린 리더 모드](./screen-reader-support#screen-reader-limitations)를 자동으로 켜지 않습니다.

## <a name="quick-start"></a>빠른 시작

이 페이지는 편집기를 만들고, 텍스트를 설정하고, 편집할 때마다 내용을 표시합니다. 웹 서버에서 제공하세요(`file://` 불가).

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

- 시작 시 발생하는 이벤트도 받으려면 `connect()` 전에 `on()`으로 핸들러를 등록하세요.
- 다른 호출 전에 `connect()`를 await하고, 다음 단계가 결과에 의존하면 `send()`도 await하세요. 둘 다 프로미스를 반환하며, 콜백은 지원하지 않습니다.

## <a name="loading-the-wrapper"></a>래퍼 불러오기

**일반 HTML:** 위처럼 호스팅된 스크립트를 불러옵니다. 전역 `SpckEditor`가 정의됩니다.

**번들러:** 저장소를 체크아웃해 래퍼를 설치합니다.

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

그런 다음 브라우저에서 실행되는 코드에서 named export를 사용합니다.

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

CommonJS도 사용할 수 있습니다: `const { SpckEditor } = require('spck-embed')`. 기존 iframe의 선택자나 iframe 요소 자체를 넘기세요.

## <a name="iframe-url-options"></a>iframe URL 옵션

| 매개변수 | 동작 |
| --- | --- |
| `files` | 있으면 파일 메뉴를 표시합니다(값이 `0`이면 제외). 생략하면 숨겨집니다. |
| `preview` | 있으면 실행/미리보기 컨트롤을 켭니다(값이 `0`이면 제외). 생략하면 숨겨집니다. |
| `touch` | 값이 `1`일 때만 터치 모드를 켭니다. |
| `theme` | 초기 테마를 선택합니다. |
| `project` | 초기 프로젝트 이름을 설정합니다. 기본값은 `main`입니다. |
| `config_url` | JSON URL에서 초기 구성을 불러옵니다. [초기 구성](#initial-configuration)을 참고하세요. |

URL에서 지원하는 테마는 `chrome`, `xcode`, `ayu-light`, `dracula`, `monokai`, `ayu-mirage`, `one-light`, `one-dark`, `github-dark`입니다.

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

두 기능을 명시적으로 숨기려면 `files=0&preview=0`을 사용하세요. URL 옵션은 iframe이 로드될 때 읽힙니다. 편집기 텍스트와 모양은 연결한 뒤 `send()`로 설정하세요.

## <a name="connection-and-custom-origins"></a>연결과 사용자 지정 출처

`new SpckEditor(iframeOrSelector, origin?)`의 기본 편집기 출처(origin)는 `https://embed.spck.io`입니다. 편집기를 직접 호스팅한다면 URL 경로 없이 스킴과 포트를 포함한 iframe의 출처를 넘기세요.

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

iframe은 임베드용 편집기 빌드를 제공해야 합니다. 생성자의 두 번째 인수는 **편집기의** 출처를 나타냅니다. 프로젝트 저장소는 이와 별도로 **부모 페이지의** 출처별로 구분됩니다.

`connect()`는 기본적으로 500밀리초 간격으로 20번 시도합니다. 편집기가 초기화되고 초기 구성이 적용되면 `{ tries }`로 resolve됩니다. 연결 시도나 초기화가 실패하면 reject됩니다. iframe을 다른 곳으로 이동하거나 교체했다면 새 iframe용 래퍼를 만들고 다시 연결하세요.

## <a name="projects-and-files"></a>프로젝트와 파일

`send()`의 모든 속성은 선택 사항입니다. 프로미스는 요청한 작업이 끝나면 `{ success: true }`로 resolve되고, 처리에 실패하면 `Error`로 reject됩니다. 메시지 하나로 프로젝트 생성, 파일 쓰기, 탭 열기, 편집기 구성을 함께 할 수 있습니다.

| 속성 | 타입 | 의미 |
| --- | --- | --- |
| `project` | `string` | 이 프로젝트를 만들거나 엽니다. `appendFiles`를 생략하거나 `false`로 두면 기존 파일을 대체합니다. |
| `appendFiles` | `boolean` | 프로젝트 이름과 함께 `true`로 주면 기존 파일을 유지하고, 지정한 경로만 쓰거나 덮어씁니다. |
| `files` | `{ path, text?, url? }[]` | 현재 프로젝트나 지정한 프로젝트에 파일을 쓰고, 필요하면 상위 폴더를 만듭니다. |
| `open` | `string` 또는 `string[]` | 프로젝트 기준 상대 경로의 파일을 열거나, 탭 목록을 설정하고 배열의 첫 번째 파일을 활성화합니다. 빈 배열이면 탭이 바뀌지 않습니다. |
| `clearProjects` | `boolean` 또는 `string[]` | `true`이면 이 부모 출처의 프로젝트를 모두 지우고, 배열이면 지정한 프로젝트만 삭제합니다. |
| `editor` | `object` | 활성 편집기 버퍼와 설정을 업데이트합니다. [편집기 설정](#editor-settings)을 참고하세요. |

### <a name="create-a-web-project"></a>웹 프로젝트 만들기

iframe URL에 `files=1&preview=1`을 넣은 상태에서, 이 예제는 HTML 시작 페이지, CSS, JavaScript를 제공합니다. 편집기의 실행 컨트롤로 프로젝트를 미리 보세요.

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

위의 HTML 문자열은 JavaScript 모듈이나 외부 스크립트 파일에 넣어야 합니다. HTML `<script>` 요소 안에 넣는다면, 브라우저가 바깥 스크립트를 일찍 끝내지 않도록 안쪽의 닫는 태그를 `<\/script>`로 이스케이프하세요.

### <a name="update-files-without-replacing-the-project"></a>프로젝트를 대체하지 않고 파일 업데이트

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

`project`를 생략하면 파일 쓰기는 활성 프로젝트를 사용하며, 프로젝트를 대체하지 않습니다. 이 부모 출처에 활성 프로젝트가 없으면 편집기는 파일/열기 요청을 위해 `main`을 만듭니다. 파일 없이, `appendFiles: true` 없이 프로젝트 이름만 넘겨도 그 프로젝트는 대체되므로, 유지하려는 프로젝트를 다시 열 때는 `appendFiles: true`를 사용하세요.

### <a name="load-a-file-from-a-url"></a>URL에서 파일 불러오기

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

URL은 편집기 iframe이 가져옵니다. 교차 출처라면 응답이 CORS를 통해 편집기 출처의 접근을 허용해야 합니다. `url`과 `text`를 모두 지정하면 가져온 내용이 우선합니다.

### <a name="storage-and-paths"></a>저장소와 경로

프로젝트는 편집기의 브라우저 파일 시스템에서 부모 출처(스킴과 포트 포함)마다 다른 루트 아래에 저장됩니다. 출처가 다르면 같은 이름의 프로젝트라도 서로 덮어쓰지 않습니다. 같은 부모 출처의 임베드는 이 저장소를 공유하므로, 독립적인 예제에는 서로 다른 프로젝트 이름을 쓰세요. 방문 간에 데이터가 유지되는지는 브라우저 저장소 설정에 따라 다릅니다.

`files[].path`와 `open`은 `src/index.js`처럼 프로젝트 기준 상대 경로로 입력합니다. 절대 경로, URL 스킴, 백슬래시, `..` 경로 세그먼트는 거부됩니다. 반면 이벤트와 `get('currentFile')`은 전체 내부 경로를 반환합니다. 이 경로는 식별자로 취급하고, 입력으로 다시 보낼 때는 프로젝트 기준 상대 경로로 바꾸세요.

업데이트된 구현은 출처별 새 루트를 사용합니다. 이전 빌드가 공유 루트에 만든 프로젝트는 자동으로 옮겨지지 않습니다.

### <a name="clear-projects"></a>프로젝트 지우기

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

이 작업은 저장된 프로젝트 파일을 삭제합니다. 어느 형태도 다른 부모 출처의 프로젝트는 삭제하지 않습니다.

## <a name="editor-settings"></a>편집기 설정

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

| 설정 | 타입 | 의미 |
| --- | --- | --- |
| `mode` | `string` | `javascript`, `typescript`, `html`, `css`, `json`, `markdown` 같은 Ace 언어 모드. |
| `text` | `string` | 활성 버퍼를 대체합니다. `''`이면 비웁니다. 프로젝트 파일을 쓰거나 `textChange`를 발생시키지 않습니다. 저장되는 파일 내용을 쓰려면 `files`를 사용하세요. |
| `fontSize` | `string` | `14px` 같은 글꼴 크기. |
| `tabSize` | `number` | `2`나 `4` 같은 양수 들여쓰기 크기. |
| `gutter` | `boolean` | 줄 번호를 표시하거나 숨깁니다. `false`도 지원합니다. |
| `theme` | `string` | 편집기 테마를 바꿉니다. |
| `position` | `{ row, column }` | 커서를 옮기고 그 행으로 스크롤합니다. 두 좌표 모두 0부터 시작합니다. |

설정은 파일을 만들고 연 뒤에 적용됩니다. 메시지에 `open`과 `editor.text`가 모두 있으면, 텍스트 대체는 새로 연 버퍼에 적용됩니다. 프로그래밍 방식으로 바꾼 텍스트를 호스트 UI에서 써야 한다면 `getText()`로 명시적으로 읽으세요.

## <a name="read-editor-state"></a>편집기 상태 읽기

| 메서드 | resolve되는 값 |
| --- | --- |
| `getText()` | 활성 버퍼의 텍스트. |
| `getMode()` | 언어 모드 이름. |
| `getTheme()` | 테마 이름. |
| `getTabSize()` | 탭 크기 숫자. |
| `getPosition()` | 0부터 시작하는 좌표의 `{ row, column }`. |
| `get('currentFile')` | 활성 파일의 전체 내부 경로. 빈 세션이면 경로가 없습니다. |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

범용 `get()`은 `text`, `mode`, `theme`, `tabSize`, `position`도 받습니다. 지원하지 않는 속성 이름은 오류와 함께 reject됩니다.

## <a name="subscribe-to-events"></a>이벤트 구독

필요한 핸들러만 `on()`에 넘기세요. 새 핸들러는 같은 이벤트의 이전 핸들러를 대체하며, 다른 이벤트의 핸들러는 그대로 등록되어 있습니다.

| 이벤트 | 콜백 인수 |
| --- | --- |
| `textChange` | `(text, path)`. 활성 버퍼 전체와 그 전체 내부 경로이며, 빈 세션이면 경로는 `null`입니다. |
| `positionChange` | `({ row, column })`. |
| `selectionChange` | `({ selectedText, selectionRanges })`. 각 범위에는 `start`와 `end` 위치가 있습니다. |
| `fileOpen` | `(path)`. 파일 객체가 아닌 전체 내부 경로 문자열입니다. |
| `projectOpen` | `(project)`. 프로젝트 이름 문자열이 아닌, `dir` 속성이 있는 프로젝트 객체입니다. |
| `projectClose` | 인수 없음. |
| `focus` | 인수 없음. |
| `blur` | 인수 없음. |

이 예제는 파일 이벤트를 상대 경로로 바꾸고 선택한 텍스트를 표시합니다. 시작 시 발생하는 이벤트도 받으려면 `connect()` 전에 등록하세요.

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

`textChange`는 사용자의 편집을 알려 줄 뿐, 파일 저장 확인이 아닙니다. 핸들러는 메시지가 도착하면 호스트에서 동기적으로 실행되므로, 편집 내용을 서버로 보내는 것처럼 비용이 큰 호스트 작업에는 디바운스를 적용하세요.

## <a name="initial-configuration"></a>초기 구성

호스트 JavaScript에서 초기 프로젝트를 보내는 대신, `config_url`을 사용하면 iframe이 시작될 때 JSON 메시지를 자동으로 불러옵니다. 래퍼나 `connect()` 호출 없이 일반 iframe만으로 작동합니다. JSON은 `send()`와 같은 속성을 받습니다.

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

구성 URL이 올바르게 인코딩되도록 `URLSearchParams`로 iframe URL을 만드세요.

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

편집기 iframe이 JSON URL을 읽을 수 있어야 하며, 필요한 CORS 권한도 포함됩니다. JSON의 `project`는 iframe의 `project` 쿼리 매개변수보다 우선합니다. 둘 다 이름을 주지 않으면 초기 프로젝트는 `main`입니다. 초기 구성은 기본적으로 기존 파일을 유지합니다(`appendFiles: true`). 로드할 때 새 프로젝트로 시작하려면 `appendFiles: false`를 명시적으로 설정하세요. 반면 나중에 호출하는 `send({ project: ... })`는 기본적으로 대체합니다.

## <a name="troubleshooting"></a>문제 해결

- **연결 실패:** iframe이 임베드 빌드를 불러왔는지, 생성자의 출처가 iframe의 출처와 정확히 일치하는지, 브라우저가 `MessageChannel`을 지원하는지 확인하세요. 로딩이 기본 재시도 시간보다 오래 걸리면 시도 횟수를 늘리세요.
- **`send()`를 await하면 멈추거나 이벤트 인수가 없음:** 업데이트된 iframe과 래퍼를 함께 사용하세요. 이전 빌드는 구성 요청에 응답하지 않으며 호환되지 않는 이벤트 데이터를 보냅니다.
- **프로젝트를 연 뒤 파일이 사라짐:** 기존 프로젝트 이름을 보낼 때 `appendFiles: true`를 포함하세요.
- **파일 열기 실패:** 폴더를 포함한 프로젝트 기준 상대 경로를 사용하고, 파일을 만드는 요청을 먼저 await하세요.
- **원격 파일이나 구성을 불러오지 못함:** 호스트 페이지만이 아니라 iframe의 출처에서 URL과 CORS 권한을 확인하세요.
- **텍스트를 설정해도 호스트 미리보기가 업데이트되지 않음:** `editor.text`는 이벤트를 발생시키지 않습니다. `send()`가 resolve된 뒤 `await editor.getText()`로 호스트 UI를 업데이트하세요.
