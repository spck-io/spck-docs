# <a name="ai-coding-agents-acp"></a>Agentes de IA para programação no celular (ACP)

Execute o **Claude Code**, o **OpenAI Codex** ou o **Gemini CLI** no seu computador e controle-o pelo **Chat de IA** do Spck Editor no celular. O agente trabalha nos seus arquivos reais com a sua própria assinatura de IA. O Spck CLI transporta as mensagens usando o protocolo aberto [Agent Client Protocol (ACP)](https://agentclientprotocol.com/).

![Controlando o Claude Code pelo celular com o Chat de IA do Spck Editor](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>Configurar

1. **Instale e inicie o [Spck CLI](./cli-start)** na pasta do seu projeto (versão 0.8.0 ou posterior).
2. **Entre no agente** no mesmo computador e com a mesma conta de usuário que executa a CLI:

   | Agente | Instalação | Login |
   | --- | --- | --- |
   | Claude Code | Incluído no Spck CLI | `claude` |
   | OpenAI Codex | Incluído no Spck CLI | `codex login` |
   | Gemini CLI | [Instale o `gemini`](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. **Conecte o Spck Editor** à CLI, abra o **Chat de IA** e escolha o agente no seletor.

O painel lista os agentes encontrados. Pressione `l` para ver detalhes se algum estiver faltando.

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

Cada agente mantém o próprio login no seu computador. O Spck Editor nunca vê essas credenciais. Se você mudar para outra máquina, entre de novo nela.

## <a name="acp-billing"></a>Cobrança e limites

O uso dos agentes é cobrado pelo seu provedor de IA (Anthropic, OpenAI ou Google), não pelo Spck. O Spck não cobra nada a mais e não usa a cota de IA do seu plano Spck nos chats via ACP.

> **Claude Code:** quando o Claude Code é controlado por uma ferramenta de terceiros como o Spck Editor, a Anthropic o conta em um **limite de uso separado** das suas sessões interativas do `claude`. Um deles pode acabar enquanto o outro ainda tem margem. Confira `/usage` no `claude`, o [Anthropic Console](https://platform.claude.com/usage) e [os custos do Claude Code](https://code.claude.com/docs/en/costs).

- **Codex:** usa seu login do ChatGPT ou sua chave de API da OpenAI, com os mesmos limites de quando você executa o `codex` por conta própria.
- **Gemini CLI:** usa sua conta Google ou sua chave de API do Gemini. Veja os [limites de uso do Gemini](https://ai.google.dev/gemini-api/docs/rate-limits).

**Plano Spck:** uma conta grátis (30 minutos de CLI por dia) é suficiente, no app completo e no Lite. Veja [Planos](./plans#feature-access).

## <a name="acp-vs-server-routed"></a>Agente local vs. Chat de IA na nuvem

| | Chat de IA na nuvem (sem CLI) | Agente local (ACP) |
| --- | --- | --- |
| Onde roda | Nos servidores do Spck | No seu computador |
| Arquivos | O projeto do editor | Os arquivos reais na raiz da CLI |
| Pago com | A cota de IA do seu plano Spck | A sua conta no provedor de IA |
| Precisa da CLI em execução | Não | Sim |
| Pedidos de permissão no celular | Quando necessário | Sim |

Os dois leem um arquivo `AGENTS.md` na raiz do projeto, então você pode dar instruções permanentes ao chat. Os agentes locais o leem por conta própria; o chat na nuvem o adiciona a cada prompt (até 20.000 caracteres).

Você pode alternar entre eles a qualquer momento no Chat de IA.

## <a name="acp-configuration"></a>Desativar o ACP

O ACP vem ativado por padrão. Para impedir que o Spck Editor execute agentes em um computador, pressione `a` no painel ou defina:

```json
{ "acp": { "enabled": false } }
```

Os agentes são detectados sempre que a CLI inicia. O Gemini CLI só aparece quando o `gemini` está instalado.

## <a name="acp-tmux"></a>Sessões longas

Se a conexão cair, o agente continua rodando e o chat se atualiza quando você reconecta. Mas fechar o terminal da CLI interrompe tudo. Para tarefas longas, inicie a CLI no [tmux](./tmux) ou execute-a como um [serviço Linux](./claude-skill).

## <a name="acp-faq"></a>Perguntas frequentes

**Posso usar o Claude Code no celular?** Sim. Entre com `claude` no seu computador, execute `spck`, conecte-se pelo Spck Editor e escolha o Claude Code no Chat de IA.

**Posso rodar o agente em um servidor em vez do meu notebook?** Sim. Qualquer máquina Linux ou macOS que rode o Spck CLI funciona.

**Funciona com o Lite?** Sim. No Lite, o Chat de IA usa apenas agentes locais. Mantenha a [verificação de usuário](./cli-config#user-authentication) desativada; com ela ativada, o Lite não consegue conectar.

## <a name="acp-troubleshooting"></a>Solução de problemas

| Problema | Solução |
| --- | --- |
| O agente não aparece no Chat de IA | Instale-o (só o Gemini), entre nele e verifique se o ACP está ativado (`a` no painel). Reinicie a CLI. |
| "ACP agent requires authentication" | Execute o login do agente no computador da CLI: `claude`, `codex login` ou `gemini`. |
| A sessão não inicia | O mesmo que acima. Depois confira os logs em `.spck-editor/logs/`. |
| Erros de limite de uso | A mensagem vem do seu provedor de IA. Confira a página de uso dele. No Claude Code, lembre-se do [limite separado](#acp-billing). |
| A CLI trava durante um chat | Execute `tail -f .spck-editor/logs/spck-*.log` enquanto reproduz o problema e envie a saída para [support@spck.io](mailto:support@spck.io). |
| O agente edita arquivos fora do projeto | Os agentes ficam limitados à pasta raiz da CLI. Informe o problema e restrinja o acesso com `spck --root`. |
