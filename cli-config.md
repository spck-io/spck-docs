# <a name="cli-configuration"></a>CLI Configuration

<a name="configuration"></a>

Each project's settings live in `.spck-editor/config/spck-cli.config.json`. That `config` folder is a link to `~/.spck-editor/projects/<project-id>/`, so secrets stay outside your project.

Most switches can also be flipped from the [dashboard](./cli#dashboard) without editing the file.

## <a name="default-config"></a>Default config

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

Options left out of the file use their defaults.

## <a name="options"></a>Options

### <a name="terminal"></a>Terminal

| Option | Default | Description |
| --- | --- | --- |
| `terminal.enabled` | `true` | Allow terminals. Key: `t`. |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | Short prompt in Bash, Zsh, Fish, and PowerShell: `folder $`, or `folder #` as root. Your shell config files are not changed. Applies to new terminals. Key: `p`. |
| `terminal.maxBufferedLines` | `5000` | Scrollback kept per terminal. |
| `terminal.maxTerminals` | `10` | Terminals open at once. |

### <a name="files"></a>Files

| Option | Default | Description |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | Largest file the editor can read or write, such as `"50MB"`. |
| `filesystem.watchIgnorePatterns` | Build and dependency folders | Paths not watched for changes. Add more to reduce CPU use. |
| `filesystem.followLinksOutsideRoot` | `false` | Allow symlinks and junctions that lead outside the root folder. |

### <a name="features"></a>Features

| Option | Default | Description |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | Let the editor preview servers running on this computer. Key: `b`. |
| <a name="acp-settings"></a>`acp.enabled` | `true` | Let the editor run a local [AI agent](./cli-acp) on this computer. The agent can run commands and edit files. Key: `a`. |
| `languageServer.enabled` | `true` | Remote TypeScript and Python language servers. Key: `s`, or `--no-language-server`. Restart to apply. |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | Allow direct [Fast Lane](./cli#fast-lane) connections. Turn off on networks that block peer-to-peer traffic. Key: `f`. Restart to apply. |

### <a name="security-options"></a>Security

| Option | Default | Description |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | Ask for a PIN when an editor connects. Key: `i`. |
| `security.userAuthenticationEnabled` | `false` | Also verify the editor's Spck account. Not supported by Lite. Key: `u`. See [below](#user-authentication). |

## <a name="pin"></a>Connection PIN

Press `i` in the dashboard, then enter and confirm a 4–6 digit PIN. Editors then show a keypad before they can reach files, Git, terminals, preview, or agents.

- The PIN isn't saved on the phone or put in the QR code. The config stores only a salted hash.
- Five wrong tries lock entry for 60 seconds, across all devices.
- It applies to new connections and reconnects. Editors already connected stay connected.
- Press `i` again to turn it off. Turning it back on asks for a new PIN.

## <a name="security"></a>Security

- **Encrypted:** relay traffic uses TLS (WSS/HTTPS). [Fast Lane](./cli#fast-lane) uses WebRTC encryption (DTLS).
- **Signed:** every request is signed with a secret generated on your computer. The secret is never sent over the internet. Don't scan the QR code with third-party apps.

**Good practice:**

1. Keep `.spck-editor/` in `.gitignore`. Setup offers to add it.
2. Serve only the folder you need: `spck --root /path/to/project`, not your home folder.
3. Turn off what you don't use: `terminal`, `browserProxy`, or `acp`.
4. On shared machines, run `spck --logout` when you're done.

## <a name="user-authentication"></a>User verification

Requests are always signed. User verification adds a second check: the editor must prove it's signed in to your Spck account.

| | Off (default) | On |
| --- | --- | --- |
| Protection | Signed requests | Signed requests + account check |
| First connection | Fast | 2–20 seconds slower |
| Spck Editor Lite | Works | **Can't connect** |
| Needs internet for token refresh | No | Yes |

Turn it on if the CLI runs on an internet-facing server and you don't use Lite:

```json
{ "security": { "userAuthenticationEnabled": true } }
```

