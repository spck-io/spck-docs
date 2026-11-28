# <a name="cli-configuration"></a>CLI 設定

<a name="configuration"></a>

各プロジェクトの設定は `.spck-editor/config/spck-cli.config.json` にあります。この `config` フォルダーは `~/.spck-editor/projects/<project-id>/` へのリンクなので、シークレットはプロジェクトの外に保存されます。

ほとんどのスイッチは、ファイルを編集しなくても[ダッシュボード](./cli#dashboard)から切り替えられます。

## <a name="default-config"></a>デフォルトの設定

```json
{
  "version": 1,
  "root": "/path/to/your/project",
  "name": "My Project",
  "terminal": {
    "enabled": true,
    "compactPrompt": true,
    "maxBufferedLines": 5000,
    "maxTerminals": 10
  },
  "security": {
    "userAuthenticationEnabled": false,
    "requirePin": false
  },
  "filesystem": {
    "maxFileSize": "10MB",
    "watchIgnorePatterns": [
      "**/.git/**",
      "**/.spck-editor/**",
      "**/node_modules/**",
      "**/*.log",
      "**/.DS_Store",
      "**/dist/**",
      "**/build/**"
    ]
  },
  "browserProxy": { "enabled": true },
  "acp": { "enabled": true }
}
```

ファイルに書かれていないオプションには、デフォルト値が使われます。

## <a name="options"></a>オプション

### <a name="terminal"></a>ターミナル

| オプション | デフォルト | 説明 |
| --- | --- | --- |
| `terminal.enabled` | `true` | ターミナルを許可します。キー：`t`。 |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | Bash、Zsh、Fish、PowerShell で短いプロンプトを使います：`folder $`（root では `folder #`）。シェルの設定ファイルは変更しません。新しいターミナルに適用されます。キー：`p`。 |
| `terminal.maxBufferedLines` | `5000` | ターミナルごとに保持するスクロールバックの行数。 |
| `terminal.maxTerminals` | `10` | 同時に開けるターミナルの数。 |

### <a name="files"></a>ファイル

| オプション | デフォルト | 説明 |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | エディターが読み書きできる最大のファイルサイズ（例：`"50MB"`）。 |
| `filesystem.watchIgnorePatterns` | ビルドと依存関係のフォルダー | 変更を監視しないパス。追加すると CPU 使用率を抑えられます。 |
| `filesystem.followLinksOutsideRoot` | `false` | ルートフォルダーの外を指すシンボリックリンクやジャンクションを許可します。 |

### <a name="features"></a>機能

| オプション | デフォルト | 説明 |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | このコンピューターで動いているサーバーを、エディターでプレビューできるようにします。キー：`b`。 |
| <a name="acp-settings"></a>`acp.enabled` | `true` | このコンピューターで、エディターがローカルの [AI エージェント](./cli-acp)を実行できるようにします。エージェントはコマンドの実行やファイルの編集ができます。キー：`a`。 |
| `languageServer.enabled` | `true` | リモートの TypeScript と Python の言語サーバー。キー：`s`、または `--no-language-server`。適用するには再起動します。 |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | [ファストレーン](./cli#fast-lane)による直接接続を許可します。ピアツーピア通信をブロックするネットワークではオフにしてください。キー：`f`。適用するには再起動します。 |

### <a name="security-options"></a>セキュリティ

| オプション | デフォルト | 説明 |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | エディターの接続時に PIN を要求します。キー：`i`。 |
| `security.userAuthenticationEnabled` | `false` | エディターの Spck アカウントも確認します。Lite は対応していません。キー：`u`。[下記](#user-authentication)をご覧ください。 |

## <a name="pin"></a>接続 PIN

ダッシュボードで `i` を押し、4〜6 桁の PIN を入力して確認します。以降、エディターはファイル、Git、ターミナル、プレビュー、エージェントにアクセスする前にキーパッドを表示します。

- PIN はスマートフォンに保存されず、QR コードにも含まれません。設定ファイルには、ソルト付きのハッシュだけが保存されます。
- 5 回間違えると、すべての端末で 60 秒間入力がロックされます。
- PIN は新しい接続と再接続に適用されます。すでに接続しているエディターは接続されたままです。
- もう一度 `i` を押すとオフになります。再びオンにすると、新しい PIN を求められます。

## <a name="security"></a>セキュリティ

- **暗号化：** リレーの通信には TLS（WSS/HTTPS）を使います。[ファストレーン](./cli#fast-lane)は WebRTC の暗号化（DTLS）を使います。
- **署名：** すべてのリクエストは、あなたのコンピューターで生成されたシークレットで署名されます。シークレットがインターネット上に送信されることはありません。QR コードをサードパーティのアプリで読み取らないでください。

**おすすめの使い方：**

1. `.spck-editor/` を `.gitignore` に入れておきます。セットアップ時に追加を提案されます。
2. 必要なフォルダーだけを公開します：ホームフォルダーではなく、`spck --root /path/to/project` のように指定します。
3. 使わない機能はオフにします：`terminal`、`browserProxy`、`acp`。
4. 共有のコンピューターでは、作業が終わったら `spck --logout` を実行します。

## <a name="user-authentication"></a>ユーザー認証

リクエストには常に署名が付きます。ユーザー認証は 2 つ目のチェックを追加し、エディターがあなたの Spck アカウントにサインインしていることを証明させます。

| | オフ（デフォルト） | オン |
| --- | --- | --- |
| 保護 | 署名付きリクエスト | 署名付きリクエスト + アカウントの確認 |
| 最初の接続 | 速い | 2〜20 秒遅くなる |
| Spck Editor Lite | 使える | **接続できない** |
| トークンの更新にインターネット接続が必要 | いいえ | はい |

CLI をインターネットに公開されたサーバーで実行していて、Lite を使わない場合はオンにしてください。

```json
{ "security": { "userAuthenticationEnabled": true } }
```

