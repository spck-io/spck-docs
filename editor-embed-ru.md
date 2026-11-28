# Встраивание редактора

Поместите Spck Editor в iframe для редактируемых примеров, учебных материалов или инструментов для работы с кодом. Обёртка `SpckEditor` общается с iframe через `postMessage`, поэтому вашей странице не нужен доступ к его DOM.

- Исходный код и типы TypeScript: [spckio/spck-embed](https://github.com/spckio/spck-embed). Используйте текущую обёртку с текущим редактором: в старых выпусках, например `spck-embed@0.2.0`, есть ошибки в событиях и промисах.
- Встроенный редактор не включает [режим экранного диктора](./screen-reader-support#screen-reader-limitations) автоматически.

## <a name="quick-start"></a>Быстрый старт

Эта страница создаёт редактор, задаёт его текст и показывает каждую правку. Открывайте её через веб-сервер (не `file://`).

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

- Регистрируйте обработчики через `on()` до `connect()`, чтобы поймать события запуска.
- Дожидайтесь `connect()` перед другими вызовами и дожидайтесь `send()`, когда от него зависит следующий шаг. Оба метода возвращают промисы; колбэки не поддерживаются.

## <a name="loading-the-wrapper"></a>Подключение обёртки

**Обычный HTML:** загрузите размещённый скрипт, как показано выше. Он определяет глобальный `SpckEditor`.

**Сборщики:** установите обёртку из клона её репозитория:

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

Затем используйте её именованный экспорт в коде, который выполняется в браузере:

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

CommonJS тоже работает: `const { SpckEditor } = require('spck-embed')`. Передайте селектор существующего iframe или сам элемент iframe.

## <a name="iframe-url-options"></a>Параметры URL iframe

| Параметр | Поведение |
| --- | --- |
| `files` | Показывает меню файлов, если параметр указан и его значение не `0`. Если параметр не указан, меню скрыто. |
| `preview` | Включает элементы запуска и предпросмотра, если параметр указан и его значение не `0`. Если параметр не указан, они скрыты. |
| `touch` | Включает сенсорный режим, только если значение равно `1`. |
| `theme` | Выбирает начальную тему. |
| `project` | Задаёт имя начального проекта; по умолчанию `main`. |
| `config_url` | Загружает начальную конфигурацию из JSON по URL. См. [Начальная конфигурация](#initial-configuration). |

Поддерживаемые в URL темы: `chrome`, `xcode`, `ayu-light`, `dracula`, `monokai`, `ayu-mirage`, `one-light`, `one-dark` и `github-dark`.

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

Используйте `files=0&preview=0`, чтобы явно скрыть обе функции. Параметры URL читаются при загрузке iframe; текст и внешний вид редактора настраивайте через `send()` после подключения.

## <a name="connection-and-custom-origins"></a>Подключение и собственные источники

`new SpckEditor(iframeOrSelector, origin?)` по умолчанию использует источник редактора `https://embed.spck.io`. Если вы размещаете редактор сами, передайте источник iframe со схемой и портом, но без пути URL:

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

iframe должен отдавать сборку встраиваемого редактора. Второй аргумент конструктора задаёт источник **редактора**; хранилище проектов разделяется отдельно, по источнику **родительской страницы**.

`connect()` по умолчанию делает 20 попыток с интервалом 500 миллисекунд. Промис разрешается значением `{ tries }`, когда редактор инициализирован и начальная конфигурация применена. Он отклоняется, если попытки подключения или инициализация не удались. Если вы переходите на другой адрес в iframe или заменяете его, создайте обёртку для нового iframe и подключитесь снова.

## <a name="projects-and-files"></a>Проекты и файлы

Все свойства в `send()` необязательны. Его промис разрешается значением `{ success: true }` после выполнения запрошенных операций или отклоняется с `Error`, если обработка не удалась. Одно сообщение может сразу создать проект, записать файлы, открыть вкладки и настроить редактор.

| Свойство | Тип | Значение |
| --- | --- | --- |
| `project` | `string` | Создаёт или открывает этот проект. Если `appendFiles` не указан или равен `false`, заменяет существующие файлы проекта. |
| `appendFiles` | `boolean` | Вместе с именем проекта `true` сохраняет существующие файлы и записывает или перезаписывает только переданные пути. |
| `files` | `{ path, text?, url? }[]` | Записывает файлы в текущий или указанный проект, при необходимости создавая родительские папки. |
| `open` | `string` или `string[]` | Открывает файл по пути относительно проекта или задаёт список вкладок и активирует первый файл массива. Пустой массив не меняет вкладки. |
| `clearProjects` | `boolean` или `string[]` | `true` удаляет проекты этого родительского источника; массив удаляет только перечисленные проекты. |
| `editor` | `object` | Обновляет активный буфер и настройки редактора. См. [Настройки редактора](#editor-settings). |

### <a name="create-a-web-project"></a>Создание веб-проекта

С `files=1&preview=1` в URL iframe этот пример передаёт HTML-страницу входа, CSS и JavaScript. Для предпросмотра проекта используйте кнопку запуска в редакторе.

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

Строка HTML выше должна находиться в JavaScript-модуле или во внешнем файле скрипта. Если вы помещаете её внутрь HTML-элемента `<script>`, экранируйте вложенный закрывающий тег как `<\/script>`, чтобы браузер не завершил внешний скрипт раньше времени.

### <a name="update-files-without-replacing-the-project"></a>Обновление файлов без замены проекта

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

Если `project` не указан, файлы записываются в активный проект и не заменяют его. Если у этого родительского источника нет активного проекта, для запросов на запись и открытие файлов редактор создаёт `main`. Имя проекта без файлов и без `appendFiles: true` всё равно заменяет этот проект, поэтому используйте `appendFiles: true`, чтобы заново открыть проект, который нужно сохранить.

### <a name="load-a-file-from-a-url"></a>Загрузка файла по URL

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

URL загружает iframe редактора. Если запрос кросс-доменный, ответ должен разрешать доступ с источника редактора через CORS. Если указаны и `url`, и `text`, приоритет у загруженного содержимого.

### <a name="storage-and-paths"></a>Хранилище и пути

Проекты хранятся в браузерной файловой системе редактора, в отдельном корне для каждого родительского источника (со схемой и портом). Разные источники не перезаписывают одноимённые проекты друг друга. Встраивания на одном родительском источнике делят это хранилище, поэтому для независимых примеров используйте разные имена проектов. Сохранятся ли данные между посещениями, зависит от настроек хранилища браузера.

`files[].path` и `open` принимают пути относительно проекта, например `src/index.js`. Абсолютные пути, схемы URL, обратные слеши и сегменты пути `..` отклоняются. События и `get('currentFile')`, напротив, возвращают полные внутренние пути. Считайте такие пути идентификаторами и преобразуйте их в пути относительно проекта, прежде чем передавать обратно.

Обновлённая реализация использует новые корни для каждого источника. Проекты, созданные старыми сборками в общем корне, автоматически не переносятся.

### <a name="clear-projects"></a>Удаление проектов

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

Эти операции удаляют сохранённые файлы проектов. Ни один из вариантов не удаляет проекты другого родительского источника.

## <a name="editor-settings"></a>Настройки редактора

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

| Настройка | Тип | Значение |
| --- | --- | --- |
| `mode` | `string` | Языковой режим Ace, например `javascript`, `typescript`, `html`, `css`, `json` или `markdown`. |
| `text` | `string` | Заменяет активный буфер; `''` очищает его. Файл проекта при этом не записывается, и `textChange` не генерируется. Чтобы записать содержимое файлов, используйте `files`. |
| `fontSize` | `string` | Размер шрифта, например `14px`. |
| `tabSize` | `number` | Положительный размер отступа, например `2` или `4`. |
| `gutter` | `boolean` | Показывает или скрывает номера строк; `false` поддерживается. |
| `theme` | `string` | Меняет тему редактора. |
| `position` | `{ row, column }` | Перемещает курсор и прокручивает к этой строке. Обе координаты отсчитываются от нуля. |

Настройки применяются после создания и открытия файлов. Если сообщение содержит и `open`, и `editor.text`, замена текста затрагивает только что открытый буфер. Если интерфейсу вашей страницы нужен результат программного обновления текста, прочитайте его явно через `getText()`.

## <a name="read-editor-state"></a>Чтение состояния редактора

| Метод | Значение промиса |
| --- | --- |
| `getText()` | Текст активного буфера. |
| `getMode()` | Имя языкового режима. |
| `getTheme()` | Имя темы. |
| `getTabSize()` | Размер табуляции (число). |
| `getPosition()` | `{ row, column }` с координатами от нуля. |
| `get('currentFile')` | Полный внутренний путь активного файла или пусто для пустого сеанса. |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

Универсальный `get()` также принимает `text`, `mode`, `theme`, `tabSize` и `position`. Для неподдерживаемых имён свойств промис отклоняется с ошибкой.

## <a name="subscribe-to-events"></a>Подписка на события

Передавайте в `on()` только нужные обработчики. Каждый новый обработчик заменяет предыдущий для того же события; обработчики других событий остаются зарегистрированными.

| Событие | Аргументы колбэка |
| --- | --- |
| `textChange` | `(text, path)`; весь активный буфер и его полный внутренний путь или `null` для пустого сеанса. |
| `positionChange` | `({ row, column })`. |
| `selectionChange` | `({ selectedText, selectionRanges })`; у каждого диапазона есть позиции `start` и `end`. |
| `fileOpen` | `(path)`; строка с полным внутренним путём, а не объект файла. |
| `projectOpen` | `(project)`; объект проекта со свойством `dir`, а не строка с именем проекта. |
| `projectClose` | Без аргументов. |
| `focus` | Без аргументов. |
| `blur` | Без аргументов. |

Этот пример преобразует путь из события файла в относительный и выводит выделенный текст. Зарегистрируйте его до `connect()`, чтобы поймать и события запуска.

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

`textChange` сообщает об интерактивных правках, а не подтверждает сохранение файла. Обработчик выполняется на странице синхронно, когда приходит сообщение; дорогую работу на стороне страницы, например отправку правок на ваш сервер, выполняйте с задержкой (debounce).

## <a name="initial-configuration"></a>Начальная конфигурация

Используйте `config_url`, чтобы iframe при запуске автоматически загрузил JSON-сообщение, вместо отправки начального проекта из JavaScript вашей страницы. Обычный iframe работает без обёртки и без вызова `connect()`. JSON принимает те же свойства, что и `send()`:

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

Собирайте URL iframe через `URLSearchParams`, чтобы URL конфигурации был правильно закодирован:

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

URL с JSON должен быть доступен для чтения из iframe редактора, включая нужные разрешения CORS. Его `project` имеет приоритет над параметром запроса `project` в iframe. Если имя не задано ни там, ни там, начальный проект называется `main`. Начальная конфигурация по умолчанию сохраняет существующие файлы (`appendFiles: true`); чтобы при загрузке получить чистый проект, явно задайте `appendFiles: false`. Последующий `send({ project: ... })`, напротив, по умолчанию заменяет проект.

## <a name="troubleshooting"></a>Устранение неполадок

- **Не удаётся подключиться:** проверьте, что iframe загрузил сборку для встраивания, что источник в конструкторе точно совпадает с его источником и что браузер поддерживает `MessageChannel`. Если загрузка занимает больше времени, чем стандартное окно повторных попыток, разрешите больше попыток.
- **Ожидание `send()` зависает или в событиях не хватает аргументов:** используйте обновлённые iframe и обёртку вместе. Старые сборки не подтверждают запросы конфигурации и отправляют несовместимые данные событий.
- **Файлы исчезают после открытия проекта:** добавляйте `appendFiles: true`, когда передаёте имя существующего проекта.
- **Файл не открывается:** укажите его путь относительно проекта вместе с папками и сначала дождитесь запроса, который создаёт файл.
- **Удалённые файлы или конфигурация не загружаются:** проверьте URL и разрешения CORS для источника iframe, а не только для вашей страницы.
- **Установка текста не обновляет предпросмотр на странице:** `editor.text` не генерирует событий; обновляйте интерфейс страницы из `await editor.getText()` после того, как `send()` выполнится.
