# <a name="cli-advanced-usage"></a>CLI 進階用法

<a name="cli-commands"></a>所有指令和儀表板按鍵請參閱 [CLI 參考](./cli#commands)。

## <a name="advanced-usage"></a>多個專案

每個專案各執行一個 CLI，各自在自己的終端機中。每個 CLI 都有自己的設定和連線，並各佔用方案中的一個 [CLI 名額](./cli#connection-limits)。

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

兩者都會出現在 Spck Editor 的 **專案** 面板中。這也是[在資料夾之間複製檔案](./cli-file-transfer)的方法。

## <a name="custom-config"></a>自訂設定檔

為不同的環境準備不同的設定檔，再用 `-c` 選擇：

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

例如，在面向網際網路的伺服器上，您可能會關閉終端機並開啟[使用者驗證](./cli-config#user-authentication)：

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>降低 CPU 使用量

如果 CLI 佔用大量 CPU，通常是因為監看了太多檔案。請將產生的資料夾加入 `watchIgnorePatterns`：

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

也可以調低 `terminal.maxTerminals`。

## <a name="mobile-prompt"></a>簡短的 shell 提示字元

較長的提示字元在手機螢幕上會換行。CLI 已在 Bash、Zsh、Fish 和 PowerShell 中使用[精簡提示字元](./cli-config#compact-prompt)（`folder $`）。若使用其他 shell，或想用自己的提示字元，請自行設定：

| Shell | 加入這行 | 套用方式 |
| --- | --- | --- |
| Bash（`~/.bashrc`） | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh（`~/.zshrc`） | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell（`$PROFILE`） | `function prompt { "$ " }` | `. $PROFILE` |
| 命令提示字元 | `PROMPT $$` | 僅限目前的工作階段。若要保留，請新增值為 `$$` 的 `PROMPT` 環境變數。 |

若您設定了自己的提示字元，請在儀表板中按 `p` 關閉內建的提示字元。

## <a name="ai-coding-agents"></a>AI 代理與長時間工作階段

- [AI 程式設計助手 (ACP)](./cli-acp)：從 Spck Editor 的 AI 聊天執行 Claude Code、Codex 或 Gemini CLI。
- [使用 Tmux](./tmux)：中斷連線後讓 CLI 和代理繼續執行。
- [Claude Skill：Linux 服務](./claude-skill)：開機時自動啟動 CLI。
