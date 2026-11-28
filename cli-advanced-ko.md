# <a name="cli-advanced-usage"></a>CLI 고급 사용법

<a name="cli-commands"></a>모든 명령과 대시보드 키는 [CLI 참조](./cli#commands)를 참고하세요.

## <a name="advanced-usage"></a>여러 프로젝트

프로젝트마다 CLI를 하나씩, 각자의 터미널에서 실행하세요. 각 CLI는 자체 구성과 연결을 유지하며, 플랜의 [CLI 슬롯](./cli#connection-limits)을 하나씩 사용합니다.

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

둘 다 Spck Editor의 **프로젝트** 패널에 나타납니다. [폴더 간 파일 복사](./cli-file-transfer)도 이 방법으로 합니다.

## <a name="custom-config"></a>사용자 지정 구성 파일

환경마다 별도의 구성을 두고 `-c`로 골라 쓰세요.

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

예를 들어 인터넷에 노출된 서버에서는 터미널을 끄고 [사용자 확인](./cli-config#user-authentication)을 켤 수 있습니다.

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>CPU 사용량 줄이기

CLI가 CPU를 많이 쓴다면 대개 너무 많은 파일을 감시하고 있기 때문입니다. 생성되는 폴더를 `watchIgnorePatterns`에 추가하세요.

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

`terminal.maxTerminals`를 낮춰도 됩니다.

## <a name="mobile-prompt"></a>짧은 셸 프롬프트

긴 프롬프트는 휴대폰 화면에서 줄이 바뀝니다. CLI는 Bash, Zsh, Fish, PowerShell에서 이미 [간결한 프롬프트](./cli-config#compact-prompt)(`folder $`)를 사용합니다. 다른 셸이나 나만의 프롬프트를 쓰려면 직접 설정하세요.

| 셸 | 추가할 내용 | 적용 방법 |
| --- | --- | --- |
| Bash (`~/.bashrc`) | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh (`~/.zshrc`) | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell (`$PROFILE`) | `function prompt { "$ " }` | `. $PROFILE` |
| 명령 프롬프트 | `PROMPT $$` | 현재 세션에만 적용됩니다. 계속 유지하려면 값이 `$$`인 `PROMPT` 환경 변수를 추가하세요. |

직접 프롬프트를 설정했다면 대시보드에서 `p`로 기본 제공 프롬프트를 끄세요.

## <a name="ai-coding-agents"></a>AI 에이전트와 긴 세션

- [AI 코딩 에이전트 (ACP)](./cli-acp): Spck Editor의 AI 채팅에서 Claude Code, Codex, Gemini CLI 실행.
- [Tmux 사용하기](./tmux): 연결을 끊은 뒤에도 CLI와 에이전트를 계속 실행.
- [Claude 스킬: Linux 서비스](./claude-skill): 부팅할 때 CLI 자동 시작.
