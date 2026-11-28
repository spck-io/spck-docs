# <a name="cli-reference"></a>CLI Reference

<a name="key-features"></a>

New to the CLI? Start with [Getting Started](./cli-start).

## <a name="commands"></a>Commands

<a name="cli-commands"></a>

| Command | What it does |
| --- | --- |
| `spck` | Start the CLI in the current folder |
| `spck --setup` | Run the setup wizard again |
| `spck --account` | Show your account email and subscription |
| `spck --logout` | Sign out and clear saved credentials and connection settings |
| `spck -r <dir>`, `--root <dir>` | Serve a different folder for this run |
| `spck -c <file>`, `--config <file>` | Use a different [config file](./cli-config) |
| `spck -s <host>`, `--server <host>` | Use a specific [relay server](#relay-server) |
| `spck --no-language-server` | Turn off the remote TypeScript and Python language servers |
| `spck --locale <code>` | Set the CLI language, such as `en`, `ja`, or `zh-Hans` |
| `spck -h`, `spck -v` | Show help or version |

## <a name="dashboard"></a>Dashboard

In an interactive terminal, `spck` opens a full-screen dashboard. It shows connected editors, ping, the connection type (Relay or Fast Lane), and settings. When run from a pipe or a service, it prints plain logs instead.

| View | Keys |
| --- | --- |
| Main | `l` logs · `c` QR code · `r` relays · `m` terminals · `w` keep computer awake · `q` `q` quit |
| Settings (main view) | `t` terminal · `b` browser preview · `a` AI agents · `s` language server · `u` user verification · `f` Fast Lane · `p` compact prompt · `i` require PIN |
| Logs | `↑` `↓` or `j` `k` scroll · `PgUp` `PgDn` page · `←` `→` pan · `g` `G` top / bottom · `Esc` back |
| Terminals | `↑` `↓` or `j` `k` select · `x` `x` close · `Esc` back |
| Relays | `↑` `↓` select · `Enter` switch · `Esc` back |

`Ctrl+L` redraws the screen. `Ctrl+C` quits; press it again to exit immediately.

## <a name="relay-server"></a>Relay servers

The CLI and the editor meet through a relay server. On first run, the CLI picks the fastest one and remembers it.

| Relay | Host |
| --- | --- |
| Relay US | `cli-na-1.spck.io` |
| Relay EU | `cli-eu-1.spck.io` |
| Relay Asia | `cli-ea-1.spck.io` |

**You don't pick a relay in the editor.** The QR code carries the CLI's relay. When you enter the Client ID by hand, the editor starts at the closest relay, which sends it on to the CLI's.

To switch, press `r` in the dashboard to see each relay's ping, or start with `spck -s <host>`. Your choice is saved. The older hosts `cli-sa-1` and `cli-sas-1` still work and point to Relay US and Relay Asia.

## <a name="fast-lane"></a>Fast Lane

Fast Lane connects the editor **directly** to the CLI over WebRTC instead of passing every message through the relay. It's about 2× faster on average, so files, search, Git, and terminals feel more responsive. The relay is still used to set up the connection.

**Requires:** a Supporter or Gold subscription on the account the CLI is signed in to, Spck CLI 0.7.0+, and WebRTC support on both devices.

**Turn it on or off:**

- **Editor:** use the **⚡ Fast Lane** switch in **Connect to CLI**, or when editing a connection. It's on by default for new connections on Supporter and Gold, and off by default in Lite.
- **CLI:** press `f` in the dashboard, or set [`fastLane.enabled`](./cli-config#fast-lane-settings). Restart the CLI to apply.

The Files panel shows which connection you're on, for example `Fast Lane · 24 ms` or `Relay · 80 ms`.

**If Fast Lane can't connect**, the editor falls back to the relay and tells you why. Common causes: an outdated CLI (`npm i -g spck`), Fast Lane turned off in the CLI, no WebRTC on one side, or a network that blocks peer-to-peer traffic.

**Security:** WebRTC encrypts the traffic (DTLS), and the CLI's sign-in proof is tied to that exact session. Requests are still signed, as on the relay.

## <a name="connection-limits"></a>Plans and limits

| Plan | CLIs at once | Daily time | Fast Lane |
| --- | :---: | :---: | :---: |
| Free | 1 | 30 minutes | — |
| Supporter | 2 | Unlimited | ✓ |
| Gold | 5 | Unlimited | ✓ |

- The free daily limit resets at 00:00 UTC.
- Each running CLI uses one slot. One editor can connect to a CLI at a time.
- Limits follow the account the **CLI** is signed in to, including when you connect from Lite. See [Plans](./plans#remote-projects).
- Run `spck --account` to see your plan.

## <a name="troubleshooting"></a>Troubleshooting

<a name="daily-workflow"></a>

| Problem | Fix |
| --- | --- |
| Editor can't find the CLI | Check that both use the **same relay**. Then try `spck --logout` and `spck`. Make sure your firewall allows WebSocket traffic on port 443. |
| "Fast Lane unavailable … using relay" | You're still connected through the relay. See [Fast Lane](#fast-lane) for causes. |
| QR code won't scan | Scan from **Connect to CLI** in Spck Editor, or enlarge the terminal. Avoid third-party QR apps: the code contains your secret. |
| Root directory not found | Run `spck --setup`, or `spck --root /correct/path`. |
| Settings look broken | Run `spck --logout`, then `spck --setup`. |
| Git doesn't work | Install Git 2.20+ and check with `git --version`. |
| Search is slow | Install ripgrep (`brew install ripgrep`, `sudo apt-get install ripgrep`, or `choco install ripgrep`). The CLI finds it automatically. |
| Permission denied | Run the CLI as the user who owns the files. Don't use `sudo`. |
| "Maximum of X CLI connections reached" | Close another running CLI, or upgrade. See [limits](#connection-limits). |
| "Daily free tier limit … reached" | Wait for the 00:00 UTC reset, or upgrade to Supporter or Gold. |

<a name="support"></a>Still stuck? Email [support@spck.io](mailto:support@spck.io) or use **Report an Issue** in Spck Editor's settings.
