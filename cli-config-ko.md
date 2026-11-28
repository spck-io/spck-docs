# <a name="cli-configuration"></a>CLI 구성

<a name="configuration"></a>

프로젝트마다 설정은 `.spck-editor/config/spck-cli.config.json`에 있습니다. 이 `config` 폴더는 `~/.spck-editor/projects/<project-id>/`로 연결되는 링크이므로, 비밀 정보는 프로젝트 밖에 보관됩니다.

대부분의 스위치는 파일을 편집하지 않고 [대시보드](./cli#dashboard)에서도 바꿀 수 있습니다.

## <a name="default-config"></a>기본 구성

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

파일에 없는 옵션은 기본값을 사용합니다.

## <a name="options"></a>옵션

### <a name="terminal"></a>터미널

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `terminal.enabled` | `true` | 터미널을 허용합니다. 키: `t`. |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | Bash, Zsh, Fish, PowerShell에서 짧은 프롬프트를 씁니다: `folder $`, root일 때는 `folder #`. 셸 구성 파일은 바뀌지 않습니다. 새 터미널에 적용됩니다. 키: `p`. |
| `terminal.maxBufferedLines` | `5000` | 터미널마다 보관하는 스크롤백 줄 수. |
| `terminal.maxTerminals` | `10` | 동시에 열 수 있는 터미널 수. |

### <a name="files"></a>파일

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | 편집기가 읽거나 쓸 수 있는 최대 파일 크기. 예: `"50MB"`. |
| `filesystem.watchIgnorePatterns` | 빌드 및 의존성 폴더 | 변경을 감시하지 않을 경로. 더 추가하면 CPU 사용량이 줄어듭니다. |
| `filesystem.followLinksOutsideRoot` | `false` | 루트 폴더 밖을 가리키는 심볼릭 링크와 정션을 허용합니다. |

### <a name="features"></a>기능

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | 편집기가 이 컴퓨터에서 실행 중인 서버를 미리 볼 수 있게 합니다. 키: `b`. |
| <a name="acp-settings"></a>`acp.enabled` | `true` | 편집기가 이 컴퓨터에서 로컬 [AI 에이전트](./cli-acp)를 실행할 수 있게 합니다. 에이전트는 명령을 실행하고 파일을 편집할 수 있습니다. 키: `a`. |
| `languageServer.enabled` | `true` | 원격 TypeScript 및 Python 언어 서버. 키: `s` 또는 `--no-language-server`. 적용하려면 다시 시작하세요. |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | 직접 [패스트 레인](./cli#fast-lane) 연결을 허용합니다. P2P 트래픽을 차단하는 네트워크에서는 끄세요. 키: `f`. 적용하려면 다시 시작하세요. |

### <a name="security-options"></a>보안

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | 편집기가 연결할 때 PIN을 요구합니다. 키: `i`. |
| `security.userAuthenticationEnabled` | `false` | 편집기의 Spck 계정도 확인합니다. Lite는 지원하지 않습니다. 키: `u`. [아래](#user-authentication)를 참고하세요. |

## <a name="pin"></a>연결 PIN

대시보드에서 `i`를 누른 다음 4–6자리 PIN을 입력하고 확인하세요. 그러면 편집기는 파일, Git, 터미널, 미리보기, 에이전트에 접근하기 전에 키패드를 표시합니다.

- PIN은 휴대폰에 저장되지 않고 QR 코드에도 들어가지 않습니다. 구성에는 솔트를 적용한 해시만 저장됩니다.
- 5번 틀리면 모든 기기에서 60초 동안 입력이 잠깁니다.
- 새 연결과 재연결에 적용됩니다. 이미 연결된 편집기는 연결이 유지됩니다.
- 끄려면 `i`를 다시 누르세요. 다시 켜면 새 PIN을 묻습니다.

## <a name="security"></a>보안

- **암호화:** 릴레이 트래픽은 TLS(WSS/HTTPS)를 사용합니다. [패스트 레인](./cli#fast-lane)은 WebRTC 암호화(DTLS)를 사용합니다.
- **서명:** 모든 요청은 컴퓨터에서 생성한 비밀 키로 서명됩니다. 비밀 키는 인터넷으로 전송되지 않습니다. QR 코드를 서드파티 앱으로 스캔하지 마세요.

**권장 사항:**

1. `.spck-editor/`를 `.gitignore`에 두세요. 설정 과정에서 추가할지 묻습니다.
2. 필요한 폴더만 제공하세요: 홈 폴더가 아니라 `spck --root /path/to/project`.
3. 쓰지 않는 기능은 끄세요: `terminal`, `browserProxy`, `acp`.
4. 공용 컴퓨터에서는 작업을 마친 뒤 `spck --logout`을 실행하세요.

## <a name="user-authentication"></a>사용자 확인

요청은 항상 서명됩니다. 사용자 확인은 두 번째 검사를 추가합니다. 편집기가 내 Spck 계정에 로그인되어 있음을 증명해야 합니다.

| | 끔 (기본값) | 켬 |
| --- | --- | --- |
| 보호 | 서명된 요청 | 서명된 요청 + 계정 확인 |
| 첫 연결 | 빠름 | 2–20초 더 느림 |
| Spck Editor Lite | 작동 | **연결 불가** |
| 토큰 갱신에 인터넷 필요 | 아니요 | 예 |

CLI가 인터넷에 노출된 서버에서 실행되고 Lite를 쓰지 않는다면 켜세요.

```json
{ "security": { "userAuthenticationEnabled": true } }
```

