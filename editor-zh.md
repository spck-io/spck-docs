# <a name="getting-started"></a>快速入门

<a name="getting-started-overview"></a>

Spck Editor 是一款专为手机和平板打造的代码编辑器，内置 Git、项目预览和 AI。

## <a name="versions"></a>获取应用

| 应用 | 平台 | 简介 |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [浏览器](https://spck.io/editor) | 免费，可选订阅支持者或金方案 |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | 一次性购买，解锁高级编辑和 Git 工具 |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | 增加带有 Node.js 和 npm 的终端 |

要把编辑器放到自己的网站上，请参阅[嵌入编辑器](./editor-embed)。要比较各方案并了解金币和 AI 积分，请参阅[方案与金币](./plans)。

## <a name="getting-started-terminology"></a>本文档中的术语

| 术语 | 含义 |
| --- | --- |
| 额外的键盘 | 手机键盘上方的一行编程符号。长按按键可获得更多符号。 |
| 软键盘 | 包含方向键、Tab 和其他编辑键的一行按键。 |
| 操作界面 | 选中文本时出现在文本上方的复制 / 剪切 / 粘贴栏。 |
| 触摸光标 | 屏幕上用于移动光标和选区的手柄。 |
| ⌘ / ⌥ 键 | 软键盘上的 Ctrl（Mac 上为 Command）和 Alt（Mac 上为 Option）。在 **设置 → 触控功能** 中开启。 |
| 文件菜单 | 侧边菜单中的 **文件** 选项卡。 |
| 平板电脑模式 | 适合大屏幕的桌面式布局，位于 **设置 → 触控功能**。 |

## <a name="keyboard-shortcuts"></a>键盘快捷键

<a name="keyboard-shortcuts-overview"></a>

这些快捷键可用于实体键盘，也可配合软键盘上的 ⌘ 和 ⌥ 键使用。完整列表见 **设置 → 编辑器 → 键盘快捷键**。

### <a name="keyboard-shortcuts-editor"></a>编辑

| 快捷键 | 操作 |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | 撤销 / 重做 |
| ⌘ D | 复制当前行 |
| ⌘ / | 注释或取消注释当前行 |
| ⌥ F | 格式化代码 |
| ⌘ F | 查找 |
| ⌘ G / ⌘ ⇧ G | 查找下一个 / 上一个（使用选中的文本） |
| ⌘ L | 跳转到行 |

### <a name="keyboard-shortcuts-quick-actions"></a>应用

| 快捷键 | 操作 |
| --- | --- |
| ⌘ O | 最近的文件 |
| ⌘ M | 显示或隐藏菜单 |
| ⌘ ⇧ C | Git 提交 |
| ⌘ ⇧ P | 运行项目预览 |
| ⌘ ⌥ P | 显示或隐藏项目预览 |
| ⌘ P | 预览当前文件（Markdown、SVG） |
| ⌘ ⇧ B | 打开浏览器预览（远程项目） |
| ⌘ K | 命令面板（支持者、金方案或 Lite） |

<a name="screen-reader-support"></a>如需仅用键盘操作或使用屏幕阅读器，请参阅[屏幕阅读器支持](./screen-reader-support)。

## <a name="touch-settings"></a>触控设置

以下设置都位于 **设置 → 触控功能**：

| 设置 | 作用 |
| --- | --- |
| <a name="touch-settings-extra"></a>额外的键盘 | 键盘上方的编程符号。 |
| <a name="touch-settings-predictive"></a>预测键盘 | 以一键输入的符号取代额外的键盘，并按您接下来最可能输入的内容排序。Lite 中默认开启。需要支持者、金方案或 Lite。[详情](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>软键盘 | 方向键、Tab 等按键。按键可以自定义。 |
| 显示 ⌘ 键 / 显示 ⌥ 键 | 在软键盘上添加 Ctrl 和 Alt，用于快捷键和多光标。 |
| <a name="touch-settings-action-bar"></a>操作界面 | 选中文本时显示复制 / 剪切 / 粘贴栏。 |
| <a name="touch-settings-cursors"></a>触摸光标 | 选区手柄。只有在使用鼠标或触控板时才建议关闭。 |
| 平板电脑模式 | 适合大屏幕的桌面式布局。 |

## <a name="file-navigation"></a>在文件之间切换

<a name="file-navigation-overview"></a>

- **文件菜单：** 浏览项目。点按定位图标可跳转到当前打开的文件。
- **面包屑：** 从当前文件所在的文件夹开始浏览。
- **最近的文件（⌘ O）：** 按名称搜索文件。
- **搜索** 和 **源代码控制** 菜单：从搜索结果或 Git 更改中打开文件。

### <a name="file-navigation-tabs"></a>文件选项卡

新打开文件的选项卡在您编辑之前是临时的（**设置 → 外观 → 文件选项卡模式**：*固定在编辑上*）。选择 *始终固定* 可保留每个选项卡。选项卡可以按名称、扩展名或路径排序。要隐藏选项卡，请关闭 **设置 → 外观 → 文件选项卡**。

## <a name="advanced-editing"></a>编辑技巧

- **选中单词：** 双击该单词。
- **包裹选区**（`()`、`[]`、`{}`、`''` 或 `""`）：选中文本，然后输入开头的字符。
- **缩进代码块：** 选中后按 Tab。
- <a name="multiple-cursors"></a>**多光标：** 开启 ⌥ 键，按住 ⌥ 和 ⌘，然后在每个需要光标的位置点按。也可以使用命令面板中的 **Add Cursor Above** / **Add Cursor Below**。

## <a name="zen-mode"></a>禅模式：在小屏幕上腾出更多空间

关闭以下选项，给代码留出更多空间：

1. **设置 → 编辑器 → 显示行号**
2. **设置 → 外观 → 文件选项卡**（改用 ⌘ O 切换文件）
3. **设置 → 触控功能 → 操作界面**（改用额外的键盘或 ⌘ C / ⌘ V）

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

关于[令牌](./git-support#git-credentials)、[拉取请求](./git-support#pull-request-management)、[合并冲突](./git-support#merge-conflict-resolution)和[限制](./git-support#git-limitations)，请参阅 [Git 支持](./git-support)。
