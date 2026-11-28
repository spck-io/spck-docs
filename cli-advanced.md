# <a name="cli-advanced-usage"></a>CLI Advanced Usage

<a name="cli-commands"></a>For all commands and dashboard keys, see the [CLI Reference](./cli#commands).

## <a name="advanced-usage"></a>Multiple projects

Run one CLI per project, each in its own terminal. Each keeps its own config and connection, and each uses one of your plan's [CLI slots](./cli#connection-limits).

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

Both appear in Spck Editor's **Projects** panel. This is also how you [copy files between folders](./cli-file-transfer).

## <a name="custom-config"></a>Custom config files

Keep separate configs for different setups and pick one with `-c`:

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

For example, on an internet-facing server you might turn off terminals and turn on [user verification](./cli-config#user-authentication):

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>Reduce CPU use

If the CLI uses a lot of CPU, it's usually watching too many files. Add generated folders to `watchIgnorePatterns`:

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

You can also lower `terminal.maxTerminals`.

## <a name="mobile-prompt"></a>Short shell prompt

Long prompts wrap on a phone screen. The CLI already uses a [compact prompt](./cli-config#compact-prompt) (`folder $`) in Bash, Zsh, Fish, and PowerShell. For other shells, or a prompt of your own, set it yourself:

| Shell | Add this | Apply with |
| --- | --- | --- |
| Bash (`~/.bashrc`) | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh (`~/.zshrc`) | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell (`$PROFILE`) | `function prompt { "$ " }` | `. $PROFILE` |
| Command Prompt | `PROMPT $$` | Current session only. To keep it, add a `PROMPT` environment variable with the value `$$`. |

If you set your own prompt, turn off the built-in one with `p` in the dashboard.

## <a name="ai-coding-agents"></a>AI agents and long sessions

- [AI Coding Agents (ACP)](./cli-acp): run Claude Code, Codex, or Gemini CLI from Spck Editor's AI Chat.
- [Using Tmux](./tmux): keep the CLI and agents running after you disconnect.
- [Claude Skill: Linux Service](./claude-skill): start the CLI automatically on boot.
