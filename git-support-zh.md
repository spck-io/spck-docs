# <a name="git-support"></a>Git 支持

Spck 内置 Git，可用于 Android、iOS 和浏览器中的本地项目，以及通过 [Spck CLI](./cli-start) 打开的远程项目。

| 功能 | 免费 | 增强 Git |
| --- | :---: | :---: |
| 克隆、提交、推送、拉取、分支、历史记录 | ✓ | ✓ |
| [解决合并冲突](#merge-conflict-resolution) | ✓ | ✓ |
| [拉取请求](#pull-request-management)：创建、审阅、合并、关闭 | — | ✓ |
| [提交差异](#enhanced-git-integration)：任意提交中更改的文件 | — | ✓ |

<a name="enhanced-git-integration"></a>**增强 Git** 包含在 Lite 中，也包含在支持者、金方案或 Node 订阅中。请参阅[方案](./plans#feature-access)。

## <a name="git-credentials"></a>添加提供商令牌

推送和使用拉取请求都需要个人访问令牌。用下面的链接创建令牌，然后粘贴到 **Git 菜单 → Git 凭证** 中。

| 提供商 | 创建令牌 | 需要授予的权限 |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">创建令牌</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">指南</a> | 选择仓库。该链接会预选 **Contents** 和 **Pull requests**（读写）以及 **Metadata**（只读）。 |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">创建令牌</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">指南</a> | 该链接会预选 `api`。 |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">创建令牌</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">指南</a> | 选择 **Create API token with scopes → Bitbucket**，然后选中 `read:repository:bitbucket`、`write:repository:bitbucket`、`read:pullrequest:bitbucket` 和 `write:pullrequest:bitbucket`。使用您的 Atlassian 邮箱登录。 |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">指南</a> | 在 **User settings → Personal access tokens → New Token** 中选择组织，然后选中 **Code (Read & write)**。 |

## <a name="pull-request-management"></a>拉取请求

适用于 GitHub.com、GitLab.com（合并请求）、Bitbucket Cloud 和 Azure DevOps。需要[增强 Git](#enhanced-git-integration)。

**创建拉取请求：**

1. 在分支上提交您的工作。获取目标分支。
2. 打开 **Git 菜单 → 创建拉取请求**，然后选择远程仓库、凭证和目标分支。如果分支尚未推送，请点按 **推送**。
3. 填写标题和描述，或点按 **使用 AI 生成**，根据您的提交起草。
4. 点按 **创建拉取请求**。

**审阅和合并：**

1. 打开 **分支菜单 → 拉取请求**，然后选择远程仓库和凭证。
2. 选择一个请求查看详情。点按更改的文件可查看其差异。
3. 点按 **合并** 或 **关闭**。提供商的规则依然适用：必需的审阅、检查和分支保护。草稿和存在冲突的请求无法在这里合并。

点按 **刷新** 可重新加载。审阅和检查请通过链接前往提供商处理。

如果因权限问题而失败，请更新令牌（见[上文](#git-credentials)）后重试。您的草稿会保留。

> **使用 AI 生成** 会消耗您的 [AI 积分](./plans#ai)，积分用完时改用金币。在 Lite 中，它会使用[本地代理](./cli-acp)。

## <a name="commit-diffs"></a>提交差异

打开 **Git → 历史记录** 并选择一个提交（或长按它并选择 **查看提交**）。您会看到它新增、修改和删除的文件。点按文件可将其与该提交的父提交比较。这不会更改您的工作文件。二进制文件无法显示差异。

## <a name="merge-conflict-resolution"></a>解决合并冲突

1. 从 Git 更改列表中打开有冲突的文件。
2. 对每处冲突，点按 **采用当前**、**采用传入** 或 **采用两者**，或者手动编辑文件。
3. 没有剩余的冲突标记后，点按 **标记为已解决** 暂存该文件。
4. 提交此次合并。

在触摸屏上，长按文件和 Git 条目可获得更多操作。

## <a name="git-limitations"></a>限制

<a name="git-limitations-overview"></a>

| 项目所在位置 | Git 引擎 | 限制 |
| --- | --- | --- |
| Android 或 iOS 应用（包括 Lite 和 NodeJS） | 原生 libgit2 | 项目必须位于设备存储中。非常大的仓库可能耗尽内存或磁盘空间。 |
| 浏览器或嵌入式编辑器 | [isomorphic-git](https://isomorphic-git.org/) | 受浏览器内存和存储空间限制。大型仓库可能无法克隆。 |
| 远程项目（Spck CLI） | 该电脑上安装的 Git | Spck 不设限制。使用该电脑的 Git、磁盘和设置。 |

- <a name="git-limitations-memory"></a>**“Native Git requires a device folder”：** 项目位于应用的内部存储中。请将其移到设备存储。
- **大型仓库：** 使用浅克隆，或通过 Spck CLI 操作。
- <a name="git-limitations-symlinks"></a>**符号链接：** 本地项目以模拟形式存储符号链接，部分构建工具无法识别。如果需要真正的符号链接，请使用远程项目。
- **拉取请求** 会使用您保存的令牌，直接调用提供商的 API。

## <a name="git-limitations-cli"></a>大型仓库请使用 Spck CLI

如果仓库很大、需要真正的符号链接，或者要用编辑器未提供的 Git 命令，请通过 [Spck CLI](./cli-start) 打开项目。这样 Git 会在那台电脑上运行，使用它的内存、磁盘和工具，而您仍然可以在手机上操作。免费 Spck 账户每天可用 30 分钟；请参阅[方案](./plans#feature-access)。

<a name="git-related-guides"></a>
