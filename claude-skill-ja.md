# <a name="claude-skill"></a>Claude スキル：Spck CLI を Linux サービスとして実行する

この [Claude Code スキル](https://docs.claude.com/en/docs/claude-code/skills)は、Spck CLI を `systemd` サービスとして設定し、起動時に開始し、クラッシュしたら再起動するようにします。Claude Code に「spck をサービスとして実行して」と頼むと、システムを確認し、実際のパスを使ってユニットファイルを書き、インストールして、動作していることを確認します。

[手動でのセットアップ](./tmux#linux-service)と同じことを行い、さらに手作業では見落としやすいチェックも行います。

## <a name="download"></a><a name="installation"></a>インストール

スキルは **`spck` を実行する Linux マシンに** インストールします。リモートサーバーの場合は、SSH 経由でそのサーバー上の Claude Code を実行してください。

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

または、<a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> をダウンロードして、そのフォルダーに保存します。次に Claude Code を起動し、`/skills` を実行して `spck-cli-service` が一覧にあることを確認します。表示されない場合は、Claude Code を再起動してください。

スキルを使う前に、`spck` を一度対話的に実行してサインインしておきます。

## <a name="usage"></a>使い方

普段の言葉で頼みます。たとえば：

- 「spck を systemd サービスとしてインストールして」
- 「Spck CLI が起動時に開始するようにして」
- 「spck-cli.service が再起動を繰り返している。デバッグしてくれる？」

Claude Code は、コマンドを実行する前に毎回確認を求めます。内容を確認してください。特に、`/etc/systemd/system/` に書き込む `sudo` コマンドには注意が必要です。

## <a name="what-the-skill-does"></a>チェックする内容

<a name="why-a-skill-instead-of-copy-paste"></a>

- マシンが `systemd` 搭載の Linux であること。
- `ExecStart` が `spck` の絶対パスを使っていること。ログインシェルの `PATH` は systemd からは使えません。
- Node が `nvm` でインストールされていないこと。nvm のパスは Node を更新するたびに変わり、サービスが動かなくなります。
- サインイン済みであること（`~/.spck-editor/.credentials.json` が存在する）。サインインしていないと、サービスは何も出力せずに終了します。
- サービスのユーザーがプロジェクトのフォルダーを所有していること。そうでないと、CLI は `EACCES` で失敗し、再起動を繰り返します。
- ヘッドレスサーバー上のユーザーサービスで `loginctl enable-linger` が有効になっていること。これにより、ログインセッションがなくてもサービスが動きます。

そのうえで、**ユーザーサービス**（`~/.config/systemd/user/spck-cli.service`、`sudo` 不要）か **システムサービス**（`/etc/systemd/system/spck-cli.service`）かを選んで有効にし、ログを確認して CLI がリレーに接続できたことを確かめます。後でサービスが動かなくなった場合も、スキルがあれば Claude Code はファイルを書き直すだけでなく、原因を調べられます。

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>アンインストール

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
