# <a name="getting-started"></a>Primeiros passos com o Spck CLI

<a name="overview"></a>

O Spck CLI conecta o Spck Editor no seu celular ou tablet a uma pasta no seu computador ou servidor. Você edita os arquivos reais e usa Git, terminais, pré-visualização de servidores locais e agentes de IA locais pelo celular. O tráfego passa por um relay criptografado, ou vai direto pela [Via Rápida](./cli#fast-lane) nos planos Torcedor e Ouro.

![Editando um projeto remoto no Spck Editor](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[Assista ao vídeo de apresentação](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>Requisitos

| Requisito | Detalhes |
| --- | --- |
| Node.js | 22.22.2+, 24.15.0+ ou 26.0.0+ |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) ou [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Conta Spck | Contas grátis têm 30 minutos por dia. Torcedor e Ouro são ilimitados. O Lite usa o plano da conta em que a CLI está conectada ([detalhes](./plans#remote-projects)). |
| Git 2.20+ (opcional) | Para usar Git em projetos remotos |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (opcional) | Deixa a pesquisa no projeto muito mais rápida |

## <a name="installation"></a>Instalar

Execute sem instalar:

```bash
npx spck@latest
```

Ou instale globalmente e depois execute `spck`:

```bash
npm install -g spck
```

Atualize uma instalação global com `npm install -g spck@latest`.

## <a name="first-time-setup"></a>Primeira execução

Execute `spck` na pasta do seu projeto. O assistente de configuração:

1. **Faz o seu login.** Pressione Enter para abrir o navegador e entrar na sua conta Spck. Se o navegador não conseguir acessar este computador, escaneie o QR code de login ou abra o link exibido em outro dispositivo.
2. **Define o projeto.** Escolha a pasta raiz que o editor pode acessar (padrão: a pasta atual) e um nome de exibição.
3. **Protege os segredos.** Se a pasta tiver um `.gitignore`, o assistente oferece adicionar `.spck-editor/`. Escolha **Y**: essa pasta aponta para os segredos da sua conexão.

Seu login fica salvo em `~/.spck-editor/.credentials.json`. Execute `spck --setup` para mudar essas configurações depois.

## <a name="connecting"></a>Conectar pelo Spck Editor

1. No Spck Editor, abra **Projetos → Conectar à CLI**.
2. Toque no ícone de QR e escaneie o código no terminal. Você também pode escaneá-lo com o app Câmera do celular.
3. Se a CLI pedir um [PIN](./cli-config#connection-pin), digite-o.

Não consegue escanear? Na mesma caixa de diálogo, informe o **ID do Cliente** e o **Segredo** mostrados no terminal e toque em **Conectar**.

O QR code aparece até que um editor se conecte pela primeira vez. Depois disso, `spck` abre o [painel](./cli#dashboard); pressione `c` para mostrar o código de novo. Se o código não couber, aumente o terminal.

## <a name="next-steps"></a>Próximos passos

- [Referência CLI](./cli): comandos, teclas do painel, relays, Via Rápida, limites, solução de problemas
- [Configuração](./cli-config): terminal, arquivos, segurança e PIN
- [Agentes de IA (ACP)](./cli-acp): controle o Claude Code, o Codex ou o Gemini CLI pelo celular
- [Transferência de Arquivos](./cli-file-transfer): copie arquivos entre o celular e o computador
- [Usando o tmux](./tmux): mantenha as sessões rodando depois de desconectar
