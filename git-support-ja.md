# <a name="git-support"></a>Git 対応

Spck には Git が組み込まれており、Android、iOS、ブラウザーのローカルプロジェクトと、[Spck CLI](./cli-start) 経由のリモートプロジェクトで使えます。

| 機能 | 無料 | 拡張 Git 連携 |
| --- | :---: | :---: |
| クローン、コミット、プッシュ、プル、ブランチ、履歴 | ✓ | ✓ |
| [マージの競合を解決](#merge-conflict-resolution) | ✓ | ✓ |
| [プルリクエスト](#pull-request-management)：作成、レビュー、マージ、クローズ | — | ✓ |
| [コミットの差分](#enhanced-git-integration)：任意のコミットで変更されたファイル | — | ✓ |

<a name="enhanced-git-integration"></a>**拡張 Git 連携** は、Lite と、サポーター、ゴールド、Node に含まれます。[プラン](./plans#feature-access)をご覧ください。

## <a name="git-credentials"></a>プロバイダーのトークンを追加する

プッシュやプルリクエストには、個人用アクセストークンが必要です。下のリンクからトークンを作成し、**Git メニュー → 資格情報** に貼り付けます。

| プロバイダー | トークンを作成 | 付与する権限 |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">トークンを作成</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">ガイド</a> | リポジトリを選びます。リンクから開くと、**Contents** と **Pull requests**（読み取りと書き込み）、**Metadata**（読み取り）があらかじめ選択されています。 |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">トークンを作成</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">ガイド</a> | リンクから開くと、`api` があらかじめ選択されています。 |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">トークンを作成</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">ガイド</a> | **Create API token with scopes → Bitbucket** を選び、`read:repository:bitbucket`、`write:repository:bitbucket`、`read:pullrequest:bitbucket`、`write:pullrequest:bitbucket` を選択します。サインインには Atlassian のメールアドレスを使います。 |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">ガイド</a> | **User settings → Personal access tokens → New Token** で組織を選び、**Code (Read & write)** を選択します。 |

## <a name="pull-request-management"></a>プルリクエスト

GitHub.com、GitLab.com（マージリクエスト）、Bitbucket Cloud、Azure DevOps で使えます。[拡張 Git 連携](#enhanced-git-integration)が必要です。

**作成する：**

1. ブランチで作業をコミットします。ターゲットブランチをフェッチしておきます。
2. **Git メニュー → プルリクエストを作成** を開き、リモート、資格情報、ターゲットブランチを選びます。ブランチをまだプッシュしていない場合は、**プッシュ** をタップします。
3. タイトルと説明を書くか、**AIで生成** をタップしてコミットから下書きを作成します。
4. **プルリクエストを作成** をタップします。

**レビューしてマージする：**

1. **ブランチメニュー → プルリクエスト** を開き、リモートと資格情報を選びます。
2. リクエストを選ぶと、詳細が表示されます。変更されたファイルをタップすると、その差分が表示されます。
3. **マージ** または **リクエストをクローズ** をタップします。必須のレビュー、チェック、ブランチ保護など、プロバイダーのルールは引き続き適用されます。下書きや競合のあるリクエストは、ここではマージできません。

**更新** をタップすると再読み込みします。レビューやチェックは、リンクからプロバイダーのサイトで確認してください。

権限が原因で失敗した場合は、トークンを更新して（[上記](#git-credentials)を参照）もう一度お試しください。下書きは保持されます。

> **AIで生成** は [AI クレジット](./plans#ai)を使い、クレジットがなくなるとゴールドを使います。Lite では[ローカルエージェント](./cli-acp)を使います。

## <a name="commit-diffs"></a>コミットの差分

**Git → 履歴** を開いてコミットを選びます（または、コミットを長押しして **表示コミット (Commit)** を選びます）。追加、変更、削除されたファイルが表示されます。ファイルをタップすると、コミットの親と比較できます。作業中のファイルは変更されません。バイナリファイルは差分として表示できません。

## <a name="merge-conflict-resolution"></a>マージの競合を解決する

1. Git の変更一覧から、競合しているファイルを開きます。
2. 競合ごとに、**取り込む** の **現在**、**入力側**、**両方** のいずれかをタップするか、ファイルを手で編集します。
3. 競合マーカーがなくなったら、**解決済みとする (Resolve)** をタップしてファイルをステージします。
4. マージをコミットします。

タッチスクリーンでは、ファイルや Git の項目を長押しすると、ほかの操作を選べます。

## <a name="git-limitations"></a>制限

<a name="git-limitations-overview"></a>

| プロジェクトの場所 | Git エンジン | 制限 |
| --- | --- | --- |
| Android または iOS アプリ（Lite と NodeJS を含む） | ネイティブの libgit2 | プロジェクトは端末のストレージにある必要があります。非常に大きなリポジトリでは、メモリやディスクが足りなくなることがあります。 |
| ブラウザーまたは埋め込みエディター | [isomorphic-git](https://isomorphic-git.org/) | ブラウザーのメモリとストレージによって制限されます。大きなリポジトリはクローンに失敗することがあります。 |
| リモートプロジェクト（Spck CLI） | そのコンピューターにインストールされている Git | Spck による制限はありません。そのコンピューターの Git、ディスク、設定を使います。 |

- <a name="git-limitations-memory"></a>**「Native Git requires a device folder」：** プロジェクトがアプリの内部ストレージにあります。端末のストレージに移動してください。
- **大きなリポジトリ：** シャロークローンを使うか、Spck CLI 経由で作業してください。
- <a name="git-limitations-symlinks"></a>**シンボリックリンク：** ローカルプロジェクトではシンボリックリンクを擬似的な形式で保存するため、一部のビルドツールは認識できません。本物のシンボリックリンクが必要な場合は、リモートプロジェクトを使ってください。
- **プルリクエスト** は、保存したトークンを使ってプロバイダーの API に直接送信されます。

## <a name="git-limitations-cli"></a>大きなリポジトリには Spck CLI を使う

大きなリポジトリ、本物のシンボリックリンク、エディターにない Git コマンドが必要な場合は、[Spck CLI](./cli-start) 経由でプロジェクトを開きます。Git はそのコンピューター上で、そのメモリ、ディスク、ツールを使って動作し、操作はこれまでどおりスマートフォンから行えます。無料の Spck アカウントでは 1日30分使えます。[プラン](./plans#feature-access)をご覧ください。

<a name="git-related-guides"></a>
