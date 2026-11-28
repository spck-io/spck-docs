# <a name="cli-reference"></a>Referência CLI

<a name="key-features"></a>

Primeira vez com a CLI? Comece por [Primeiros passos](./cli-start).

## <a name="commands"></a>Comandos

<a name="cli-commands"></a>

| Comando | O que faz |
| --- | --- |
| `spck` | Inicia a CLI na pasta atual |
| `spck --setup` | Executa o assistente de configuração de novo |
| `spck --account` | Mostra o e-mail e a assinatura da sua conta |
| `spck --logout` | Sai da conta e apaga as credenciais e as configurações de conexão salvas |
| `spck -r <dir>`, `--root <dir>` | Serve outra pasta nesta execução |
| `spck -c <file>`, `--config <file>` | Usa outro [arquivo de configuração](./cli-config) |
| `spck -s <host>`, `--server <host>` | Usa um [servidor de relay](#relay-server) específico |
| `spck --no-language-server` | Desativa os language servers remotos de TypeScript e Python |
| `spck --locale <code>` | Define o idioma da CLI, como `en`, `ja` ou `zh-Hans` |
| `spck -h`, `spck -v` | Mostra a ajuda ou a versão |

## <a name="dashboard"></a>Painel

Em um terminal interativo, `spck` abre um painel em tela cheia. Ele mostra os editores conectados, o ping, o tipo de conexão (Relay ou Via Rápida) e as configurações. Quando executado a partir de um pipe ou de um serviço, ele imprime logs simples.

| Visão | Teclas |
| --- | --- |
| Principal | `l` logs · `c` QR code · `r` relays · `m` terminais · `w` manter o computador acordado · `q` `q` sair |
| Configurações (visão principal) | `t` terminal · `b` pré-visualização no navegador · `a` agentes de IA · `s` language server · `u` verificação de usuário · `f` Via Rápida · `p` prompt compacto · `i` exigir PIN |
| Logs | `↑` `↓` ou `j` `k` rolar · `PgUp` `PgDn` página · `←` `→` deslocar · `g` `G` início / fim · `Esc` voltar |
| Terminais | `↑` `↓` ou `j` `k` selecionar · `x` `x` fechar · `Esc` voltar |
| Relays | `↑` `↓` selecionar · `Enter` trocar · `Esc` voltar |

`Ctrl+L` redesenha a tela. `Ctrl+C` sai; pressione de novo para sair imediatamente.

## <a name="relay-server"></a>Servidores de relay

A CLI e o editor se encontram por um servidor de relay. Na primeira execução, a CLI escolhe o mais rápido e o memoriza.

| Relay | Host |
| --- | --- |
| Relay US | `cli-na-1.spck.io` |
| Relay EU | `cli-eu-1.spck.io` |
| Relay Asia | `cli-ea-1.spck.io` |

**Você não escolhe um relay no editor.** O QR code leva o relay da CLI. Quando você digita o ID do Cliente manualmente, o editor começa pelo relay mais próximo, que o encaminha para o relay da CLI.

Para trocar, pressione `r` no painel para ver o ping de cada relay, ou inicie com `spck -s <host>`. Sua escolha fica salva. Os hosts antigos `cli-sa-1` e `cli-sas-1` ainda funcionam e apontam para Relay US e Relay Asia.

## <a name="fast-lane"></a>Via Rápida

A Via Rápida conecta o editor **diretamente** à CLI por WebRTC, em vez de passar cada mensagem pelo relay. Ela é, em média, cerca de 2× mais rápida, então arquivos, pesquisa, Git e terminais respondem melhor. O relay continua sendo usado para estabelecer a conexão.

**Requer:** uma assinatura Torcedor ou Ouro na conta em que a CLI está conectada, Spck CLI 0.7.0+ e suporte a WebRTC nos dois dispositivos.

**Ativar ou desativar:**

- **Editor:** use a chave **⚡ Via Rápida** em **Conectar à CLI**, ou ao editar uma conexão. Ela vem ativada por padrão em novas conexões nos planos Torcedor e Ouro, e desativada por padrão no Lite.
- **CLI:** pressione `f` no painel ou defina [`fastLane.enabled`](./cli-config#fast-lane-settings). Reinicie a CLI para aplicar.

O painel Arquivos mostra em qual conexão você está, por exemplo `Fast Lane · 24 ms` ou `Relay · 80 ms`.

**Se a Via Rápida não conseguir conectar**, o editor volta para o relay e explica o motivo. Causas comuns: uma CLI desatualizada (`npm i -g spck`), a Via Rápida desativada na CLI, falta de WebRTC em um dos lados ou uma rede que bloqueia tráfego peer-to-peer.

**Segurança:** o WebRTC criptografa o tráfego (DTLS), e a prova de login da CLI fica vinculada exatamente àquela sessão. As solicitações continuam assinadas, como no relay.

## <a name="connection-limits"></a>Planos e limites

| Plano | CLIs ao mesmo tempo | Tempo diário | Via Rápida |
| --- | :---: | :---: | :---: |
| Grátis | 1 | 30 minutos | — |
| Torcedor | 2 | Ilimitado | ✓ |
| Ouro | 5 | Ilimitado | ✓ |

- O limite diário grátis é renovado às 00:00 UTC.
- Cada CLI em execução ocupa uma vaga. Um editor pode se conectar a uma CLI por vez.
- Os limites seguem a conta em que a **CLI** está conectada, inclusive quando você se conecta pelo Lite. Veja [Planos](./plans#remote-projects).
- Execute `spck --account` para ver o seu plano.

## <a name="troubleshooting"></a>Solução de problemas

<a name="daily-workflow"></a>

| Problema | Solução |
| --- | --- |
| O editor não encontra a CLI | Verifique se os dois usam o **mesmo relay**. Depois tente `spck --logout` e `spck`. Confirme que o firewall permite tráfego WebSocket na porta 443. |
| "Via Rápida indisponível … usando relay" | Você continua conectado pelo relay. Veja as causas em [Via Rápida](#fast-lane). |
| O QR code não escaneia | Escaneie pela opção **Conectar à CLI** no Spck Editor ou aumente o terminal. Evite apps de QR de terceiros: o código contém o seu segredo. |
| Pasta raiz não encontrada | Execute `spck --setup` ou `spck --root /correct/path`. |
| As configurações parecem quebradas | Execute `spck --logout` e depois `spck --setup`. |
| O Git não funciona | Instale o Git 2.20+ e confira com `git --version`. |
| A pesquisa está lenta | Instale o ripgrep (`brew install ripgrep`, `sudo apt-get install ripgrep` ou `choco install ripgrep`). A CLI o encontra automaticamente. |
| Permissão negada | Execute a CLI com o usuário dono dos arquivos. Não use `sudo`. |
| "Maximum of X CLI connections reached" | Feche outra CLI em execução ou faça upgrade. Veja os [limites](#connection-limits). |
| "Daily free tier limit … reached" | Espere a renovação às 00:00 UTC ou faça upgrade para Torcedor ou Ouro. |

<a name="support"></a>Ainda com problemas? Envie um e-mail para [support@spck.io](mailto:support@spck.io) ou use **Informar um Problema** nas preferências do Spck Editor.
