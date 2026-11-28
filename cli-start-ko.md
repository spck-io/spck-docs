# <a name="getting-started"></a>Spck CLI 시작하기

<a name="overview"></a>

Spck CLI는 휴대폰이나 태블릿의 Spck Editor를 컴퓨터나 서버의 폴더에 연결합니다. 휴대폰에서 실제 파일을 편집하고 Git, 터미널, 로컬 서버 미리보기, 로컬 AI 에이전트를 사용할 수 있습니다. 트래픽은 암호화된 릴레이를 거치며, 서포터와 금 플랜에서는 [패스트 레인](./cli#fast-lane)으로 직접 연결됩니다.

![Spck Editor에서 원격 프로젝트 편집하기](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[홍보 영상 보기](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>요구 사항

| 요구 사항 | 세부 정보 |
| --- | --- |
| Node.js | 22.22.2+, 24.15.0+ 또는 26.0.0+ |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) 또는 [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Spck 계정 | 무료 계정은 하루 30분입니다. 서포터와 금은 무제한입니다. Lite는 CLI가 로그인한 계정의 플랜을 따릅니다([자세히](./plans#remote-projects)). |
| Git 2.20+ (선택) | 원격 프로젝트에서 Git을 쓰려면 필요 |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (선택) | 프로젝트 검색이 훨씬 빨라짐 |

## <a name="installation"></a>설치

설치하지 않고 실행하기:

```bash
npx spck@latest
```

또는 전역으로 설치한 다음 `spck`를 실행하세요.

```bash
npm install -g spck
```

전역 설치는 `npm install -g spck@latest`로 업데이트합니다.

## <a name="first-time-setup"></a>처음 실행하기

프로젝트 폴더에서 `spck`를 실행하세요. 설정 마법사는 다음을 진행합니다.

1. **로그인합니다.** Enter를 누르면 브라우저가 열리고 Spck 계정에 로그인할 수 있습니다. 브라우저가 이 컴퓨터에 접근할 수 없다면, 로그인 QR 코드를 스캔하거나 출력된 링크를 다른 기기에서 여세요.
2. **프로젝트를 설정합니다.** 편집기가 접근할 수 있는 루트 폴더(기본값: 현재 폴더)와 표시 이름을 정합니다.
3. **비밀 정보를 보호합니다.** 폴더에 `.gitignore`가 있으면 마법사가 `.spck-editor/`를 추가할지 묻습니다. **Y**를 선택하세요. 이 폴더는 연결 비밀 정보로 연결됩니다.

로그인 정보는 `~/.spck-editor/.credentials.json`에 저장됩니다. 나중에 이 설정을 바꾸려면 `spck --setup`을 실행하세요.

## <a name="connecting"></a>Spck Editor에서 연결하기

1. Spck Editor에서 **프로젝트 → CLI에 연결**을 엽니다.
2. QR 아이콘을 탭하고 터미널의 코드를 스캔합니다. 휴대폰의 카메라 앱으로 스캔해도 됩니다.
3. CLI가 [PIN](./cli-config#connection-pin)을 요청하면 입력합니다.

스캔할 수 없나요? 같은 대화 상자에서 터미널에 표시된 **클라이언트 ID**와 **비밀**을 입력한 다음 **연결**을 탭하세요.

QR 코드는 편집기가 처음 연결될 때까지 표시됩니다. 그 뒤로 `spck`는 [대시보드](./cli#dashboard)를 엽니다. 코드를 다시 보려면 `c`를 누르세요. 코드가 다 보이지 않으면 터미널 창을 키우세요.

## <a name="next-steps"></a>다음 단계

- [CLI 참조](./cli): 명령, 대시보드 키, 릴레이, 패스트 레인, 한도, 문제 해결
- [구성](./cli-config): 터미널, 파일, 보안, PIN 설정
- [AI 코딩 에이전트 (ACP)](./cli-acp): 휴대폰에서 Claude Code, Codex, Gemini CLI 조작
- [파일 전송](./cli-file-transfer): 휴대폰과 컴퓨터 간 파일 복사
- [Tmux 사용하기](./tmux): 연결을 끊은 뒤에도 세션 유지
