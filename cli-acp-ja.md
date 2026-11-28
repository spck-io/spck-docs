# <a name="ai-coding-agents-acp"></a>モバイルでのAIコーディングエージェント (ACP)

**Claude Code**、**OpenAI Codex**、**Gemini CLI** をコンピューターで実行し、スマートフォンの Spck Editor の **AI チャット** から操作できます。エージェントは、あなた自身の AI サブスクリプションで実際のファイルを扱います。メッセージは、オープンな [Agent Client Protocol (ACP)](https://agentclientprotocol.com/) を使って Spck CLI が中継します。

![Spck Editor の AI チャットからスマートフォンで Claude Code を操作する](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>セットアップ

1. プロジェクトのフォルダーで **[Spck CLI](./cli-start) をインストールして起動します**（バージョン 0.8.0 以降）。
2. CLI を実行しているのと同じコンピューター、同じユーザーアカウントで、**エージェントにサインインします**。

   | エージェント | インストール | サインイン |
   | --- | --- | --- |
   | Claude Code | Spck CLI に同梱 | `claude` |
   | OpenAI Codex | Spck CLI に同梱 | `codex login` |
   | Gemini CLI | [`gemini` をインストール](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. Spck Editor を CLI に **接続し**、**AI チャット** を開いて、切り替えメニューでエージェントを選びます。

ダッシュボードには、見つかったエージェントが一覧表示されます。見当たらないエージェントがある場合は、`l` を押して詳細を確認してください。

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

各エージェントのログイン情報は、それぞれコンピューター上に保存されます。Spck Editor がその資格情報を見ることはありません。別のマシンに移る場合は、そこでもう一度サインインしてください。

## <a name="acp-billing"></a>料金と制限

エージェントの利用料金は、Spck ではなく AI プロバイダー（Anthropic、OpenAI、Google）から請求されます。Spck が追加料金を請求することはなく、ACP のチャットで Spck の AI の利用枠を使うこともありません。

> **Claude Code：** Spck Editor のようなサードパーティのツールから Claude Code を操作する場合、Anthropic はそれを対話型の `claude` セッションとは **別のレート制限** で数えます。一方を使い切っても、もう一方にはまだ余裕があることがあります。`claude` の `/usage`、[Anthropic Console](https://platform.claude.com/usage)、[Claude Code のコスト](https://code.claude.com/docs/en/costs)で確認してください。

- **Codex：** ChatGPT のログインまたは OpenAI API キーを使います。制限は、自分で `codex` を実行する場合と同じです。
- **Gemini CLI：** Google アカウントまたは Gemini API キーを使います。[Gemini のレート制限](https://ai.google.dev/gemini-api/docs/rate-limits)をご覧ください。

**Spck のプラン：** フル版アプリでも Lite でも、無料アカウント（CLI の利用時間は 1日30分）で十分です。[プラン](./plans#feature-access)をご覧ください。

## <a name="acp-vs-server-routed"></a>ローカルエージェントとクラウドの AI チャット

| | クラウドの AI チャット（CLI なし） | ローカルエージェント（ACP） |
| --- | --- | --- |
| 実行場所 | Spck のサーバー | あなたのコンピューター |
| ファイル | エディターのプロジェクト | CLI のルート以下にある実際のファイル |
| 支払い | Spck のプランの AI 利用枠 | AI プロバイダーのアカウント |
| CLI の実行が必要 | いいえ | はい |
| スマートフォンでの許可の確認 | 必要な場合のみ | はい |

どちらもプロジェクトのルートにある `AGENTS.md` ファイルを読み込むので、チャットに常に守らせたい指示を書いておけます。ローカルエージェントは自分でこのファイルを読み、クラウドのチャットは各プロンプトにその内容を追加します（最大 20,000 文字）。

AI チャットでは、いつでも両者を切り替えられます。

## <a name="acp-configuration"></a>ACP をオフにする

ACP はデフォルトでオンです。Spck Editor からそのコンピューターでエージェントを実行できないようにするには、ダッシュボードで `a` を押すか、次のように設定します。

```json
{ "acp": { "enabled": false } }
```

エージェントは、CLI を起動するたびに検出されます。Gemini CLI は、`gemini` がインストールされている場合にだけ表示されます。

## <a name="acp-tmux"></a>長時間のセッション

接続が切れてもエージェントは動き続け、再接続するとチャットが追いつきます。ただし、CLI のターミナルを閉じるとすべて停止します。時間のかかる作業では、CLI を [tmux](./tmux) の中で起動するか、[Linux サービス](./claude-skill)として実行してください。

## <a name="acp-faq"></a>よくある質問

**スマートフォンで Claude Code を使えますか？** はい。コンピューターで `claude` にサインインし、`spck` を実行して Spck Editor から接続し、AI チャットで Claude Code を選びます。

**ノートパソコンではなく、サーバーでエージェントを実行できますか？** はい。Spck CLI が動く Linux または macOS のマシンなら、どれでも使えます。

**Lite でも使えますか？** はい。Lite の AI チャットは、ローカルエージェントだけを使います。[ユーザー認証](./cli-config#user-authentication)はオフのままにしてください。オンにすると Lite は接続できません。

## <a name="acp-troubleshooting"></a>トラブルシューティング

| 問題 | 対処法 |
| --- | --- |
| AI チャットにエージェントが表示されない | エージェントをインストールし（Gemini のみ）、サインインして、ACP がオンになっているか確認します（ダッシュボードの `a`）。CLI を再起動します。 |
| 「ACP agent requires authentication」 | CLI のコンピューターで、エージェントのサインインを実行します：`claude`、`codex login`、または `gemini`。 |
| セッションが始まらない | 上と同じです。そのうえで、`.spck-editor/logs/` のログを確認します。 |
| レート制限のエラー | メッセージは AI プロバイダーから来ています。プロバイダーの使用状況ページを確認してください。Claude Code の場合は、[別の制限](#acp-billing)があることに注意してください。 |
| チャット中に CLI がクラッシュする | 再現させながら `tail -f .spck-editor/logs/spck-*.log` を実行し、その出力を [support@spck.io](mailto:support@spck.io) に送ってください。 |
| エージェントがプロジェクトの外のファイルを編集する | エージェントは CLI のルートフォルダー内に制限されています。この問題を報告し、`spck --root` でアクセス範囲を狭めてください。 |
