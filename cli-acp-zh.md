# <a name="ai-coding-agents-acp"></a>在手机上使用 AI 编程助手 (ACP)

在电脑上运行 **Claude Code**、**OpenAI Codex** 或 **Gemini CLI**，并在手机上通过 Spck Editor 的 **AI 聊天** 操控它。代理会使用您自己的 AI 订阅，处理您真实的文件。Spck CLI 通过开放的 [Agent Client Protocol (ACP)](https://agentclientprotocol.com/) 传递消息。

![在手机上通过 Spck Editor 的 AI 聊天操控 Claude Code](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>设置

1. 在项目文件夹中**安装并启动 [Spck CLI](./cli-start)**（0.8.0 或更高版本）。
2. 在运行 CLI 的同一台电脑、同一个用户账户下**登录代理**：

   | 代理 | 安装 | 登录 |
   | --- | --- | --- |
   | Claude Code | 已随 Spck CLI 提供 | `claude` |
   | OpenAI Codex | 已随 Spck CLI 提供 | `codex login` |
   | Gemini CLI | [安装 `gemini`](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. **把 Spck Editor 连接到** CLI，打开 **AI 聊天**，然后在切换器中选择代理。

仪表盘会列出它找到的代理。如果缺少某个代理，请按 `l` 查看详情。

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

每个代理都在您的电脑上保存自己的登录信息。Spck Editor 永远不会看到这些凭据。如果换到另一台电脑，请在那里重新登录。

## <a name="acp-billing"></a>计费与限制

代理的用量由您的 AI 提供商（Anthropic、OpenAI 或 Google）计费，而不是 Spck。Spck 不会额外收费，ACP 聊天也不会消耗您的 Spck AI 额度。

> **Claude Code：** 当 Claude Code 由 Spck Editor 这样的第三方工具驱动时，Anthropic 会把它计入与您交互式 `claude` 会话**不同的速率限制**。可能其中一个已经用完，另一个仍有余量。请在 `claude` 中查看 `/usage`，并参阅 [Anthropic Console](https://platform.claude.com/usage) 和 [Claude Code 费用](https://code.claude.com/docs/en/costs)。

- **Codex：** 使用您的 ChatGPT 登录或 OpenAI API 密钥，限制与您自己运行 `codex` 时相同。
- **Gemini CLI：** 使用您的 Google 账户或 Gemini API 密钥。请参阅 [Gemini 速率限制](https://ai.google.dev/gemini-api/docs/rate-limits)。

**Spck 方案：** 免费账户（每天 30 分钟 CLI 时长）就够用，完整版和 Lite 都是如此。请参阅[方案](./plans#feature-access)。

## <a name="acp-vs-server-routed"></a>本地代理与云端 AI 聊天对比

| | 云端 AI 聊天（无需 CLI） | 本地代理（ACP） |
| --- | --- | --- |
| 运行位置 | Spck 的服务器 | 您的电脑 |
| 文件 | 编辑器中的项目 | CLI 根目录下的真实文件 |
| 付费方式 | 您的 Spck 方案的 AI 额度 | 您的 AI 提供商账户 |
| 需要运行 CLI | 否 | 是 |
| 在手机上确认权限 | 需要时 | 是 |

两者都会读取项目根目录中的 `AGENTS.md` 文件，因此您可以为聊天设定长期有效的指令。本地代理会自行读取该文件；云端聊天会把它添加到每个提示中（最多 20,000 个字符）。

您可以随时在 AI 聊天中切换两者。

## <a name="acp-configuration"></a>关闭 ACP

ACP 默认开启。要禁止 Spck Editor 在某台电脑上运行代理，请在仪表盘中按 `a`，或设置：

```json
{ "acp": { "enabled": false } }
```

每次 CLI 启动时都会重新检测代理。只有安装了 `gemini`，Gemini CLI 才会出现。

## <a name="acp-tmux"></a>长时间运行的会话

如果连接断开，代理会继续运行，重新连接后聊天会同步进度。但关闭 CLI 所在的终端会停止一切。对于耗时较长的任务，请在 [tmux](./tmux) 中启动 CLI，或把它作为 [Linux 服务](./claude-skill)运行。

## <a name="acp-faq"></a>常见问题

**可以在手机上使用 Claude Code 吗？** 可以。在电脑上用 `claude` 登录，运行 `spck`，从 Spck Editor 连接，然后在 AI 聊天中选择 Claude Code。

**可以在服务器而不是笔记本电脑上运行代理吗？** 可以。任何能运行 Spck CLI 的 Linux 或 macOS 机器都可以。

**Lite 能用吗？** 能。在 Lite 中，AI 聊天只使用本地代理。请保持[用户验证](./cli-config#user-authentication)关闭；开启后 Lite 无法连接。

## <a name="acp-troubleshooting"></a>故障排除

| 问题 | 解决方法 |
| --- | --- |
| AI 聊天中没有某个代理 | 安装它（仅 Gemini 需要），登录它，并确认 ACP 已开启（在仪表盘中按 `a`）。重启 CLI。 |
| “ACP agent requires authentication” | 在运行 CLI 的电脑上执行代理的登录命令：`claude`、`codex login` 或 `gemini`。 |
| 会话无法启动 | 同上。然后查看 `.spck-editor/logs/` 中的日志。 |
| 速率限制错误 | 该消息来自您的 AI 提供商。请查看其用量页面。对于 Claude Code，请记住[单独的限制](#acp-billing)。 |
| 聊天时 CLI 崩溃 | 在重现问题时运行 `tail -f .spck-editor/logs/spck-*.log`，并把输出发送至 [support@spck.io](mailto:support@spck.io)。 |
| 代理编辑了项目以外的文件 | 代理只能访问 CLI 的根文件夹。请报告此问题，并用 `spck --root` 缩小访问范围。 |
