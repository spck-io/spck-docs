# <a name="claude-skill"></a>Claude Skill: Run Spck CLI as a Linux Service

This [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) sets up Spck CLI as a `systemd` service, so it starts on boot and restarts if it crashes. Ask Claude Code to "run spck as a service" and it checks your system, writes the unit file with your real paths, installs it, and confirms it's running.

It does the same job as the [manual setup](./tmux#linux-service), plus the checks that are easy to miss by hand.

## <a name="download"></a><a name="installation"></a>Install

Install the skill **on the Linux machine that will run `spck`**. For a remote server, run Claude Code on that server over SSH.

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

Or download <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> and save it to that folder. Then start Claude Code and run `/skills` to check that `spck-cli-service` is listed. If it isn't, restart Claude Code.

Before using the skill, run `spck` once interactively so it signs in.

## <a name="usage"></a>Use it

Ask in plain language, for example:

- "Install spck as a systemd service"
- "Make the Spck CLI start on boot"
- "My spck-cli.service keeps restarting, can you debug it?"

Claude Code asks before each command. Review them, especially `sudo` commands that write to `/etc/systemd/system/`.

## <a name="what-the-skill-does"></a>What it checks

<a name="why-a-skill-instead-of-copy-paste"></a>

- The machine runs Linux with `systemd`.
- `ExecStart` uses the absolute path to `spck`. A login shell's `PATH` isn't available to systemd.
- Node isn't installed through `nvm`, whose paths change with each Node upgrade and break the service.
- You've signed in (`~/.spck-editor/.credentials.json` exists). Without it, the service exits quietly.
- The service user owns the project folder. Otherwise the CLI fails with `EACCES` and restarts in a loop.
- User services on headless servers have `loginctl enable-linger`, so they run without a login session.

It then chooses a **user service** (`~/.config/systemd/user/spck-cli.service`, no `sudo`) or a **system service** (`/etc/systemd/system/spck-cli.service`), enables it, and checks the logs to confirm the CLI reached the relay. If the service later breaks, the skill helps Claude Code diagnose it instead of just rewriting the file.

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>Uninstall

```bash
# User service
systemctl --user disable --now spck-cli
rm ~/.config/systemd/user/spck-cli.service
systemctl --user daemon-reload

# System service
sudo systemctl disable --now spck-cli
sudo rm /etc/systemd/system/spck-cli.service
sudo systemctl daemon-reload

# The skill itself
rm -rf ~/.claude/skills/spck-cli-service
```
