# <a name="ai-coding-agents-acp"></a>在行動裝置上使用 AI 程式設計助手 (ACP)

在您的電腦上執行 **Claude Code**、**OpenAI Codex** 或 **Gemini CLI**，再從手機上 Spck Editor 的 **AI 聊天** 操作它。代理會使用您自己的 AI 訂閱，直接處理您真實的檔案。Spck CLI 透過開放的 [Agent Client Protocol (ACP)](https://agentclientprotocol.com/) 傳遞訊息。

![透過 Spck Editor 的 AI 聊天從手機操作 Claude Code](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>設定

1. 在專案資料夾中**安裝並啟動 [Spck CLI](./cli-start)**（0.8.0 或更新版本）。
2. 在執行 CLI 的同一台電腦、同一個使用者帳戶上**登入代理**：

   | 代理 | 安裝 | 登入 |
   | --- | --- | --- |
   | Claude Code | 已隨附於 Spck CLI | `claude` |
   | OpenAI Codex | 已隨附於 Spck CLI | `codex login` |
   | Gemini CLI | [安裝 `gemini`](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. **將 Spck Editor 連接到 CLI**，開啟 **AI 聊天**，然後在切換器中選擇代理。

儀表板會列出它找到的代理。若缺少某個代理，請按 `l` 查看詳細資訊。

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

每個代理都會在您的電腦上保留自己的登入資訊。Spck Editor 永遠看不到這些憑證。若換到另一台電腦，請在那台電腦上重新登入。

## <a name="acp-billing"></a>計費與限制

代理的使用量由您的 AI 供應商（Anthropic、OpenAI 或 Google）計費，而不是 Spck。Spck 不會額外收費，ACP 聊天也不會使用您的 Spck AI 額度。

> **Claude Code：** 當 Claude Code 由 Spck Editor 這類第三方工具操作時，Anthropic 會將其計入與您互動式 `claude` 工作階段**分開的速率限制**。其中一個用完時，另一個可能仍有餘裕。請在 `claude` 中查看 `/usage`、[Anthropic Console](https://platform.claude.com/usage) 和 [Claude Code 費用](https://code.claude.com/docs/en/costs)。

- **Codex：** 使用您的 ChatGPT 登入或 OpenAI API 金鑰，限制與您自己執行 `codex` 時相同。
- **Gemini CLI：** 使用您的 Google 帳戶或 Gemini API 金鑰。請參閱 [Gemini 速率限制](https://ai.google.dev/gemini-api/docs/rate-limits)。

**Spck 方案：** 免費帳戶（每天 30 分鐘的 CLI 使用時間）就已足夠，完整版和 Lite 皆然。請參閱[方案](./plans#feature-access)。

## <a name="acp-vs-server-routed"></a>本機代理與雲端 AI 聊天比較

| | 雲端 AI 聊天（不需 CLI） | 本機代理（ACP） |
| --- | --- | --- |
| 執行位置 | Spck 的伺服器 | 您的電腦 |
| 檔案 | 編輯器中的專案 | CLI 根目錄下的真實檔案 |
| 付費方式 | Spck 方案的 AI 額度 | 您的 AI 供應商帳戶 |
| 需要 CLI 執行中 | 否 | 是 |
| 手機上的權限提示 | 視需要 | 是 |

兩者都會讀取專案根目錄中的 `AGENTS.md` 檔案，因此您可以為聊天提供常駐指示。本機代理會自行讀取；雲端聊天則會將其加入每個提示（最多 20,000 個字元）。

您可以隨時在 AI 聊天中切換兩者。

## <a name="acp-configuration"></a>關閉 ACP

ACP 預設開啟。若不想讓 Spck Editor 在某台電腦上執行代理，請在儀表板中按 `a`，或設定：

```json
{ "acp": { "enabled": false } }
```

每次啟動 CLI 時都會偵測代理。Gemini CLI 只有在安裝了 `gemini` 時才會出現。

## <a name="acp-tmux"></a>長時間執行的工作階段

若連線中斷，代理會繼續執行，重新連線後聊天會補上進度。但關閉 CLI 的終端機會停止一切。若是長時間的工作，請在 [tmux](./tmux) 中啟動 CLI，或將它作為 [Linux 服務](./claude-skill)執行。

## <a name="acp-faq"></a>常見問題

**可以在手機上使用 Claude Code 嗎？** 可以。在電腦上用 `claude` 登入，執行 `spck`，從 Spck Editor 連線，然後在 AI 聊天中選擇 Claude Code。

**可以在伺服器上執行代理，而不是在筆電上嗎？** 可以。任何能執行 Spck CLI 的 Linux 或 macOS 電腦都可以。

**Lite 可以使用嗎？** 可以。在 Lite 中，AI 聊天只使用本機代理。請保持[使用者驗證](./cli-config#user-authentication)關閉；開啟時 Lite 無法連線。

## <a name="acp-troubleshooting"></a>疑難排解

| 問題 | 解決方式 |
| --- | --- |
| AI 聊天中找不到代理 | 安裝代理（僅 Gemini 需要）、登入，並確認 ACP 已開啟（儀表板中的 `a`）。重新啟動 CLI。 |
| 「ACP agent requires authentication」 | 在執行 CLI 的電腦上執行代理的登入指令：`claude`、`codex login` 或 `gemini`。 |
| 工作階段無法啟動 | 同上。接著查看 `.spck-editor/logs/` 中的記錄。 |
| 速率限制錯誤 | 此訊息來自您的 AI 供應商。請查看其使用量頁面。若是 Claude Code，請記得[分開的限制](#acp-billing)。 |
| 聊天時 CLI 當機 | 重現問題時執行 `tail -f .spck-editor/logs/spck-*.log`，並將輸出寄到 [support@spck.io](mailto:support@spck.io)。 |
| 代理編輯了專案以外的檔案 | 代理只能存取 CLI 的根資料夾。請回報此問題，並用 `spck --root` 縮小存取範圍。 |
