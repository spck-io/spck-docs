# <a name="editor-lite"></a>Spck Editor Lite 版本

<a name="overview"></a>

Spck Editor Lite 是一款独立应用，提供 [Android](https://play.google.com/store/apps/details?id=io.spck.lite) 和 [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) 版本。一次购买即可永久解锁高级编辑和 Git 工具，无需账户或订阅。

它包含免费版应用的全部功能，另外还有：

- [预测键盘](#predictive-keyboard)：根据光标位置排序的一键输入符号
- [自定义代码片段](#custom-snippets)：在自动补全中使用您自己的代码模板
- **命令面板**（⌘ K）：查找并运行任何编辑器操作
- [拉取请求和提交差异](#enhanced-git-integration)
- [霓虹主题](#neon-theme)和动态 Flow 背景，仅 Lite 提供
- iOS 上的 [iPhone Duo 支持](./iphone-duo)

## <a name="comparison"></a>Lite 与完整版对比

| | Lite | 完整版 |
| --- | --- | --- |
| 价格 | 一次性购买 | 免费，或按月订阅方案 |
| 预测键盘、命令面板 | ✓ | 支持者或金方案 |
| 自定义代码片段 | ✓ | 金方案 |
| 拉取请求和提交差异 | ✓ | 支持者、金方案或 Node |
| 霓虹主题、Flow 背景 | ✓ | — |
| AI 聊天 | 仅限[本地代理](./cli-acp) | 使用积分的云端 AI，以及本地代理 |
| Labs（社区项目）和金币 | — | ✓ |
| [远程项目](#remote-projects) | 免费每天 30 分钟；CLI 的账户订阅方案后无限制 | 免费每天 30 分钟；订阅方案后无限制 |

完整版的方案请参阅[方案与金币](./plans)。

## <a name="remote-projects"></a>远程项目

Lite 可以通过 [Spck CLI](./cli-start) 编辑您电脑或服务器上的项目。Lite 没有登录功能，因此限制取决于 **CLI 所登录的** Spck 账户。免费账户每天可用 30 分钟。如需无限时长和快速通道，该账户需要拥有在完整版 Spck Editor 应用中购买的支持者或金方案。请参阅[方案：Lite 中的远程项目](./plans#remote-projects)。

## <a name="predictive-keyboard"></a>预测键盘

预测键盘不需要您在额外的键盘上长按按键，而是根据光标所在位置，直接显示您此刻最可能用到的符号。它依据每个符号在真实代码中同类位置出现的频率来学习。

支持的语言：JavaScript、TypeScript、Python、HTML、CSS、JSON、Java、C++、Go、Markdown 和纯文本。

Lite 中默认开启。在 **设置 → 触控功能 → 预测键盘** 中关闭它，即可换回标准的“额外的键盘”。它只会和屏幕键盘一起出现，使用实体键盘时不会显示。

## <a name="custom-snippets"></a>自定义代码片段

代码片段是一种模板，输入其名称时会出现在自动补全中。每个代码片段属于一种语言，因此 JavaScript 代码片段不会出现在 Python 文件中。

**添加代码片段：**

1. 打开 **设置 → 编辑器 → 自定 Snippets**。
2. 选择语言，然后点按 **+**。
3. 输入您要键入的 **触发词**，以及要插入的 **正文**。

**占位符** 让您可以用 Tab 在代码片段中逐个跳转：

| 语法 | 含义 |
| --- | --- |
| `$1`、`$2`、… | 制表位，按顺序跳转 |
| `${1:text}` | 带有已选中默认文本的制表位 |
| `$0` | 光标最终停留的位置 |

例如，触发词 `forloop` 搭配以下正文：

```
for (let ${1:i} = 0; ${1:i} < ${2:array}.length; ${1:i}++) {
  $0
}
```

您可以把代码片段导出到文件，再在另一台设备上导入。React、Vue、Django 等现成的代码片段包，请参阅[自定义代码片段](./custom-snippets)。

## <a name="neon-theme"></a>霓虹主题和 Flow 背景

霓虹（Neon）是一款带有明亮强调色的深色主题，也是 Lite 的默认主题。可在 **设置 → 外观 → 主题** 中更改。在 **设置 → 外观 → 背景** 中设置动态 Flow 背景。

## <a name="enhanced-git-integration"></a>拉取请求和提交差异

Lite 为本地项目提供增强 Git：

- 在 GitHub、GitLab、Bitbucket Cloud 和 Azure DevOps 上创建、审阅、合并和关闭拉取请求。
- 查看任意提交中更改的文件及其差异。

您仍然需要 Git 提供商的令牌。设置方法请参阅 [Git 支持](./git-support#git-credentials)。在 Lite 中，**使用 AI 生成** 的草稿会通过 Spck CLI 使用[本地代理](./cli-acp)。

## <a name="iphone-duo"></a>iPhone Duo

在 iPhone Duo 上，Lite 会随折叠、旋转和键盘自动调整，并增加一个操作栏。请参阅 [iPhone Duo 支持](./iphone-duo)。
