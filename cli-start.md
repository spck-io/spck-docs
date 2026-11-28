# <a name="getting-started"></a>Getting Started with Spck CLI

<a name="overview"></a>

Spck CLI connects Spck Editor on your phone or tablet to a folder on your computer or server. You edit the real files and use Git, terminals, local server preview, and local AI agents from your phone. Traffic goes through an encrypted relay, or directly over [Fast Lane](./cli#fast-lane) on Supporter and Gold.

![Editing a remote project in Spck Editor](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[Watch the promo video](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>Requirements

| Requirement | Details |
| --- | --- |
| Node.js | 22.22.2+, 24.15.0+, or 26.0.0+ |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) or [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Spck account | Free accounts get 30 minutes a day. Supporter and Gold are unlimited. Lite uses the plan of the account the CLI is signed in to ([details](./plans#remote-projects)). |
| Git 2.20+ (optional) | For Git in remote projects |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (optional) | Makes project search much faster |

## <a name="installation"></a>Install

Run it without installing:

```bash
npx spck@latest
```

Or install it globally, then run `spck`:

```bash
npm install -g spck
```

Update a global install with `npm install -g spck@latest`.

## <a name="first-time-setup"></a>First run

Run `spck` in your project folder. The setup wizard:

1. **Signs you in.** Press Enter to open the browser and sign in to your Spck account. If the browser can't reach this computer, scan the sign-in QR code or open the printed link on another device.
2. **Sets the project.** Choose the root folder the editor can access (default: the current folder) and a display name.
3. **Protects secrets.** If the folder has a `.gitignore`, the wizard offers to add `.spck-editor/`. Choose **Y** — that folder links to your connection secrets.

Your sign-in is saved in `~/.spck-editor/.credentials.json`. Run `spck --setup` to change these settings later.

## <a name="connecting"></a>Connect from Spck Editor

1. In Spck Editor, open **Projects → Connect to CLI**.
2. Tap the QR icon and scan the code in the terminal. You can also scan it with your phone's Camera app.
3. If the CLI asks for a [PIN](./cli-config#connection-pin), enter it.

Can't scan? In the same dialog, enter the **Client ID** and **Secret** shown in the terminal, then tap **Connect**.

The QR code appears until an editor connects for the first time. After that, `spck` opens the [dashboard](./cli#dashboard); press `c` to show the code again. If the code doesn't fit, make the terminal bigger.

## <a name="next-steps"></a>Next steps

- [CLI Reference](./cli): commands, dashboard keys, relays, Fast Lane, limits, troubleshooting
- [Configuration](./cli-config): terminal, files, security, and PIN settings
- [AI Coding Agents (ACP)](./cli-acp): drive Claude Code, Codex, or Gemini CLI from your phone
- [File Transfer](./cli-file-transfer): copy files between phone and computer
- [Using Tmux](./tmux): keep sessions running after you disconnect
