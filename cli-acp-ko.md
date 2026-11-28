# <a name="ai-coding-agents-acp"></a>모바일에서 쓰는 AI 코딩 에이전트 (ACP)

컴퓨터에서 **Claude Code**, **OpenAI Codex**, **Gemini CLI**를 실행하고 휴대폰의 Spck Editor **AI 채팅**에서 조작하세요. 에이전트는 내 AI 구독으로 실제 파일을 작업합니다. Spck CLI는 공개 프로토콜인 [Agent Client Protocol (ACP)](https://agentclientprotocol.com/)로 메시지를 전달합니다.

![Spck Editor의 AI 채팅으로 휴대폰에서 Claude Code 조작하기](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>설정

1. 프로젝트 폴더에서 **[Spck CLI](./cli-start)를 설치하고 시작합니다** (버전 0.8.0 이상).
2. CLI를 실행하는 컴퓨터와 사용자 계정에서 **에이전트에 로그인합니다**.

   | 에이전트 | 설치 | 로그인 |
   | --- | --- | --- |
   | Claude Code | Spck CLI에 포함 | `claude` |
   | OpenAI Codex | Spck CLI에 포함 | `codex login` |
   | Gemini CLI | [`gemini` 설치](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. Spck Editor를 CLI에 **연결하고**, **AI 채팅**을 연 다음 전환기에서 에이전트를 고릅니다.

대시보드에 찾은 에이전트가 표시됩니다. 에이전트가 없으면 `l`을 눌러 자세한 내용을 확인하세요.

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

각 에이전트는 컴퓨터에 자체 로그인 정보를 보관합니다. Spck Editor는 이 자격 증명을 볼 수 없습니다. 다른 컴퓨터로 옮기면 그 컴퓨터에서 다시 로그인하세요.

## <a name="acp-billing"></a>요금과 한도

에이전트 사용 요금은 Spck가 아니라 AI 제공업체(Anthropic, OpenAI, Google)가 청구합니다. Spck는 추가 요금을 받지 않으며, ACP 채팅에 Spck AI 제공량을 쓰지 않습니다.

> **Claude Code:** Spck Editor 같은 서드파티 도구가 Claude Code를 조작하면, Anthropic은 이를 대화형 `claude` 세션과 **별도의 사용량 한도**로 계산합니다. 한쪽 한도를 다 써도 다른 쪽은 남아 있을 수 있습니다. `claude`의 `/usage`, [Anthropic Console](https://platform.claude.com/usage), [Claude Code 비용](https://code.claude.com/docs/en/costs)을 확인하세요.

- **Codex:** ChatGPT 로그인이나 OpenAI API 키를 사용하며, `codex`를 직접 실행할 때와 한도가 같습니다.
- **Gemini CLI:** Google 계정이나 Gemini API 키를 사용합니다. [Gemini 사용량 한도](https://ai.google.dev/gemini-api/docs/rate-limits)를 참고하세요.

**Spck 플랜:** 전체 앱과 Lite 모두 무료 계정(하루 30분의 CLI 시간)으로 충분합니다. [플랜](./plans#feature-access)을 참고하세요.

## <a name="acp-vs-server-routed"></a>로컬 에이전트와 클라우드 AI 채팅 비교

| | 클라우드 AI 채팅 (CLI 없음) | 로컬 에이전트 (ACP) |
| --- | --- | --- |
| 실행 위치 | Spck 서버 | 내 컴퓨터 |
| 파일 | 편집기의 프로젝트 | CLI 루트 아래의 실제 파일 |
| 결제 수단 | Spck 플랜의 AI 제공량 | AI 제공업체 계정 |
| CLI 실행 필요 | 아니요 | 예 |
| 휴대폰에서 권한 확인 | 필요한 경우 | 예 |

둘 다 프로젝트 루트의 `AGENTS.md` 파일을 읽으므로, 채팅에 항상 적용할 지침을 줄 수 있습니다. 로컬 에이전트는 이 파일을 직접 읽고, 클라우드 채팅은 매 프롬프트에 추가합니다(최대 20,000자).

AI 채팅에서 언제든지 둘 사이를 전환할 수 있습니다.

## <a name="acp-configuration"></a>ACP 끄기

ACP는 기본으로 켜져 있습니다. Spck Editor가 컴퓨터에서 에이전트를 실행하지 못하게 하려면 대시보드에서 `a`를 누르거나 다음과 같이 설정하세요.

```json
{ "acp": { "enabled": false } }
```

에이전트는 CLI가 시작될 때마다 감지됩니다. Gemini CLI는 `gemini`가 설치되어 있을 때만 나타납니다.

## <a name="acp-tmux"></a>오래 실행되는 세션

연결이 끊겨도 에이전트는 계속 실행되며, 다시 연결하면 채팅이 따라잡습니다. 하지만 CLI의 터미널을 닫으면 모두 중단됩니다. 오래 걸리는 작업은 [tmux](./tmux)에서 CLI를 시작하거나 [Linux 서비스](./claude-skill)로 실행하세요.

## <a name="acp-faq"></a>자주 묻는 질문

**휴대폰에서 Claude Code를 쓸 수 있나요?** 네. 컴퓨터에서 `claude`로 로그인하고, `spck`를 실행하고, Spck Editor에서 연결한 다음 AI 채팅에서 Claude Code를 고르세요.

**노트북 대신 서버에서 에이전트를 실행할 수 있나요?** 네. Spck CLI가 실행되는 Linux나 macOS 컴퓨터라면 어디서든 됩니다.

**Lite에서도 되나요?** 네. Lite의 AI 채팅은 로컬 에이전트만 사용합니다. [사용자 확인](./cli-config#user-authentication)은 꺼 두세요. 켜져 있으면 Lite가 연결할 수 없습니다.

## <a name="acp-troubleshooting"></a>문제 해결

| 문제 | 해결 방법 |
| --- | --- |
| AI 채팅에 에이전트가 없음 | 에이전트를 설치하고(Gemini만 해당) 로그인한 뒤, ACP가 켜져 있는지 확인하세요(대시보드의 `a`). CLI를 다시 시작하세요. |
| "ACP agent requires authentication" | CLI 컴퓨터에서 에이전트 로그인을 실행하세요: `claude`, `codex login`, `gemini`. |
| 세션이 시작되지 않음 | 위와 같습니다. 그다음 `.spck-editor/logs/`의 로그를 확인하세요. |
| 사용량 한도 오류 | AI 제공업체에서 보낸 메시지입니다. 제공업체의 사용량 페이지를 확인하세요. Claude Code는 [별도 한도](#acp-billing)가 있다는 점을 기억하세요. |
| 채팅 중 CLI가 중단됨 | 문제를 재현하는 동안 `tail -f .spck-editor/logs/spck-*.log`를 실행하고, 출력을 [support@spck.io](mailto:support@spck.io)로 보내 주세요. |
| 에이전트가 프로젝트 밖의 파일을 편집함 | 에이전트는 CLI의 루트 폴더로 제한됩니다. 이 문제를 신고해 주시고, `spck --root`로 접근 범위를 좁히세요. |
