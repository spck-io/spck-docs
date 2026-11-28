# <a name="cli-configuration"></a>Configuração da CLI

<a name="configuration"></a>

As configurações de cada projeto ficam em `.spck-editor/config/spck-cli.config.json`. Essa pasta `config` é um link para `~/.spck-editor/projects/<project-id>/`, então os segredos ficam fora do seu projeto.

A maioria das opções também pode ser ligada ou desligada pelo [painel](./cli#dashboard), sem editar o arquivo.

## <a name="default-config"></a>Configuração padrão

```json
{
  "version": 1,
  "root": "/path/to/your/project",
  "name": "My Project",
  "terminal": {
    "enabled": true,
    "compactPrompt": true,
    "maxBufferedLines": 5000,
    "maxTerminals": 10
  },
  "security": {
    "userAuthenticationEnabled": false,
    "requirePin": false
  },
  "filesystem": {
    "maxFileSize": "10MB",
    "watchIgnorePatterns": [
      "**/.git/**",
      "**/.spck-editor/**",
      "**/node_modules/**",
      "**/*.log",
      "**/.DS_Store",
      "**/dist/**",
      "**/build/**"
    ]
  },
  "browserProxy": { "enabled": true },
  "acp": { "enabled": true }
}
```

As opções que não estão no arquivo usam os valores padrão.

## <a name="options"></a>Opções

### <a name="terminal"></a>Terminal

| Opção | Padrão | Descrição |
| --- | --- | --- |
| `terminal.enabled` | `true` | Permite terminais. Tecla: `t`. |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | Prompt curto no Bash, Zsh, Fish e PowerShell: `folder $`, ou `folder #` como root. Seus arquivos de configuração do shell não são alterados. Vale para novos terminais. Tecla: `p`. |
| `terminal.maxBufferedLines` | `5000` | Histórico de rolagem mantido por terminal. |
| `terminal.maxTerminals` | `10` | Terminais abertos ao mesmo tempo. |

### <a name="files"></a>Arquivos

| Opção | Padrão | Descrição |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | Maior arquivo que o editor pode ler ou gravar, como `"50MB"`. |
| `filesystem.watchIgnorePatterns` | Pastas de build e de dependências | Caminhos que não são monitorados para alterações. Adicione mais para reduzir o uso de CPU. |
| `filesystem.followLinksOutsideRoot` | `false` | Permite links simbólicos e junções que levam para fora da pasta raiz. |

### <a name="features"></a>Recursos

| Opção | Padrão | Descrição |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | Permite que o editor pré-visualize servidores rodando neste computador. Tecla: `b`. |
| <a name="acp-settings"></a>`acp.enabled` | `true` | Permite que o editor execute um [agente de IA](./cli-acp) local neste computador. O agente pode executar comandos e editar arquivos. Tecla: `a`. |
| `languageServer.enabled` | `true` | Language servers remotos de TypeScript e Python. Tecla: `s`, ou `--no-language-server`. Reinicie para aplicar. |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | Permite conexões diretas pela [Via Rápida](./cli#fast-lane). Desative em redes que bloqueiam tráfego peer-to-peer. Tecla: `f`. Reinicie para aplicar. |

### <a name="security-options"></a>Segurança

| Opção | Padrão | Descrição |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | Pede um PIN quando um editor se conecta. Tecla: `i`. |
| `security.userAuthenticationEnabled` | `false` | Também verifica a conta Spck do editor. Não é compatível com o Lite. Tecla: `u`. Veja [abaixo](#user-authentication). |

## <a name="pin"></a>PIN de conexão

Pressione `i` no painel e digite e confirme um PIN de 4 a 6 dígitos. A partir daí, os editores mostram um teclado numérico antes de acessar arquivos, Git, terminais, pré-visualização ou agentes.

- O PIN não é salvo no celular nem incluído no QR code. A configuração guarda apenas um hash com salt.
- Cinco tentativas erradas bloqueiam a entrada por 60 segundos, em todos os dispositivos.
- Ele vale para novas conexões e reconexões. Os editores já conectados continuam conectados.
- Pressione `i` de novo para desativá-lo. Ao reativar, um novo PIN é pedido.

## <a name="security"></a>Segurança

- **Criptografado:** o tráfego pelo relay usa TLS (WSS/HTTPS). A [Via Rápida](./cli#fast-lane) usa a criptografia do WebRTC (DTLS).
- **Assinado:** cada solicitação é assinada com um segredo gerado no seu computador. O segredo nunca é enviado pela internet. Não escaneie o QR code com apps de terceiros.

**Boas práticas:**

1. Mantenha `.spck-editor/` no `.gitignore`. A configuração inicial oferece adicioná-lo.
2. Sirva apenas a pasta de que você precisa: `spck --root /path/to/project`, e não a sua pasta pessoal.
3. Desative o que você não usa: `terminal`, `browserProxy` ou `acp`.
4. Em máquinas compartilhadas, execute `spck --logout` quando terminar.

## <a name="user-authentication"></a>Verificação de usuário

As solicitações são sempre assinadas. A verificação de usuário adiciona uma segunda checagem: o editor precisa provar que está conectado à sua conta Spck.

| | Desativada (padrão) | Ativada |
| --- | --- | --- |
| Proteção | Solicitações assinadas | Solicitações assinadas + checagem da conta |
| Primeira conexão | Rápida | De 2 a 20 segundos mais lenta |
| Spck Editor Lite | Funciona | **Não consegue conectar** |
| Precisa de internet para renovar o token | Não | Sim |

Ative-a se a CLI roda em um servidor exposto à internet e você não usa o Lite:

```json
{ "security": { "userAuthenticationEnabled": true } }
```

