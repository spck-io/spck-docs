# <a name="git-support"></a>Git 支援

Spck 內建 Git，適用於 Android、iOS 和瀏覽器上的本機專案，也可透過 [Spck CLI](./cli-start) 用於遠端專案。

| 功能 | 免費 | 增強 Git |
| --- | :---: | :---: |
| 複製存放庫、提交、推送、拉取、分支、歷史記錄 | ✓ | ✓ |
| [解決合併衝突](#merge-conflict-resolution) | ✓ | ✓ |
| [提取請求](#pull-request-management)：建立、檢視、合併、關閉 | — | ✓ |
| [提交差異](#enhanced-git-integration)：任何提交中變更的檔案 | — | ✓ |

<a name="enhanced-git-integration"></a>**增強 Git** 包含在 Lite 中，也包含在支持者、金方案或 Node 訂閱中。請參閱[方案](./plans#feature-access)。

## <a name="git-credentials"></a>新增供應商權杖

推送和使用提取請求需要個人存取權杖。請透過下方連結建立權杖，然後貼到 **Git 選單 → Git 憑證**。

| 供應商 | 建立權杖 | 要授予的權限 |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">建立權杖</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">指南</a> | 選擇存放庫。連結已預先選取 **Contents** 和 **Pull requests**（讀取和寫入）以及 **Metadata**（讀取）。 |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">建立權杖</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">指南</a> | 連結已預先選取 `api`。 |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">建立權杖</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">指南</a> | 選擇 **Create API token with scopes → Bitbucket**，然後選取 `read:repository:bitbucket`、`write:repository:bitbucket`、`read:pullrequest:bitbucket` 和 `write:pullrequest:bitbucket`。請使用您的 Atlassian 電子郵件登入。 |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">指南</a> | 在 **User settings → Personal access tokens → New Token** 中，選擇組織並選取 **Code (Read & write)**。 |

## <a name="pull-request-management"></a>提取請求

支援 GitHub.com、GitLab.com（合併請求）、Bitbucket Cloud 和 Azure DevOps。需要[增強 Git](#enhanced-git-integration)。

**建立提取請求：**

1. 在分支上提交您的工作。擷取目標分支。
2. 開啟 **Git 選單 → 建立提取要求**，然後選擇遠端、憑證和目標分支。若分支尚未推送，請點選 **推送**。
3. 撰寫標題和說明，或點選 **使用 AI 產生**，根據您的提交產生草稿。
4. 點選 **建立提取要求**。

**檢視與合併：**

1. 開啟 **分支選單 → 提取請求**，然後選擇遠端和憑證。
2. 選取一個請求以查看詳細資料。點選變更的檔案即可查看其差異。
3. 點選 **合併** 或 **關閉**。供應商的規則仍然適用：必要的審查、檢查和分支保護。草稿以及有衝突的請求無法在這裡合併。

點選 **重新整理** 即可重新載入。審查和檢查請透過連結前往供應商網站。

若因權限問題而失敗，請更新您的權杖（請參閱[上方說明](#git-credentials)）後再試一次。您的草稿會保留。

> **使用 AI 產生** 會使用您的 [AI 積分](./plans#ai)，積分用完時則使用金幣。在 Lite 中，它會使用[本機代理](./cli-acp)。

## <a name="commit-diffs"></a>提交差異

開啟 **Git → 日誌歷史** 並選取一個提交（或長按它並選擇 **檢視提交 (Commit)**）。您會看到該提交新增、修改和刪除的檔案。點選檔案即可與該提交的父提交比較。這不會變更您的工作檔案。二進位檔案無法顯示差異。

## <a name="merge-conflict-resolution"></a>解決合併衝突

1. 從 Git 變更清單中開啟有衝突的檔案。
2. 針對每個衝突，點選 **接受目前**、**接受連入** 或 **接受兩者**，或手動編輯檔案。
3. 沒有剩餘的衝突標記後，點選 **標記為已解決** 以暫存該檔案。
4. 提交這次合併。

在觸控螢幕上，長按檔案和 Git 項目可取得更多動作。

## <a name="git-limitations"></a>限制

<a name="git-limitations-overview"></a>

| 專案所在位置 | Git 引擎 | 限制 |
| --- | --- | --- |
| Android 或 iOS 應用程式（包括 Lite 和 NodeJS） | 原生 libgit2 | 專案必須位於裝置儲存空間中。非常大的存放庫可能會耗盡記憶體或磁碟空間。 |
| 瀏覽器或嵌入式編輯器 | [isomorphic-git](https://isomorphic-git.org/) | 受瀏覽器的記憶體和儲存空間限制。大型存放庫可能無法複製。 |
| 遠端專案（Spck CLI） | 該電腦上安裝的 Git | Spck 不設限制。使用該電腦的 Git、磁碟和設定。 |

- <a name="git-limitations-memory"></a>**「Native Git requires a device folder」：** 專案位於應用程式的內部儲存空間中。請將它移到裝置儲存空間。
- **大型存放庫：** 請使用淺層複製，或透過 Spck CLI 作業。
- <a name="git-limitations-symlinks"></a>**符號連結：** 本機專案以模擬形式儲存符號連結，部分建置工具無法辨識。若需要真正的符號連結，請使用遠端專案。
- **提取請求** 會使用您儲存的權杖，直接傳送到供應商的 API。

## <a name="git-limitations-cli"></a>大型存放庫請使用 Spck CLI

若是大型存放庫、需要真正的符號連結，或要使用編輯器未提供的 Git 指令，請透過 [Spck CLI](./cli-start) 開啟專案。如此 Git 會在該電腦上執行，使用其記憶體、磁碟和工具，而您仍可在手機上操作。免費的 Spck 帳戶每天可使用 30 分鐘；請參閱[方案](./plans#feature-access)。

<a name="git-related-guides"></a>
