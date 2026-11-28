# <a name="cli-reference"></a>CLI 참조

<a name="key-features"></a>

CLI가 처음인가요? [시작하기](./cli-start)부터 보세요.

## <a name="commands"></a>명령

<a name="cli-commands"></a>

| 명령 | 기능 |
| --- | --- |
| `spck` | 현재 폴더에서 CLI 시작 |
| `spck --setup` | 설정 마법사 다시 실행 |
| `spck --account` | 계정 이메일과 구독 표시 |
| `spck --logout` | 로그아웃하고 저장된 자격 증명과 연결 설정 삭제 |
| `spck -r <dir>`, `--root <dir>` | 이번 실행에서 다른 폴더 제공 |
| `spck -c <file>`, `--config <file>` | 다른 [구성 파일](./cli-config) 사용 |
| `spck -s <host>`, `--server <host>` | 특정 [릴레이 서버](#relay-server) 사용 |
| `spck --no-language-server` | 원격 TypeScript 및 Python 언어 서버 끄기 |
| `spck --locale <code>` | `en`, `ja`, `zh-Hans` 등 CLI 언어 설정 |
| `spck -h`, `spck -v` | 도움말 또는 버전 표시 |

## <a name="dashboard"></a>대시보드

대화형 터미널에서 `spck`를 실행하면 전체 화면 대시보드가 열립니다. 연결된 편집기, 핑, 연결 유형(릴레이 또는 패스트 레인), 설정이 표시됩니다. 파이프나 서비스에서 실행하면 대신 일반 로그를 출력합니다.

| 화면 | 키 |
| --- | --- |
| 메인 | `l` 로그 · `c` QR 코드 · `r` 릴레이 · `m` 터미널 · `w` 컴퓨터 절전 방지 · `q` `q` 종료 |
| 설정 (메인 화면) | `t` 터미널 · `b` 브라우저 미리보기 · `a` AI 에이전트 · `s` 언어 서버 · `u` 사용자 확인 · `f` 패스트 레인 · `p` 간결한 프롬프트 · `i` PIN 요구 |
| 로그 | `↑` `↓` 또는 `j` `k` 스크롤 · `PgUp` `PgDn` 페이지 이동 · `←` `→` 좌우 이동 · `g` `G` 맨 위 / 맨 아래 · `Esc` 뒤로 |
| 터미널 | `↑` `↓` 또는 `j` `k` 선택 · `x` `x` 닫기 · `Esc` 뒤로 |
| 릴레이 | `↑` `↓` 선택 · `Enter` 전환 · `Esc` 뒤로 |

`Ctrl+L`은 화면을 다시 그립니다. `Ctrl+C`는 종료하며, 한 번 더 누르면 즉시 끝납니다.

## <a name="relay-server"></a>릴레이 서버

CLI와 편집기는 릴레이 서버를 통해 만납니다. 처음 실행할 때 CLI가 가장 빠른 릴레이를 골라 기억합니다.

| 릴레이 | 호스트 |
| --- | --- |
| Relay US | `cli-na-1.spck.io` |
| Relay EU | `cli-eu-1.spck.io` |
| Relay Asia | `cli-ea-1.spck.io` |

**편집기에서는 릴레이를 고르지 않습니다.** QR 코드에 CLI의 릴레이가 담겨 있습니다. 클라이언트 ID를 직접 입력하면 편집기는 가장 가까운 릴레이에서 시작하고, 그 릴레이가 CLI의 릴레이로 연결을 넘겨줍니다.

바꾸려면 대시보드에서 `r`을 눌러 각 릴레이의 핑을 확인하거나, `spck -s <host>`로 시작하세요. 선택한 릴레이는 저장됩니다. 이전 호스트 `cli-sa-1`과 `cli-sas-1`도 계속 작동하며, 각각 Relay US와 Relay Asia를 가리킵니다.

## <a name="fast-lane"></a>패스트 레인

패스트 레인은 모든 메시지를 릴레이로 보내는 대신, WebRTC로 편집기를 CLI에 **직접** 연결합니다. 평균 약 2배 빨라서 파일, 검색, Git, 터미널의 반응이 더 빠릅니다. 연결을 설정할 때는 여전히 릴레이를 사용합니다.

**요구 사항:** CLI가 로그인한 계정의 서포터 또는 금 구독, Spck CLI 0.7.0+, 양쪽 기기의 WebRTC 지원.

**켜고 끄는 방법:**

- **편집기:** **CLI에 연결** 화면이나 연결을 편집할 때 **⚡ 패스트 레인** 스위치를 사용합니다. 서포터와 금에서는 새 연결에 기본으로 켜져 있고, Lite에서는 기본으로 꺼져 있습니다.
- **CLI:** 대시보드에서 `f`를 누르거나 [`fastLane.enabled`](./cli-config#fast-lane-settings)를 설정합니다. 적용하려면 CLI를 다시 시작하세요.

파일 패널에 현재 연결 방식이 표시됩니다. 예: `Fast Lane · 24 ms` 또는 `Relay · 80 ms`.

**패스트 레인이 연결되지 않으면** 편집기가 릴레이로 전환하고 이유를 알려 줍니다. 흔한 원인: 오래된 CLI(`npm i -g spck`), CLI에서 꺼진 패스트 레인, 한쪽에 WebRTC 없음, P2P 트래픽을 차단하는 네트워크.

**보안:** WebRTC는 트래픽을 암호화하며(DTLS), CLI의 로그인 증명은 해당 세션에만 묶입니다. 요청은 릴레이에서와 마찬가지로 계속 서명됩니다.

## <a name="connection-limits"></a>플랜과 한도

| 플랜 | 동시 CLI | 일일 시간 | 패스트 레인 |
| --- | :---: | :---: | :---: |
| 무료 | 1 | 30분 | — |
| 서포터 | 2 | 무제한 | ✓ |
| 금 | 5 | 무제한 | ✓ |

- 무료 일일 한도는 00:00 UTC에 초기화됩니다.
- 실행 중인 CLI마다 슬롯을 하나씩 사용합니다. CLI 하나에는 한 번에 편집기 하나만 연결할 수 있습니다.
- 한도는 Lite에서 연결할 때를 포함해 **CLI**가 로그인한 계정을 따릅니다. [플랜](./plans#remote-projects)을 참고하세요.
- 플랜을 확인하려면 `spck --account`를 실행하세요.

## <a name="troubleshooting"></a>문제 해결

<a name="daily-workflow"></a>

| 문제 | 해결 방법 |
| --- | --- |
| 편집기가 CLI를 찾지 못함 | 양쪽이 **같은 릴레이**를 쓰는지 확인하세요. 그다음 `spck --logout`과 `spck`를 시도하세요. 방화벽이 포트 443의 WebSocket 트래픽을 허용하는지 확인하세요. |
| "… 패스트 레인을 사용할 수 없어 릴레이를 사용합니다 …" | 릴레이를 통해 계속 연결되어 있습니다. 원인은 [패스트 레인](#fast-lane)을 참고하세요. |
| QR 코드가 스캔되지 않음 | Spck Editor의 **CLI에 연결**에서 스캔하거나 터미널 창을 키우세요. 코드에 비밀 정보가 들어 있으므로 서드파티 QR 앱은 쓰지 마세요. |
| 루트 디렉터리를 찾을 수 없음 | `spck --setup` 또는 `spck --root /correct/path`를 실행하세요. |
| 설정이 깨진 것 같음 | `spck --logout`을 실행한 다음 `spck --setup`을 실행하세요. |
| Git이 작동하지 않음 | Git 2.20+를 설치하고 `git --version`으로 확인하세요. |
| 검색이 느림 | ripgrep을 설치하세요(`brew install ripgrep`, `sudo apt-get install ripgrep` 또는 `choco install ripgrep`). CLI가 자동으로 찾습니다. |
| 권한 거부됨 | 파일을 소유한 사용자로 CLI를 실행하세요. `sudo`는 쓰지 마세요. |
| "Maximum of X CLI connections reached" | 실행 중인 다른 CLI를 닫거나 업그레이드하세요. [한도](#connection-limits)를 참고하세요. |
| "Daily free tier limit … reached" | 00:00 UTC 초기화를 기다리거나 서포터 또는 금으로 업그레이드하세요. |

<a name="support"></a>그래도 해결되지 않나요? [support@spck.io](mailto:support@spck.io)로 이메일을 보내거나 Spck Editor 설정의 **문제보고**를 사용하세요.
