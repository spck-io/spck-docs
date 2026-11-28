# <a name="cli-advanced-usage"></a>CLI の高度な使い方

<a name="cli-commands"></a>すべてのコマンドとダッシュボードのキーについては、[CLIリファレンス](./cli#commands)をご覧ください。

## <a name="advanced-usage"></a>複数のプロジェクト

プロジェクトごとに CLI を 1 つずつ、それぞれ別のターミナルで実行します。各 CLI は独自の設定と接続を持ち、プランの [CLI の枠](./cli#connection-limits)を 1 つずつ使います。

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

どちらも Spck Editor の **プロジェクト** パネルに表示されます。[フォルダー間でファイルをコピーする](./cli-file-transfer)ときも、この方法を使います。

## <a name="custom-config"></a>カスタム設定ファイル

用途ごとに設定ファイルを分けておき、`-c` で選びます。

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

たとえば、インターネットに公開されたサーバーでは、ターミナルをオフにして[ユーザー認証](./cli-config#user-authentication)をオンにするとよいでしょう。

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>CPU 使用率を下げる

CLI の CPU 使用率が高い場合、たいていは監視しているファイルが多すぎます。生成されるフォルダーを `watchIgnorePatterns` に追加してください。

```json
{
  "filesystem": {
    "watchIgnorePatterns": [
      "**/.git/**", "**/.spck-editor/**", "**/node_modules/**",
      "**/dist/**", "**/build/**", "**/.next/**", "**/coverage/**", "**/.cache/**"
    ]
  }
}
```

`terminal.maxTerminals` を下げることもできます。

## <a name="mobile-prompt"></a>短いシェルプロンプト

長いプロンプトは、スマートフォンの画面では折り返されてしまいます。CLI は、Bash、Zsh、Fish、PowerShell ではすでに[コンパクトなプロンプト](./cli-config#compact-prompt)（`folder $`）を使います。ほかのシェルや、独自のプロンプトを使いたい場合は、自分で設定します。

| シェル | 追加する内容 | 適用方法 |
| --- | --- | --- |
| Bash（`~/.bashrc`） | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh（`~/.zshrc`） | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell（`$PROFILE`） | `function prompt { "$ " }` | `. $PROFILE` |
| コマンドプロンプト | `PROMPT $$` | 現在のセッションのみ。設定を残すには、値が `$$` の `PROMPT` 環境変数を追加します。 |

独自のプロンプトを設定した場合は、ダッシュボードで `p` を押して、組み込みのプロンプトをオフにしてください。

## <a name="ai-coding-agents"></a>AI エージェントと長時間のセッション

- [AIコーディングエージェント (ACP)](./cli-acp)：Spck Editor の AI チャットから Claude Code、Codex、Gemini CLI を実行します。
- [Tmux を使う](./tmux)：切断した後も CLI とエージェントを動かし続けます。
- [Claude スキル：Linux サービス](./claude-skill)：起動時に CLI を自動的に開始します。
