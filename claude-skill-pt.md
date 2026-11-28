# <a name="claude-skill"></a>Skill do Claude: rodar o Spck CLI como serviço Linux

Esta [skill do Claude Code](https://docs.claude.com/en/docs/claude-code/skills) configura o Spck CLI como um serviço do `systemd`, para que ele inicie com o sistema e reinicie se travar. Peça ao Claude Code para "rodar o spck como serviço" e ele verifica o seu sistema, escreve o arquivo de unidade com os seus caminhos reais, instala-o e confirma que está rodando.

Ela faz o mesmo que a [configuração manual](./tmux#linux-service), mais as verificações que é fácil esquecer à mão.

## <a name="download"></a><a name="installation"></a>Instalar

Instale a skill **na máquina Linux que vai executar o `spck`**. Para um servidor remoto, execute o Claude Code nesse servidor por SSH.

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

Ou baixe o <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> e salve-o nessa pasta. Depois inicie o Claude Code e execute `/skills` para conferir se `spck-cli-service` aparece na lista. Se não aparecer, reinicie o Claude Code.

Antes de usar a skill, execute `spck` uma vez de forma interativa para que ele faça login.

## <a name="usage"></a>Usar

Peça em linguagem natural, por exemplo:

- "Instale o spck como serviço do systemd"
- "Faça o Spck CLI iniciar com o sistema"
- "Meu spck-cli.service fica reiniciando, pode depurar?"

O Claude Code pergunta antes de cada comando. Revise-os, principalmente os comandos `sudo` que gravam em `/etc/systemd/system/`.

## <a name="what-the-skill-does"></a>O que ela verifica

<a name="why-a-skill-instead-of-copy-paste"></a>

- A máquina roda Linux com `systemd`.
- `ExecStart` usa o caminho absoluto do `spck`. O `PATH` de um shell de login não está disponível para o systemd.
- O Node não foi instalado pelo `nvm`, cujos caminhos mudam a cada atualização do Node e quebram o serviço.
- Você já fez login (`~/.spck-editor/.credentials.json` existe). Sem isso, o serviço encerra sem avisar.
- O usuário do serviço é dono da pasta do projeto. Caso contrário, a CLI falha com `EACCES` e reinicia em loop.
- Os serviços de usuário em servidores sem interface gráfica têm `loginctl enable-linger`, para rodarem sem uma sessão de login.

Depois ela escolhe um **serviço de usuário** (`~/.config/systemd/user/spck-cli.service`, sem `sudo`) ou um **serviço de sistema** (`/etc/systemd/system/spck-cli.service`), ativa-o e confere os logs para confirmar que a CLI chegou ao relay. Se o serviço quebrar mais tarde, a skill ajuda o Claude Code a diagnosticá-lo, em vez de só reescrever o arquivo.

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>Desinstalar

```bash
# User service
systemctl --user disable --now spck-cli
rm ~/.config/systemd/user/spck-cli.service
systemctl --user daemon-reload

# System service
sudo systemctl disable --now spck-cli
sudo rm /etc/systemd/system/spck-cli.service
sudo systemctl daemon-reload

# The skill itself
rm -rf ~/.claude/skills/spck-cli-service
```
