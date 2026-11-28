# <a name="git-support"></a>Git Support

Spck has Git built in for local projects on Android, iOS, and the browser, and for remote projects through [Spck CLI](./cli-start).

| Feature | Free | Enhanced Git |
| --- | :---: | :---: |
| Clone, commit, push, pull, branches, history | ✓ | ✓ |
| [Resolve merge conflicts](#merge-conflict-resolution) | ✓ | ✓ |
| [Pull requests](#pull-request-management): create, review, merge, close | — | ✓ |
| [Commit diffs](#enhanced-git-integration): files changed in any commit | — | ✓ |

<a name="enhanced-git-integration"></a>**Enhanced Git** is included with Lite, and with Supporter, Gold, or Node. See [Plans](./plans#feature-access).

## <a name="git-credentials"></a>Add your provider token

You need a personal access token to push and to use pull requests. Create one with the link below, then paste it in **Git menu → Git Credentials**.

| Provider | Create a token | Permissions to give it |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">Create token</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">Guide</a> | Pick the repository. The link preselects **Contents** and **Pull requests** (read and write) and **Metadata** (read). |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">Create token</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">Guide</a> | The link preselects `api`. |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">Create token</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">Guide</a> | Choose **Create API token with scopes → Bitbucket**, then select `read:repository:bitbucket`, `write:repository:bitbucket`, `read:pullrequest:bitbucket`, and `write:pullrequest:bitbucket`. Sign in with your Atlassian email. |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">Guide</a> | In **User settings → Personal access tokens → New Token**, pick the organization and select **Code (Read & write)**. |

## <a name="pull-request-management"></a>Pull requests

Works with GitHub.com, GitLab.com (merge requests), Bitbucket Cloud, and Azure DevOps. Needs [Enhanced Git](#enhanced-git-integration).

**Create one:**

1. Commit your work on a branch. Fetch the target branch.
2. Open **Git menu → Create PR**, then pick the remote, credentials, and target branch. If the branch isn't pushed yet, tap **Push**.
3. Write a title and description, or tap **Generate with AI** to draft them from your commits.
4. Tap **Create PR**.

**Review and merge:**

1. Open **Branches menu → Pull Requests**, then pick the remote and credentials.
2. Select a request to see its details. Tap a changed file to view its diff.
3. Tap **Merge** or **Close**. Your provider's rules still apply: required reviews, checks, and branch protection. Drafts and requests with conflicts can't be merged here.

Tap **Refresh** to reload. For reviews and checks, follow the link to the provider.

If something fails because of permissions, update your token (see [above](#git-credentials)) and try again. Your draft is kept.

> **Generate with AI** uses your [AI credits](./plans#ai), or Gold if you're out of credits. In Lite, it uses a [local agent](./cli-acp).

## <a name="commit-diffs"></a>Commit diffs

Open **Git → History** and select a commit (or long-press it and choose **View Commit**). You'll see its added, modified, and deleted files. Tap a file to compare it with the commit's parent. This doesn't change your working files. Binary files can't be shown as diffs.

## <a name="merge-conflict-resolution"></a>Resolve merge conflicts

1. Open a conflicted file from the Git changes list.
2. For each conflict, tap **Accept Current**, **Accept Incoming**, or **Accept Both**, or edit the file by hand.
3. When no conflict markers are left, tap **Resolve** to stage the file.
4. Commit the merge.

On touch screens, long-press files and Git entries for more actions.

## <a name="git-limitations"></a>Limitations

<a name="git-limitations-overview"></a>

| Where your project is | Git engine | Limits |
| --- | --- | --- |
| Android or iOS app (including Lite and NodeJS) | Native libgit2 | The project must be in device storage. Very large repos can run out of memory or disk. |
| Browser or embedded editor | [isomorphic-git](https://isomorphic-git.org/) | Limited by browser memory and storage. Large repos may fail to clone. |
| Remote project (Spck CLI) | Git installed on that computer | None from Spck. Uses that computer's Git, disk, and settings. |

- <a name="git-limitations-memory"></a>**"Native Git requires a device folder":** the project is in the app's internal storage. Move it to device storage.
- **Large repos:** use a shallow clone, or work through Spck CLI.
- <a name="git-limitations-symlinks"></a>**Symlinks:** local projects store symlinks in an emulated form, which some build tools don't understand. Use a remote project if you need real symlinks.
- **Pull requests** go straight to your provider's API with your saved token.

## <a name="git-limitations-cli"></a>Use Spck CLI for big repos

For large repos, real symlinks, or Git commands the editor doesn't offer, open the project through [Spck CLI](./cli-start). Git then runs on that computer with its memory, disk, and tools, and you still use it from your phone. A free Spck account gets 30 minutes a day; see [Plans](./plans#feature-access).

<a name="git-related-guides"></a>
