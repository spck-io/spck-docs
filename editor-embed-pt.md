# Incorporar o editor

Coloque o Spck Editor em um iframe para criar exemplos editáveis, tutoriais ou ferramentas de código. O wrapper `SpckEditor` se comunica com o iframe por `postMessage`, então sua página não precisa de acesso ao DOM dele.

- Código-fonte e tipos TypeScript: [spckio/spck-embed](https://github.com/spckio/spck-embed). Use o wrapper atual com o editor atual; versões antigas, como `spck-embed@0.2.0`, têm bugs de eventos e de promises.
- O editor incorporado não ativa o [modo de leitor de tela](./screen-reader-support#screen-reader-limitations) automaticamente.

## <a name="quick-start"></a>Início rápido

Esta página cria um editor, define o texto dele e mostra cada edição. Sirva-a a partir de um servidor web (não de `file://`).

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

- Registre os handlers com `on()` antes de `connect()` para capturar os eventos de inicialização.
- Aguarde `connect()` antes das outras chamadas, e aguarde `send()` quando o próximo passo depender dele. Os dois retornam promises; callbacks não são suportados.

## <a name="loading-the-wrapper"></a>Carregar o wrapper

**HTML puro:** carregue o script hospedado como acima. Ele define um `SpckEditor` global.

**Bundlers:** instale o wrapper a partir de um checkout do repositório dele:

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

Depois use a exportação nomeada em código que roda no navegador:

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

CommonJS também funciona: `const { SpckEditor } = require('spck-embed')`. Passe um seletor de um iframe existente ou o próprio elemento iframe.

## <a name="iframe-url-options"></a>Opções de URL do iframe

| Parâmetro | Comportamento |
| --- | --- |
| `files` | Mostra o menu de arquivos quando presente, a menos que o valor seja `0`. Oculto quando omitido. |
| `preview` | Ativa os controles de execução/pré-visualização quando presente, a menos que o valor seja `0`. Oculto quando omitido. |
| `touch` | Ativa o modo de toque apenas quando o valor é `1`. |
| `theme` | Seleciona o tema inicial. |
| `project` | Define o nome do projeto inicial; o padrão é `main`. |
| `config_url` | Carrega uma configuração inicial a partir de uma URL JSON. Veja [Configuração inicial](#initial-configuration). |

Os temas aceitos na URL são `chrome`, `xcode`, `ayu-light`, `dracula`, `monokai`, `ayu-mirage`, `one-light`, `one-dark` e `github-dark`.

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

Use `files=0&preview=0` para ocultar explicitamente os dois recursos. As opções de URL são lidas quando o iframe carrega; configure o texto e a aparência do editor com `send()` depois de conectar.

## <a name="connection-and-custom-origins"></a>Conexão e origens personalizadas

`new SpckEditor(iframeOrSelector, origin?)` usa por padrão a origem do editor `https://embed.spck.io`. Se você hospedar o editor, passe a origem do iframe, incluindo esquema e porta, sem o caminho da URL:

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

O iframe precisa servir uma build do editor incorporado. O segundo argumento do construtor identifica a origem **do editor**; o armazenamento dos projetos é separado pela origem **da página pai**.

Por padrão, `connect()` faz 20 tentativas, com 500 milissegundos de intervalo. Ele resolve com `{ tries }` depois que o editor é inicializado e a configuração inicial é aplicada. Ele rejeita se as tentativas de conexão falharem ou se a inicialização falhar. Se você navegar ou substituir o iframe, crie um wrapper para o novo iframe e conecte de novo.

## <a name="projects-and-files"></a>Projetos e arquivos

Todas as propriedades de `send()` são opcionais. A promise dele resolve com `{ success: true }` depois que as operações solicitadas terminam, ou rejeita com um `Error` quando o processamento falha. Uma única mensagem pode criar um projeto, gravar arquivos, abrir abas e configurar o editor ao mesmo tempo.

| Propriedade | Tipo | Significado |
| --- | --- | --- |
| `project` | `string` | Cria ou abre este projeto. Com `appendFiles` omitido ou `false`, substitui os arquivos existentes. |
| `appendFiles` | `boolean` | Com um projeto nomeado, `true` preserva os arquivos existentes e grava ou sobrescreve apenas os caminhos fornecidos. |
| `files` | `{ path, text?, url? }[]` | Grava arquivos no projeto atual ou no nomeado, criando as pastas pai quando necessário. |
| `open` | `string` ou `string[]` | Abre um arquivo relativo ao projeto, ou define a lista de abas e ativa o primeiro arquivo do array. Um array vazio deixa as abas como estão. |
| `clearProjects` | `boolean` ou `string[]` | `true` limpa os projetos desta origem pai; um array exclui apenas os projetos nomeados. |
| `editor` | `object` | Atualiza o buffer ativo do editor e as configurações. Veja [Configurações do editor](#editor-settings). |

### <a name="create-a-web-project"></a>Criar um projeto web

Com `files=1&preview=1` na URL do iframe, este exemplo fornece uma página HTML de entrada, CSS e JavaScript. Use o controle de execução do editor para pré-visualizar o projeto.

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

A string HTML acima deve ficar em um módulo JavaScript ou em um arquivo de script externo. Se for colocá-la dentro de um elemento HTML `<script>`, escape a tag de fechamento embutida como `<\/script>` para que o navegador não encerre o script externo antes da hora.

### <a name="update-files-without-replacing-the-project"></a>Atualizar arquivos sem substituir o projeto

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

Quando `project` é omitido, as gravações de arquivos usam o projeto ativo e não o substituem. Se não houver projeto ativo para esta origem pai, o editor cria `main` para as solicitações de arquivo/abertura. Informar um nome de projeto sem arquivos e sem `appendFiles: true` ainda substitui esse projeto; por isso, use `appendFiles: true` para reabrir um projeto que você quer manter.

### <a name="load-a-file-from-a-url"></a>Carregar um arquivo de uma URL

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

É o iframe do editor que busca a URL. Quando ela é de outra origem, a resposta precisa permitir acesso a partir da origem do editor via CORS. Se `url` e `text` forem informados, o conteúdo buscado tem prioridade.

### <a name="storage-and-paths"></a>Armazenamento e caminhos

Os projetos ficam no sistema de arquivos do navegador do editor, em uma raiz para cada origem pai, incluindo esquema e porta. Origens diferentes não sobrescrevem os projetos de mesmo nome umas das outras. Incorporações na mesma origem pai compartilham esse armazenamento, então use nomes de projeto distintos para exemplos independentes. As configurações de armazenamento do navegador determinam se os dados persistem entre visitas.

`files[].path` e `open` são entradas relativas ao projeto, como `src/index.js`. Caminhos absolutos, esquemas de URL, barras invertidas e segmentos de caminho `..` são rejeitados. Já os eventos e `get('currentFile')` retornam caminhos internos completos. Trate esses caminhos como identificadores; converta-os em caminhos relativos ao projeto antes de enviá-los de volta como entrada.

A implementação atualizada usa novas raízes por origem. Projetos criados por builds antigas na raiz compartilhada não são migrados automaticamente.

### <a name="clear-projects"></a>Limpar projetos

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

Essas operações excluem os arquivos de projeto armazenados. Nenhuma das formas exclui projetos de outra origem pai.

## <a name="editor-settings"></a>Configurações do editor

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

| Configuração | Tipo | Significado |
| --- | --- | --- |
| `mode` | `string` | Modo de linguagem do Ace, como `javascript`, `typescript`, `html`, `css`, `json` ou `markdown`. |
| `text` | `string` | Substitui o buffer ativo; `''` o limpa. Não grava um arquivo do projeto nem emite `textChange`. Use `files` para gravar o conteúdo armazenado dos arquivos. |
| `fontSize` | `string` | Tamanho da fonte, como `14px`. |
| `tabSize` | `number` | Tamanho positivo da indentação, como `2` ou `4`. |
| `gutter` | `boolean` | Mostra ou oculta os números de linha; `false` é suportado. |
| `theme` | `string` | Muda o tema do editor. |
| `position` | `{ row, column }` | Move o cursor e rola até essa linha. As duas coordenadas começam em zero. |

As configurações são aplicadas depois da criação e da abertura dos arquivos. Se uma mensagem incluir `open` e `editor.text`, a substituição do texto afeta o buffer recém-aberto. Leia-o explicitamente com `getText()` se a interface da sua página precisar do resultado de uma atualização de texto feita por código.

## <a name="read-editor-state"></a>Ler o estado do editor

| Método | Valor resolvido |
| --- | --- |
| `getText()` | Texto do buffer ativo. |
| `getMode()` | Nome do modo de linguagem. |
| `getTheme()` | Nome do tema. |
| `getTabSize()` | Número do tamanho da tabulação. |
| `getPosition()` | `{ row, column }`, com coordenadas que começam em zero. |
| `get('currentFile')` | Caminho interno completo do arquivo ativo, ou nenhum caminho em uma sessão em branco. |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

O `get()` genérico também aceita `text`, `mode`, `theme`, `tabSize` e `position`. Nomes de propriedade não suportados rejeitam com um erro.

## <a name="subscribe-to-events"></a>Assinar eventos

Passe para `on()` apenas os handlers de que você precisa. Cada novo handler substitui o anterior do mesmo evento; os handlers de outros eventos continuam registrados.

| Evento | Argumentos do callback |
| --- | --- |
| `textChange` | `(text, path)`; o buffer ativo completo e seu caminho interno completo, ou `null` em uma sessão em branco. |
| `positionChange` | `({ row, column })`. |
| `selectionChange` | `({ selectedText, selectionRanges })`; cada intervalo tem as posições `start` e `end`. |
| `fileOpen` | `(path)`; uma string com o caminho interno completo, e não um objeto de arquivo. |
| `projectOpen` | `(project)`; um objeto de projeto com a propriedade `dir`, e não uma string com o nome do projeto. |
| `projectClose` | Sem argumentos. |
| `focus` | Sem argumentos. |
| `blur` | Sem argumentos. |

Este exemplo converte um evento de arquivo em um caminho relativo e mostra o texto selecionado. Registre-o antes de `connect()` para capturar também os eventos de inicialização.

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

`textChange` informa edições interativas, não uma confirmação de que o arquivo foi salvo. Um handler roda de forma síncrona na página quando a mensagem chega; use debounce em trabalho pesado do lado da página, como enviar edições ao seu servidor.

## <a name="initial-configuration"></a>Configuração inicial

Use `config_url` para carregar uma mensagem JSON automaticamente quando o iframe inicia, em vez de enviar o projeto inicial pelo JavaScript da sua página. Um iframe simples funciona sem o wrapper e sem chamar `connect()`. O JSON aceita as mesmas propriedades de `send()`:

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

Monte a URL do iframe com `URLSearchParams` para que a URL da configuração seja codificada corretamente:

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

A URL do JSON precisa poder ser lida pelo iframe do editor, incluindo qualquer permissão de CORS necessária. O `project` dela tem prioridade sobre o parâmetro de consulta `project` do iframe. Se nenhum dos dois informar um nome, o projeto inicial é `main`. Por padrão, a configuração inicial preserva os arquivos existentes (`appendFiles: true`); defina `appendFiles: false` explicitamente para começar com um projeto novo ao carregar. Já um `send({ project: ... })` posterior substitui o projeto por padrão.

## <a name="troubleshooting"></a>Solução de problemas

- **A conexão falha:** verifique se o iframe carregou uma build de incorporação, se a origem passada ao construtor corresponde exatamente à origem dele e se o navegador suporta `MessageChannel`. Permita mais tentativas se o carregamento demorar mais que a janela de tentativas padrão.
- **Aguardar `send()` trava ou faltam argumentos nos eventos:** use o iframe e o wrapper atualizados juntos. Builds antigas não confirmam as solicitações de configuração e enviam payloads de eventos incompatíveis.
- **Arquivos somem depois de abrir um projeto:** inclua `appendFiles: true` ao enviar o nome de um projeto existente.
- **Abrir um arquivo falha:** use o caminho relativo ao projeto, incluindo as pastas, e aguarde primeiro a solicitação que o cria.
- **Arquivos remotos ou a configuração não carregam:** verifique a URL e as permissões de CORS a partir da origem do iframe, e não só a partir da sua página.
- **Definir o texto não atualiza a pré-visualização da página:** `editor.text` é silencioso; atualize a interface da sua página com `await editor.getText()` depois que `send()` resolver.
