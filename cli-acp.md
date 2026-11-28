# <a name="ai-coding-agents-acp"></a>AI Coding Agents on Mobile (ACP)

Run **Claude Code**, **OpenAI Codex**, or **Gemini CLI** on your computer and drive it from Spck Editor's **AI Chat** on your phone. The agent works on your real files with your own AI subscription. Spck CLI carries the messages using the open [Agent Client Protocol (ACP)](https://agentclientprotocol.com/).

![Driving Claude Code from a phone through Spck Editor's AI Chat](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>Set up

1. **Install and start [Spck CLI](./cli-start)** in your project folder (version 0.8.0 or later).
2. **Sign in to the agent** on the same computer and user account that runs the CLI:

   | Agent | Install | Sign in |
   | --- | --- | --- |
   | Claude Code | Included with Spck CLI | `claude` |
   | OpenAI Codex | Included with Spck CLI | `codex login` |
   | Gemini CLI | [Install `gemini`](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. **Connect Spck Editor** to the CLI, open **AI Chat**, and pick the agent in the switcher.

The dashboard lists the agents it found. Press `l` for details if one is missing.

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

Each agent keeps its own login on your computer. Spck Editor never sees those credentials. If you move to another machine, sign in again there.

## <a name="acp-billing"></a>Billing and limits

Agent usage is billed by your AI provider (Anthropic, OpenAI, or Google), not by Spck. Spck doesn't charge extra and doesn't use your Spck AI allowance for ACP chats.

> **Claude Code:** when Claude Code is driven by a third-party tool like Spck Editor, Anthropic counts it against a **separate rate limit** from your interactive `claude` sessions. You can run out of one while the other still has room. Check `/usage` in `claude`, the [Anthropic Console](https://platform.claude.com/usage), and [Claude Code costs](https://code.claude.com/docs/en/costs).

- **Codex:** uses your ChatGPT login or OpenAI API key, with the same limits as running `codex` yourself.
- **Gemini CLI:** uses your Google account or Gemini API key. See [Gemini rate limits](https://ai.google.dev/gemini-api/docs/rate-limits).

**Spck plan:** a free account (30 minutes a day of CLI time) is enough, in the full app and in Lite. See [Plans](./plans#feature-access).

## <a name="acp-vs-server-routed"></a>Local agent vs. cloud AI Chat

| | Cloud AI Chat (no CLI) | Local agent (ACP) |
| --- | --- | --- |
| Runs on | Spck's servers | Your computer |
| Files | The editor's project | Real files under the CLI's root |
| Paid with | Your Spck plan's AI allowance | Your AI provider account |
| Needs the CLI running | No | Yes |
| Permission prompts on your phone | Where needed | Yes |

Both read an `AGENTS.md` file in the project root, so you can give the chat standing instructions. Local agents read it themselves; the cloud chat adds it to each prompt (up to 20,000 characters).

You can switch between them at any time in the AI Chat.

## <a name="acp-configuration"></a>Turn ACP off

ACP is on by default. To stop Spck Editor from running agents on a computer, press `a` in the dashboard or set:

```json
{ "acp": { "enabled": false } }
```

Agents are detected each time the CLI starts. Gemini CLI only appears when `gemini` is installed.

## <a name="acp-tmux"></a>Long-running sessions

If the connection drops, the agent keeps running and the chat catches up when you reconnect. But closing the CLI's terminal stops everything. For long jobs, start the CLI in [tmux](./tmux), or run it as a [Linux service](./claude-skill).

## <a name="acp-faq"></a>FAQ

**Can I use Claude Code on my phone?** Yes. Sign in with `claude` on your computer, run `spck`, connect from Spck Editor, and pick Claude Code in AI Chat.

**Can I run the agent on a server instead of my laptop?** Yes. Any Linux or macOS machine that runs Spck CLI works.

**Does it work with Lite?** Yes. In Lite, AI Chat only uses local agents. Keep [user verification](./cli-config#user-authentication) off; Lite can't connect with it on.

## <a name="acp-troubleshooting"></a>Troubleshooting

| Problem | Fix |
| --- | --- |
| Agent missing from AI Chat | Install it (Gemini only), sign in to it, and check that ACP is on (`a` in the dashboard). Restart the CLI. |
| "ACP agent requires authentication" | Run the agent's sign-in on the CLI computer: `claude`, `codex login`, or `gemini`. |
| Session won't start | Same as above. Then check the logs in `.spck-editor/logs/`. |
| Rate limit errors | The message comes from your AI provider. Check its usage page. For Claude Code, remember the [separate limit](#acp-billing). |
| CLI crashes during a chat | Run `tail -f .spck-editor/logs/spck-*.log` while reproducing, and send the output to [support@spck.io](mailto:support@spck.io). |
| Agent edits files outside the project | Agents are limited to the CLI's root folder. Please report it, and narrow access with `spck --root`. |
