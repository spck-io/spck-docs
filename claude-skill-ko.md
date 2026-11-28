# <a name="claude-skill"></a>Claude 스킬: Spck CLI를 Linux 서비스로 실행

이 [Claude Code 스킬](https://docs.claude.com/en/docs/claude-code/skills)은 Spck CLI를 `systemd` 서비스로 설정해, 부팅할 때 시작되고 중단되면 다시 시작되게 합니다. Claude Code에 "spck를 서비스로 실행해 줘"라고 요청하면 시스템을 확인하고, 실제 경로로 유닛 파일을 작성해 설치한 뒤, 실행 중인지 확인합니다.

[수동 설정](./tmux#linux-service)과 같은 작업을 하면서, 직접 할 때 놓치기 쉬운 확인까지 해 줍니다.

## <a name="download"></a><a name="installation"></a>설치

**`spck`를 실행할 Linux 컴퓨터에** 스킬을 설치하세요. 원격 서버라면 SSH로 그 서버에서 Claude Code를 실행하세요.

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

또는 <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a>를 다운로드해 그 폴더에 저장하세요. 그런 다음 Claude Code를 시작하고 `/skills`를 실행해 `spck-cli-service`가 목록에 있는지 확인하세요. 없으면 Claude Code를 다시 시작하세요.

스킬을 쓰기 전에 `spck`를 대화형으로 한 번 실행해 로그인하세요.

## <a name="usage"></a>사용하기

평소 말투로 요청하면 됩니다. 예:

- "spck를 systemd 서비스로 설치해 줘"
- "부팅할 때 Spck CLI가 시작되게 해 줘"
- "spck-cli.service가 계속 재시작되는데, 디버그해 줄래?"

Claude Code는 명령을 실행하기 전마다 묻습니다. 특히 `/etc/systemd/system/`에 쓰는 `sudo` 명령은 꼭 검토하세요.

## <a name="what-the-skill-does"></a>확인하는 항목

<a name="why-a-skill-instead-of-copy-paste"></a>

- 컴퓨터가 `systemd`를 쓰는 Linux인지.
- `ExecStart`가 `spck`의 절대 경로를 쓰는지. 로그인 셸의 `PATH`는 systemd에서 쓸 수 없습니다.
- Node가 `nvm`으로 설치되지 않았는지. 그렇게 설치한 Node는 업그레이드할 때마다 경로가 바뀌어 서비스가 깨집니다.
- 로그인했는지(`~/.spck-editor/.credentials.json`이 있는지). 없으면 서비스가 조용히 종료됩니다.
- 서비스 사용자가 프로젝트 폴더를 소유하는지. 그렇지 않으면 CLI가 `EACCES`로 실패하고 계속 재시작됩니다.
- 헤드리스 서버의 사용자 서비스에 `loginctl enable-linger`가 설정되어 있는지. 그래야 로그인 세션 없이도 실행됩니다.

그런 다음 **사용자 서비스**(`~/.config/systemd/user/spck-cli.service`, `sudo` 불필요)와 **시스템 서비스**(`/etc/systemd/system/spck-cli.service`) 중 하나를 골라 활성화하고, 로그를 확인해 CLI가 릴레이에 연결되었는지 확인합니다. 나중에 서비스가 고장 나면, 스킬은 Claude Code가 파일을 다시 쓰기만 하는 대신 원인을 진단하도록 돕습니다.

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>제거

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
