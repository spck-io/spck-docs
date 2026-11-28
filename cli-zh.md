# <a name="cli-reference"></a>CLI 参考

<a name="key-features"></a>

第一次使用 CLI？请先阅读[快速入门](./cli-start)。

## <a name="commands"></a>命令

<a name="cli-commands"></a>

| 命令 | 作用 |
| --- | --- |
| `spck` | 在当前文件夹中启动 CLI |
| `spck --setup` | 重新运行设置向导 |
| `spck --account` | 显示您的账户邮箱和订阅 |
| `spck --logout` | 退出登录，并清除保存的凭据和连接设置 |
| `spck -r <dir>`、`--root <dir>` | 本次运行改为提供另一个文件夹 |
| `spck -c <file>`、`--config <file>` | 使用另一个[配置文件](./cli-config) |
| `spck -s <host>`、`--server <host>` | 使用指定的[中继服务器](#relay-server) |
| `spck --no-language-server` | 关闭远程 TypeScript 和 Python 语言服务器 |
| `spck --locale <code>` | 设置 CLI 的语言，例如 `en`、`ja` 或 `zh-Hans` |
| `spck -h`、`spck -v` | 显示帮助或版本 |

## <a name="dashboard"></a>仪表盘

在交互式终端中，`spck` 会打开全屏仪表盘，显示已连接的编辑器、延迟、连接类型（中继或快速通道）以及设置。从管道或服务中运行时，它会改为输出纯文本日志。

| 视图 | 按键 |
| --- | --- |
| 主视图 | `l` 日志 · `c` 二维码 · `r` 中继 · `m` 终端 · `w` 防止电脑休眠 · `q` `q` 退出 |
| 设置（主视图） | `t` 终端 · `b` 浏览器预览 · `a` AI 代理 · `s` 语言服务器 · `u` 用户验证 · `f` 快速通道 · `p` 紧凑提示符 · `i` 要求 PIN |
| 日志 | `↑` `↓` 或 `j` `k` 滚动 · `PgUp` `PgDn` 翻页 · `←` `→` 左右移动 · `g` `G` 顶部 / 底部 · `Esc` 返回 |
| 终端 | `↑` `↓` 或 `j` `k` 选择 · `x` `x` 关闭 · `Esc` 返回 |
| 中继 | `↑` `↓` 选择 · `Enter` 切换 · `Esc` 返回 |

`Ctrl+L` 重绘屏幕。`Ctrl+C` 退出；再按一次可立即退出。

## <a name="relay-server"></a>中继服务器

CLI 和编辑器通过中继服务器会合。首次运行时，CLI 会选出最快的中继并记住它。

| 中继 | 主机 |
| --- | --- |
| Relay US | `cli-na-1.spck.io` |
| Relay EU | `cli-eu-1.spck.io` |
| Relay Asia | `cli-ea-1.spck.io` |

**无需在编辑器中选择中继。** 二维码中带有 CLI 所用的中继。手动输入客户端 ID 时，编辑器会先连接最近的中继，再由它转到 CLI 所在的中继。

要切换中继，请在仪表盘中按 `r` 查看每个中继的延迟，或用 `spck -s <host>` 启动。您的选择会被保存。旧主机 `cli-sa-1` 和 `cli-sas-1` 仍然可用，分别指向 Relay US 和 Relay Asia。

## <a name="fast-lane"></a>快速通道（Fast Lane）

快速通道通过 WebRTC 把编辑器与 CLI **直接** 连接起来，而不是让每条消息都经过中继。平均速度约为中继的 2 倍，因此文件、搜索、Git 和终端的响应都更快。建立连接时仍会用到中继。

**要求：** CLI 所登录的账户拥有支持者或金方案订阅，使用 Spck CLI 0.7.0+，并且两台设备都支持 WebRTC。

**开启或关闭：**

- **编辑器：** 在 **连接到 CLI** 中或编辑连接时，使用 **⚡ 快速通道** 开关。支持者和金方案的新连接默认开启，Lite 中默认关闭。
- **CLI：** 在仪表盘中按 `f`，或设置 [`fastLane.enabled`](./cli-config#fast-lane-settings)。重启 CLI 后生效。

文件面板会显示当前使用的连接，例如 `Fast Lane · 24 ms` 或 `Relay · 80 ms`。

**如果快速通道无法连接**，编辑器会回退到中继，并告诉您原因。常见原因：CLI 版本过旧（`npm i -g spck`）、CLI 中关闭了快速通道、某一端不支持 WebRTC，或者网络阻止了点对点流量。

**安全：** WebRTC 会加密流量（DTLS），CLI 的登录证明与这一特定会话绑定。请求仍然像经过中继时一样进行签名。

## <a name="connection-limits"></a>方案与限制

| 方案 | 可同时连接的 CLI | 每日时长 | 快速通道 |
| --- | :---: | :---: | :---: |
| 免费 | 1 | 30 分钟 | — |
| 支持者 | 2 | 无限制 | ✓ |
| 金 | 5 | 无限制 | ✓ |

- 免费的每日限额在 UTC 00:00 重置。
- 每个运行中的 CLI 占用一个名额。一个 CLI 同一时间只能连接一个编辑器。
- 限制取决于 **CLI** 所登录的账户，从 Lite 连接时也是如此。请参阅[方案](./plans#remote-projects)。
- 运行 `spck --account` 可查看您的方案。

## <a name="troubleshooting"></a>故障排除

<a name="daily-workflow"></a>

| 问题 | 解决方法 |
| --- | --- |
| 编辑器找不到 CLI | 检查两者是否使用 **同一个中继**。然后尝试 `spck --logout` 和 `spck`。确保防火墙允许 443 端口上的 WebSocket 流量。 |
| “……无法使用快速通道，改用中继……” | 您仍然通过中继连接。原因请参阅[快速通道](#fast-lane)。 |
| 二维码无法扫描 | 在 Spck Editor 的 **连接到 CLI** 中扫描，或把终端调大。不要使用第三方二维码应用：二维码中包含您的密钥。 |
| 找不到根目录 | 运行 `spck --setup` 或 `spck --root /correct/path`。 |
| 设置似乎已损坏 | 运行 `spck --logout`，然后运行 `spck --setup`。 |
| Git 无法使用 | 安装 Git 2.20+，并用 `git --version` 检查。 |
| 搜索很慢 | 安装 ripgrep（`brew install ripgrep`、`sudo apt-get install ripgrep` 或 `choco install ripgrep`）。CLI 会自动找到它。 |
| 权限被拒绝 | 以文件所有者的身份运行 CLI。不要使用 `sudo`。 |
| “已达到最大 CLI 连接数 X” | 关闭另一个正在运行的 CLI，或升级方案。请参阅[限制](#connection-limits)。 |
| “已达到每日……免费使用限额” | 等待 UTC 00:00 重置，或升级到支持者或金方案。 |

<a name="support"></a>仍然无法解决？请发送邮件至 [support@spck.io](mailto:support@spck.io)，或使用 Spck Editor 设置中的 **报告问题**。
