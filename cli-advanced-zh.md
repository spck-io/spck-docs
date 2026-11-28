# <a name="cli-advanced-usage"></a>CLI 高级用法

<a name="cli-commands"></a>全部命令和仪表盘按键请参阅 [CLI 参考](./cli#commands)。

## <a name="advanced-usage"></a>多个项目

每个项目运行一个 CLI，各自在单独的终端中运行。每个 CLI 都有自己的配置和连接，并各占用方案中的一个 [CLI 名额](./cli#connection-limits)。

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

两者都会出现在 Spck Editor 的 **项目** 面板中。[在文件夹之间复制文件](./cli-file-transfer)也是用这种方法。

## <a name="custom-config"></a>自定义配置文件

为不同的场景分别保存配置，并用 `-c` 选择：

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

例如，在面向互联网的服务器上，您可能想关闭终端并开启[用户验证](./cli-config#user-authentication)：

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>降低 CPU 占用

如果 CLI 占用大量 CPU，通常是因为它监视的文件太多。请把生成的文件夹添加到 `watchIgnorePatterns`：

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

也可以调低 `terminal.maxTerminals`。

## <a name="mobile-prompt"></a>简短的 shell 提示符

较长的提示符在手机屏幕上会换行。CLI 已经在 Bash、Zsh、Fish 和 PowerShell 中使用[紧凑提示符](./cli-config#compact-prompt)（`folder $`）。对于其他 shell，或者想使用自己的提示符，请自行设置：

| Shell | 添加以下内容 | 生效方式 |
| --- | --- | --- |
| Bash（`~/.bashrc`） | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh（`~/.zshrc`） | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell（`$PROFILE`） | `function prompt { "$ " }` | `. $PROFILE` |
| 命令提示符 | `PROMPT $$` | 仅当前会话有效。要永久保留，请添加值为 `$$` 的 `PROMPT` 环境变量。 |

如果设置了自己的提示符，请在仪表盘中按 `p` 关闭内置提示符。

## <a name="ai-coding-agents"></a>AI 代理和长时间会话

- [AI 编程助手 (ACP)](./cli-acp)：在 Spck Editor 的 AI 聊天中运行 Claude Code、Codex 或 Gemini CLI。
- [使用 Tmux](./tmux)：断开连接后让 CLI 和代理继续运行。
- [Claude 技能：Linux 服务](./claude-skill)：开机时自动启动 CLI。
