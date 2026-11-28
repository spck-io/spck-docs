# <a name="claude-skill"></a>Claude 技能：将 Spck CLI 作为 Linux 服务运行

这个 [Claude Code 技能](https://docs.claude.com/en/docs/claude-code/skills)会把 Spck CLI 设置为 `systemd` 服务，让它开机自动启动，并在崩溃后自动重启。对 Claude Code 说“把 spck 作为服务运行”，它就会检查您的系统，用您真实的路径编写单元文件，安装该文件，并确认服务正在运行。

它完成的工作与[手动设置](./tmux#linux-service)相同，另外还会做一些手动操作时容易遗漏的检查。

## <a name="download"></a><a name="installation"></a>安装

请把技能安装在**将要运行 `spck` 的 Linux 机器上**。如果是远程服务器，请通过 SSH 在该服务器上运行 Claude Code。

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

也可以下载 <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> 并保存到该文件夹。然后启动 Claude Code，运行 `/skills`，确认列表中有 `spck-cli-service`。如果没有，请重启 Claude Code。

使用该技能之前，请先以交互方式运行一次 `spck`，完成登录。

## <a name="usage"></a>使用方法

用自然语言提问即可，例如：

- “把 spck 安装为 systemd 服务”
- “让 Spck CLI 开机自动启动”
- “我的 spck-cli.service 一直在重启，能帮我调试吗？”

Claude Code 在执行每条命令前都会征求您的同意。请仔细检查，尤其是写入 `/etc/systemd/system/` 的 `sudo` 命令。

## <a name="what-the-skill-does"></a>检查内容

<a name="why-a-skill-instead-of-copy-paste"></a>

- 机器运行的是带有 `systemd` 的 Linux。
- `ExecStart` 使用 `spck` 的绝对路径。systemd 无法使用登录 shell 的 `PATH`。
- Node 不是通过 `nvm` 安装的，因为它的路径会随每次 Node 升级而改变，导致服务失效。
- 您已经登录（存在 `~/.spck-editor/.credentials.json`）。否则服务会悄无声息地退出。
- 服务用户拥有项目文件夹。否则 CLI 会因 `EACCES` 失败并不断重启。
- 无头服务器上的用户服务已启用 `loginctl enable-linger`，因此无需登录会话也能运行。

接着，它会选择**用户服务**（`~/.config/systemd/user/spck-cli.service`，无需 `sudo`）或**系统服务**（`/etc/systemd/system/spck-cli.service`），启用该服务，并检查日志，确认 CLI 已连接到中继。如果服务之后出现故障，该技能会帮助 Claude Code 诊断问题，而不只是重写文件。

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>卸载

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
