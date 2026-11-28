# <a name="cli-configuration"></a>CLI 配置

<a name="configuration"></a>

每個專案的設定都存放在 `.spck-editor/config/spck-cli.config.json`。該 `config` 資料夾是指向 `~/.spck-editor/projects/<project-id>/` 的連結，因此機密資訊會留在專案之外。

大部分開關也可以直接在[儀表板](./cli#dashboard)中切換，不必編輯檔案。

## <a name="default-config"></a>預設設定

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

檔案中省略的選項會使用預設值。

## <a name="options"></a>選項

### <a name="terminal"></a>終端機

| 選項 | 預設值 | 說明 |
| --- | --- | --- |
| `terminal.enabled` | `true` | 允許使用終端機。按鍵：`t`。 |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | 在 Bash、Zsh、Fish 和 PowerShell 中使用簡短的提示字元：`folder $`，root 身分則為 `folder #`。不會變更您的 shell 設定檔。套用於新的終端機。按鍵：`p`。 |
| `terminal.maxBufferedLines` | `5000` | 每個終端機保留的捲動記錄行數。 |
| `terminal.maxTerminals` | `10` | 可同時開啟的終端機數量。 |

### <a name="files"></a>檔案

| 選項 | 預設值 | 說明 |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | 編輯器可讀寫的最大檔案，例如 `"50MB"`。 |
| `filesystem.watchIgnorePatterns` | 建置與相依套件資料夾 | 不監看變更的路徑。加入更多路徑可降低 CPU 使用量。 |
| `filesystem.followLinksOutsideRoot` | `false` | 允許指向根資料夾之外的符號連結和連接點。 |

### <a name="features"></a>功能

| 選項 | 預設值 | 說明 |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | 讓編輯器預覽在這台電腦上執行的伺服器。按鍵：`b`。 |
| <a name="acp-settings"></a>`acp.enabled` | `true` | 讓編輯器在這台電腦上執行本機 [AI 代理](./cli-acp)。代理可以執行指令和編輯檔案。按鍵：`a`。 |
| `languageServer.enabled` | `true` | 遠端 TypeScript 和 Python 語言伺服器。按鍵：`s`，或 `--no-language-server`。重新啟動後生效。 |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | 允許直接的[快速通道](./cli#fast-lane)連線。在封鎖點對點流量的網路上請關閉。按鍵：`f`。重新啟動後生效。 |

### <a name="security-options"></a>安全性

| 選項 | 預設值 | 說明 |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | 編輯器連線時要求輸入 PIN。按鍵：`i`。 |
| `security.userAuthenticationEnabled` | `false` | 另外驗證編輯器的 Spck 帳戶。Lite 不支援。按鍵：`u`。請參閱[下方說明](#user-authentication)。 |

## <a name="pin"></a>連線 PIN

在儀表板中按 `i`，然後輸入並確認 4–6 位數的 PIN。之後編輯器必須先在數字鍵盤上輸入 PIN，才能存取檔案、Git、終端機、預覽或代理。

- PIN 不會儲存在手機上，也不會放進 QR 碼中。設定檔只會儲存加鹽的雜湊值。
- 輸入錯誤五次會鎖定 60 秒，所有裝置一律適用。
- 它適用於新連線和重新連線。已連線的編輯器會保持連線。
- 再按一次 `i` 即可關閉。重新開啟時會要求設定新的 PIN。

## <a name="security"></a>安全性

- **加密：** 中繼流量使用 TLS（WSS/HTTPS）。[快速通道](./cli#fast-lane)使用 WebRTC 加密（DTLS）。
- **簽章：** 每個請求都會以您電腦上產生的密鑰簽章。密鑰絕不會透過網際網路傳送。請勿用第三方應用程式掃描 QR 碼。

**建議做法：**

1. 將 `.spck-editor/` 保留在 `.gitignore` 中。設定精靈會提議加入。
2. 只提供需要的資料夾：使用 `spck --root /path/to/project`，而不是您的家目錄。
3. 關閉不使用的功能：`terminal`、`browserProxy` 或 `acp`。
4. 在共用的電腦上，用完後請執行 `spck --logout`。

## <a name="user-authentication"></a>使用者驗證

請求一律會經過簽章。使用者驗證會加上第二道檢查：編輯器必須證明它已登入您的 Spck 帳戶。

| | 關閉（預設） | 開啟 |
| --- | --- | --- |
| 保護 | 簽章請求 | 簽章請求 + 帳戶檢查 |
| 首次連線 | 快速 | 慢 2–20 秒 |
| Spck Editor Lite | 可使用 | **無法連線** |
| 更新權杖時需要網路 | 否 | 是 |

若 CLI 在面向網際網路的伺服器上執行，且您不使用 Lite，請開啟此功能：

```json
{ "security": { "userAuthenticationEnabled": true } }
```

