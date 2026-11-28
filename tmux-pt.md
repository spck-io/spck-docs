# <a name="tmux"></a>Usando o tmux com o Spck CLI

O tmux mantém as sessões de terminal rodando depois que você fecha a janela ou perde a conexão SSH. Use-o para:

- [Compartilhar uma sessão entre o computador e o celular](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile), como um agente de IA em execução.
- [Manter a CLI rodando em um servidor remoto](#use-case-2-persistent-cli-on-a-remote-server) depois que o SSH desconecta.

## <a name="installation"></a>Instalar

<div class="ptabs">
  <div class="ptabs-nav">
    <button type="button" class="ptabs-btn" data-tab="mac">macOS</button>
    <button type="button" class="ptabs-btn" data-tab="linux">Linux</button>
    <button type="button" class="ptabs-btn" data-tab="windows">Windows (WSL)</button>
  </div>
  <div class="ptabs-body">
    <div class="ptabs-pane" data-tab="mac">

```bash
brew install tmux
```

</div>
    <div class="ptabs-pane" data-tab="linux">

```bash
sudo apt-get install tmux   # Ubuntu / Debian
sudo dnf install tmux       # Fedora / RHEL
sudo pacman -S tmux         # Arch
```

</div>
    <div class="ptabs-pane" data-tab="windows">

O tmux precisa de Linux. Instale o [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) pelo PowerShell como administrador e depois instale o tmux dentro dele:

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>Compartilhar uma sessão entre o computador e o celular

1. No computador, inicie uma sessão com nome e execute sua ferramenta nela:

   ```bash
   tmux new -s code
   claude
   ```

2. No celular, conecte o Spck Editor à CLI, abra um terminal e entre na sessão:

   ```bash
   tmux attach -t code
   ```

As duas telas mostram a mesma sessão ao vivo, incluindo o histórico de rolagem. Execute `tmux attach -t code` no computador para retomá-la.

> Para conversar com o Claude Code, o Codex ou o Gemini CLI em vez de acompanhar o terminal deles, use o [ACP](./cli-acp).

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>Manter a CLI rodando em um servidor

Pelo SSH, a CLI para quando a conexão termina. Em vez disso, inicie-a dentro do tmux:

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

Pressione **Ctrl+B** e depois **D** para se desanexar da sessão. Agora você pode fechar o SSH; a CLI continua rodando e o Spck Editor ainda consegue se conectar.

Para voltar a ela depois:

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>Alternativa: executar como serviço Linux

Para iniciar a CLI com o sistema e reiniciá-la se ela travar, execute-a como um serviço do systemd. A [Skill do Claude](./claude-skill) pode configurar isso para você, ou faça à mão:

1. Instale a CLI globalmente (`npm install -g spck`) e execute `spck` uma vez na pasta do projeto, para que ela faça login e salve suas configurações.
2. Crie `/etc/systemd/system/spck-cli.service`. Use o seu nome de usuário, o caminho do seu projeto e a saída de `which spck`:

   ```ini
   [Unit]
   Description=Spck CLI
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=simple
   User=your-username
   WorkingDirectory=/path/to/your/project
   ExecStart=/usr/local/bin/spck
   Restart=on-failure
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

3. Inicie o serviço e confira se ele está rodando:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Comandos do tmux

| Comando | Ação |
| --- | --- |
| `tmux new -s name` | Inicia uma sessão com nome |
| `tmux attach -t name` | Entra em uma sessão |
| `tmux ls` | Lista as sessões |
| `tmux kill-session -t name` | Encerra uma sessão |
| Ctrl+B, D | Desanexa (a sessão continua rodando) |
| Ctrl+B, C / N / P | Janela nova / próxima / anterior |
| Ctrl+B, [ | Modo de rolagem (Q para sair) |
