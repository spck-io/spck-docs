# <a name="getting-started"></a>Spck CLI をはじめる

<a name="overview"></a>

Spck CLI は、スマートフォンやタブレットの Spck Editor を、パソコンやサーバー上のフォルダーにつなぎます。実際のファイルを編集し、Git、ターミナル、ローカルサーバーのプレビュー、ローカルの AI エージェントをスマートフォンから使えます。通信は暗号化されたリレーを経由するか、サポーターとゴールドでは [ファストレーン](./cli#fast-lane) で直接行われます。

![Spck Editor でリモートプロジェクトを編集する](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[紹介動画を見る](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>必要なもの

| 必要なもの | 詳細 |
| --- | --- |
| Node.js | 22.22.2 以降、24.15.0 以降、または 26.0.0 以降 |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) または [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Spck アカウント | 無料アカウントは 1日30分。サポーターとゴールドは無制限です。Lite では、CLI がサインインしているアカウントのプランが使われます（[詳細](./plans#remote-projects)）。 |
| Git 2.20 以降（任意） | リモートプロジェクトで Git を使う場合 |
| [ripgrep](https://github.com/BurntSushi/ripgrep)（任意） | プロジェクト内の検索が大幅に速くなります |

## <a name="installation"></a>インストール

インストールせずに実行するには：

```bash
npx spck@latest
```

または、グローバルにインストールしてから `spck` を実行します。

```bash
npm install -g spck
```

グローバルにインストールした場合は、`npm install -g spck@latest` で更新します。

## <a name="first-time-setup"></a>初回の実行

プロジェクトのフォルダーで `spck` を実行します。セットアップウィザードでは次のことを行います。

1. **サインインする。** Enter を押すとブラウザーが開くので、Spck アカウントにサインインします。ブラウザーがこのコンピューターに接続できない場合は、サインイン用の QR コードを読み取るか、表示されたリンクを別の端末で開きます。
2. **プロジェクトを設定する。** エディターがアクセスできるルートフォルダー（デフォルトは現在のフォルダー）と、表示名を選びます。
3. **シークレットを保護する。** フォルダーに `.gitignore` がある場合、ウィザードは `.spck-editor/` の追加を提案します。**Y** を選んでください。このフォルダーは接続用のシークレットにリンクしています。

サインイン情報は `~/.spck-editor/.credentials.json` に保存されます。後でこれらの設定を変更するには、`spck --setup` を実行します。

## <a name="connecting"></a>Spck Editor から接続する

1. Spck Editor で **プロジェクト → CLIに接続** を開きます。
2. QR アイコンをタップして、ターミナルに表示されたコードを読み取ります。スマートフォンのカメラアプリで読み取ることもできます。
3. CLI から [PIN](./cli-config#connection-pin) を求められた場合は、入力します。

読み取れない場合は、同じダイアログで、ターミナルに表示された **クライアントID** と **シークレット** を入力し、**接続** をタップします。

QR コードは、エディターが初めて接続するまで表示されます。その後は、`spck` を実行すると [ダッシュボード](./cli#dashboard) が開きます。`c` を押すと、もう一度コードを表示できます。コードが収まらない場合は、ターミナルを大きくしてください。

## <a name="next-steps"></a>次のステップ

- [CLIリファレンス](./cli)：コマンド、ダッシュボードのキー、リレー、ファストレーン、制限、トラブルシューティング
- [設定](./cli-config)：ターミナル、ファイル、セキュリティ、PIN の設定
- [AIコーディングエージェント (ACP)](./cli-acp)：スマートフォンから Claude Code、Codex、Gemini CLI を操作する
- [ファイル転送](./cli-file-transfer)：スマートフォンとコンピューターの間でファイルをコピーする
- [Tmux を使う](./tmux)：切断した後もセッションを動かし続ける
