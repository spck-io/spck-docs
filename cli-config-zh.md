# <a name="cli-configuration"></a>CLI 配置

<a name="configuration"></a>

每个项目的设置保存在 `.spck-editor/config/spck-cli.config.json` 中。`config` 文件夹是指向 `~/.spck-editor/projects/<project-id>/` 的链接，因此密钥不会存放在您的项目中。

大多数开关也可以直接在[仪表盘](./cli#dashboard)中切换，无需编辑文件。

## <a name="default-config"></a>默认配置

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

文件中省略的选项使用默认值。

## <a name="options"></a>选项

### <a name="terminal"></a>终端

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `terminal.enabled` | `true` | 允许使用终端。按键：`t`。 |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | 在 Bash、Zsh、Fish 和 PowerShell 中使用简短的提示符：`folder $`，root 用户为 `folder #`。不会修改您的 shell 配置文件。对新终端生效。按键：`p`。 |
| `terminal.maxBufferedLines` | `5000` | 每个终端保留的回滚行数。 |
| `terminal.maxTerminals` | `10` | 可同时打开的终端数。 |

### <a name="files"></a>文件

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | 编辑器可读写的最大文件大小，例如 `"50MB"`。 |
| `filesystem.watchIgnorePatterns` | 构建和依赖文件夹 | 不监视更改的路径。添加更多路径可降低 CPU 占用。 |
| `filesystem.followLinksOutsideRoot` | `false` | 允许指向根文件夹以外的符号链接和目录联接。 |

### <a name="features"></a>功能

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | 让编辑器预览这台电脑上运行的服务器。按键：`b`。 |
| <a name="acp-settings"></a>`acp.enabled` | `true` | 让编辑器在这台电脑上运行本地 [AI 代理](./cli-acp)。代理可以运行命令和编辑文件。按键：`a`。 |
| `languageServer.enabled` | `true` | 远程 TypeScript 和 Python 语言服务器。按键：`s`，或使用 `--no-language-server`。重启后生效。 |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | 允许[快速通道](./cli#fast-lane)直连。在阻止点对点流量的网络上请关闭。按键：`f`。重启后生效。 |

### <a name="security-options"></a>安全

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | 编辑器连接时要求输入 PIN。按键：`i`。 |
| `security.userAuthenticationEnabled` | `false` | 同时验证编辑器的 Spck 账户。Lite 不支持。按键：`u`。请参阅[下文](#user-authentication)。 |

## <a name="pin"></a>连接 PIN

在仪表盘中按 `i`，然后输入并确认一个 4–6 位的 PIN。此后，编辑器在访问文件、Git、终端、预览或代理之前，都会显示数字键盘。

- PIN 不会保存在手机上，也不会放进二维码。配置中只保存加盐的哈希值。
- 连续输错五次后，所有设备都会被锁定 60 秒。
- 它适用于新连接和重新连接。已经连接的编辑器会保持连接。
- 再按一次 `i` 可关闭 PIN。重新开启时需要设置新的 PIN。

## <a name="security"></a>安全

- **加密：** 中继流量使用 TLS（WSS/HTTPS）。[快速通道](./cli#fast-lane)使用 WebRTC 加密（DTLS）。
- **签名：** 每个请求都使用在您电脑上生成的密钥签名。该密钥绝不会通过互联网发送。不要用第三方应用扫描二维码。

**良好实践：**

1. 把 `.spck-editor/` 保留在 `.gitignore` 中。设置向导会提议添加。
2. 只提供需要的文件夹：使用 `spck --root /path/to/project`，而不是您的主目录。
3. 关闭不使用的功能：`terminal`、`browserProxy` 或 `acp`。
4. 在共用的电脑上，用完后运行 `spck --logout`。

## <a name="user-authentication"></a>用户验证

请求始终会签名。用户验证会再增加一道检查：编辑器必须证明它已登录您的 Spck 账户。

| | 关闭（默认） | 开启 |
| --- | --- | --- |
| 保护方式 | 签名请求 | 签名请求 + 账户检查 |
| 首次连接 | 快 | 慢 2–20 秒 |
| Spck Editor Lite | 可以使用 | **无法连接** |
| 刷新令牌需要联网 | 否 | 是 |

如果 CLI 运行在面向互联网的服务器上，并且您不使用 Lite，请开启它：

```json
{ "security": { "userAuthenticationEnabled": true } }
```

