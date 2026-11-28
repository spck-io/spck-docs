# <a name="cli-advanced-usage"></a>Uso avançado da CLI

<a name="cli-commands"></a>Para ver todos os comandos e teclas do painel, consulte a [Referência CLI](./cli#commands).

## <a name="advanced-usage"></a>Vários projetos

Execute uma CLI por projeto, cada uma no seu próprio terminal. Cada uma mantém a própria configuração e a própria conexão, e cada uma ocupa uma das [vagas de CLI](./cli#connection-limits) do seu plano.

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

As duas aparecem no painel **Projetos** do Spck Editor. É assim também que você [copia arquivos entre pastas](./cli-file-transfer).

## <a name="custom-config"></a>Arquivos de configuração personalizados

Mantenha configurações separadas para cada cenário e escolha uma com `-c`:

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

Por exemplo, em um servidor exposto à internet, você pode desativar os terminais e ativar a [verificação de usuário](./cli-config#user-authentication):

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>Reduzir o uso de CPU

Se a CLI usa muita CPU, geralmente é porque está monitorando arquivos demais. Adicione as pastas geradas a `watchIgnorePatterns`:

```json
{
  "filesystem": {
    "watchIgnorePatterns": [
      "**/.git/**", "**/.spck-editor/**", "**/node_modules/**",
      "**/dist/**", "**/build/**", "**/.next/**", "**/coverage/**", "**/.cache/**"
    ]
  }
}
```

Você também pode diminuir `terminal.maxTerminals`.

## <a name="mobile-prompt"></a>Prompt curto no shell

Prompts longos quebram linha na tela do celular. A CLI já usa um [prompt compacto](./cli-config#compact-prompt) (`folder $`) no Bash, Zsh, Fish e PowerShell. Para outros shells, ou para um prompt seu, defina-o você mesmo:

| Shell | Adicione isto | Aplique com |
| --- | --- | --- |
| Bash (`~/.bashrc`) | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh (`~/.zshrc`) | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell (`$PROFILE`) | `function prompt { "$ " }` | `. $PROFILE` |
| Prompt de Comando | `PROMPT $$` | Apenas na sessão atual. Para mantê-lo, adicione uma variável de ambiente `PROMPT` com o valor `$$`. |

Se você definir seu próprio prompt, desative o integrado com `p` no painel.

## <a name="ai-coding-agents"></a>Agentes de IA e sessões longas

- [Agentes de IA (ACP)](./cli-acp): execute o Claude Code, o Codex ou o Gemini CLI pelo Chat de IA do Spck Editor.
- [Usando o tmux](./tmux): mantenha a CLI e os agentes rodando depois de desconectar.
- [Skill do Claude: serviço Linux](./claude-skill): inicie a CLI automaticamente com o sistema.
