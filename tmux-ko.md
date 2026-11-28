# <a name="tmux"></a>Spck CLI와 Tmux 함께 사용하기

Tmux는 창을 닫거나 SSH 연결이 끊겨도 터미널 세션을 계속 실행합니다. 다음과 같은 경우에 사용하세요.

- 실행 중인 AI 에이전트처럼 [하나의 세션을 컴퓨터와 휴대폰에서 함께 쓸 때](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile).
- SSH 연결이 끊긴 뒤에도 [원격 서버에서 CLI를 계속 실행할 때](#use-case-2-persistent-cli-on-a-remote-server).

## <a name="installation"></a>설치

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

Tmux는 Linux가 필요합니다. 관리자 권한 PowerShell에서 [WSL](https://learn.microsoft.com/en-us/windows/wsl/install)을 설치한 다음, 그 안에 tmux를 설치하세요.

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>컴퓨터와 휴대폰에서 세션 함께 쓰기

1. 컴퓨터에서 이름 있는 세션을 시작하고 그 안에서 도구를 실행합니다.

   ```bash
   tmux new -s code
   claude
   ```

2. 휴대폰에서 Spck Editor를 CLI에 연결하고, 터미널을 연 다음 세션에 연결합니다.

   ```bash
   tmux attach -t code
   ```

두 화면에 스크롤백을 포함한 같은 실시간 세션이 표시됩니다. 컴퓨터에서 다시 이어서 하려면 `tmux attach -t code`를 실행하세요.

> 터미널을 지켜보는 대신 Claude Code, Codex, Gemini CLI와 채팅하려면 [ACP](./cli-acp)를 사용하세요.

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>서버에서 CLI 계속 실행하기

SSH에서는 연결이 끝나면 CLI도 멈춥니다. 대신 tmux 안에서 시작하세요.

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

**Ctrl+B**를 누른 다음 **D**를 눌러 분리(detach)합니다. 이제 SSH를 닫아도 CLI는 계속 실행되고, Spck Editor에서 계속 연결할 수 있습니다.

나중에 다시 돌아가려면:

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>다른 방법: Linux 서비스로 실행

부팅할 때 CLI를 시작하고 중단되면 다시 시작하게 하려면 systemd 서비스로 실행하세요. [Claude 스킬](./claude-skill)로 설정할 수도 있고, 직접 설정할 수도 있습니다.

1. CLI를 전역으로 설치하고(`npm install -g spck`), 프로젝트 폴더에서 `spck`를 한 번 실행해 로그인하고 설정을 저장합니다.
2. `/etc/systemd/system/spck-cli.service`를 만듭니다. 내 사용자 이름, 프로젝트 경로, `which spck`의 출력을 사용하세요.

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

3. 서비스를 시작하고 실행 중인지 확인합니다.

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Tmux 명령

| 명령 | 동작 |
| --- | --- |
| `tmux new -s name` | 이름 있는 세션 시작 |
| `tmux attach -t name` | 세션에 연결 |
| `tmux ls` | 세션 목록 |
| `tmux kill-session -t name` | 세션 종료 |
| Ctrl+B, D | 분리 (세션은 계속 실행) |
| Ctrl+B, C / N / P | 새 창 / 다음 창 / 이전 창 |
| Ctrl+B, [ | 스크롤 모드 (Q로 종료) |
