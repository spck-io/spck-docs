# <a name="getting-started"></a>Spck CLI 快速入门

<a name="overview"></a>

Spck CLI 把手机或平板上的 Spck Editor 连接到您电脑或服务器上的文件夹。您可以在手机上编辑真实的文件，并使用 Git、终端、本地服务器预览和本地 AI 代理。流量经过加密中继传输；支持者和金方案还可以通过[快速通道](./cli#fast-lane)直接连接。

![在 Spck Editor 中编辑远程项目](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[观看宣传视频](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>要求

| 要求 | 说明 |
| --- | --- |
| Node.js | 22.22.2+、24.15.0+ 或 26.0.0+ |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) 或 [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Spck 账户 | 免费账户每天可用 30 分钟。支持者和金方案无限制。Lite 使用 CLI 所登录账户的方案（[详情](./plans#remote-projects)）。 |
| Git 2.20+（可选） | 用于远程项目中的 Git |
| [ripgrep](https://github.com/BurntSushi/ripgrep)（可选） | 大幅加快项目搜索 |

## <a name="installation"></a>安装

无需安装即可运行：

```bash
npx spck@latest
```

或者全局安装，然后运行 `spck`：

```bash
npm install -g spck
```

使用 `npm install -g spck@latest` 更新全局安装。

## <a name="first-time-setup"></a>首次运行

在项目文件夹中运行 `spck`。设置向导会：

1. **登录。** 按 Enter 打开浏览器，登录您的 Spck 账户。如果浏览器无法访问这台电脑，请扫描登录二维码，或在另一台设备上打开终端中打印的链接。
2. **设置项目。** 选择编辑器可以访问的根文件夹（默认为当前文件夹）以及显示名称。
3. **保护密钥。** 如果文件夹中有 `.gitignore`，向导会提议添加 `.spck-editor/`。请选择 **Y**——该文件夹链接到您的连接密钥。

登录信息保存在 `~/.spck-editor/.credentials.json` 中。以后要更改这些设置，请运行 `spck --setup`。

## <a name="connecting"></a>从 Spck Editor 连接

1. 在 Spck Editor 中打开 **项目 → 连接到 CLI**。
2. 点按二维码图标，扫描终端中的二维码。也可以用手机的相机应用扫描。
3. 如果 CLI 要求输入 [PIN](./cli-config#connection-pin)，请输入。

无法扫描？在同一个对话框中输入终端显示的 **客户端 ID** 和 **密钥**，然后点按 **连接**。

在编辑器首次连接之前，二维码会一直显示。之后，`spck` 会打开[仪表盘](./cli#dashboard)；按 `c` 可再次显示二维码。如果二维码显示不全，请把终端窗口调大。

## <a name="next-steps"></a>后续步骤

- [CLI 参考](./cli)：命令、仪表盘按键、中继、快速通道、限制、故障排除
- [配置](./cli-config)：终端、文件、安全和 PIN 设置
- [AI 编程助手 (ACP)](./cli-acp)：在手机上操控 Claude Code、Codex 或 Gemini CLI
- [文件传输](./cli-file-transfer)：在手机和电脑之间复制文件
- [使用 Tmux](./tmux)：断开连接后保持会话运行
