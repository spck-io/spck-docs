# <a name="getting-started"></a>はじめに

<a name="getting-started-overview"></a>

Spck Editor は、スマートフォンとタブレット向けに作られたコードエディターです。Git、プロジェクトのプレビュー、AI を標準で備えています。

## <a name="versions"></a>アプリを入手する

| アプリ | プラットフォーム | 概要 |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [ブラウザー](https://spck.io/editor) | 無料。サポーターとゴールドのサブスクリプションも選べます |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | 買い切りで、プレミアムの編集機能と Git ツールが使えます |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | Node.js と npm を使えるターミナルが加わります |

自分のウェブサイトにエディターを組み込むには、[エディターの埋め込み](./editor-embed)をご覧ください。プランの比較や、ゴールドと AI クレジットについては、[プランとゴールド](./plans)をご覧ください。

## <a name="getting-started-terminology"></a>このドキュメントで使う用語

| 用語 | 意味 |
| --- | --- |
| 追加のキーボード | スマートフォンのキーボードの上に並ぶ、コーディング用の記号の列。キーを長押しすると、ほかの記号も入力できます。 |
| タッチキーボード | 矢印キー、Tab などの編集用キーの列。 |
| タッチアクションバー | 選択したテキストの上に表示される、コピー / カット / ペーストのバー。 |
| タッチカーソル | カーソルや選択範囲を動かすための、画面上のハンドル。 |
| ⌘ / ⌥ キー | タッチキーボード上の Ctrl（Mac では Command）と Alt（Mac では Option）。**環境設定 → タッチ** でオンにします。 |
| ファイルメニュー | サイドメニューの **ファイル** タブ。 |
| タブレットモード | 大きな画面向けのデスクトップ風レイアウト。**環境設定 → タッチ** にあります。 |

## <a name="keyboard-shortcuts"></a>キーボードショートカット

<a name="keyboard-shortcuts-overview"></a>

物理キーボード、またはタッチキーボードの ⌘ キーと ⌥ キーで使えます。すべてのショートカットは **環境設定 → エディタ設定 → キーボードショートカット** で確認できます。

### <a name="keyboard-shortcuts-editor"></a>編集

| ショートカット | 操作 |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | 元に戻す / やり直す |
| ⌘ D | 行を複製 |
| ⌘ / | 行のコメントを切り替え |
| ⌥ F | コードを整形 |
| ⌘ F | 検索 |
| ⌘ G / ⌘ ⇧ G | 次 / 前を検索（選択中のテキストを使用） |
| ⌘ L | 指定した行へ移動 |

### <a name="keyboard-shortcuts-quick-actions"></a>アプリ

| ショートカット | 操作 |
| --- | --- |
| ⌘ O | 最近使用したファイル |
| ⌘ M | メニューの表示 / 非表示 |
| ⌘ ⇧ C | Git コミット |
| ⌘ ⇧ P | プロジェクトのプレビューを実行 |
| ⌘ ⌥ P | プロジェクトのプレビューの表示 / 非表示 |
| ⌘ P | 現在のファイルをプレビュー（Markdown、SVG） |
| ⌘ ⇧ B | ブラウザープレビューを開く（リモートプロジェクト） |
| ⌘ K | コマンドパレット（サポーター、ゴールド、または Lite） |

<a name="screen-reader-support"></a>キーボードだけで操作する場合や、スクリーンリーダーを使う場合は、[スクリーンリーダー対応](./screen-reader-support)をご覧ください。

## <a name="touch-settings"></a>タッチ設定

以下はすべて **環境設定 → タッチ** にあります。

| 設定 | 機能 |
| --- | --- |
| <a name="touch-settings-extra"></a>追加のキーボード | キーボードの上にコーディング用の記号を表示します。 |
| <a name="touch-settings-predictive"></a>予測キーボード | 追加のキーボードの代わりに、次に入力しそうな順に並んだ記号をワンタップで入力できます。Lite ではデフォルトでオン。サポーター、ゴールド、または Lite が必要です。[詳細](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>タッチキーボード | 矢印キー、Tab など。キーはカスタマイズできます。 |
| ⌘ キーを表示 / ⌥ キーを表示 | タッチキーボードに Ctrl と Alt を加え、ショートカットやマルチカーソルに使えるようにします。 |
| <a name="touch-settings-action-bar"></a>タッチアクションバー | 選択時にコピー / カット / ペーストのバーを表示します。 |
| <a name="touch-settings-cursors"></a>タッチカーソル | 選択用のハンドル。オフにするのは、マウスやトラックパッドを使う場合だけにしてください。 |
| タブレットモード | 大きな画面向けのデスクトップ風レイアウト。 |

## <a name="file-navigation"></a>ファイル間の移動

<a name="file-navigation-overview"></a>

- **ファイルメニュー：** プロジェクトを閲覧します。位置アイコンをタップすると、開いているファイルに移動します。
- **パンくずリスト：** 現在のファイルがあるフォルダーから閲覧します。
- **最近使用したファイル（⌘ O）：** 名前でファイルを検索します。
- **探す** メニューと **ソース管理** メニュー：検索結果や Git の変更からファイルを開きます。

### <a name="file-navigation-tabs"></a>ファイルタブ

新しく開いたファイルのタブは、編集するまで一時的なタブです（**環境設定 → 外観 → ファイルタブモード**：*ボード「編集」のピン*）。すべてのタブを残すには *常にピン留めする* を選びます。タブは名前、拡張子、パスで並べ替えられます。タブを非表示にするには、**環境設定 → 外観 → ファイルタブを表示** をオフにします。

## <a name="advanced-editing"></a>編集のヒント

- **単語を選択：** ダブルタップします。
- **選択範囲を `()`、`[]`、`{}`、`''`、`""` で囲む：** テキストを選択してから、開き側の文字を入力します。
- **ブロックをインデント：** ブロックを選択して Tab を押します。
- <a name="multiple-cursors"></a>**マルチカーソル：** ⌥ キーをオンにし、⌥ と ⌘ を押したまま、カーソルを置きたい場所をそれぞれタップします。コマンドパレットの **Add Cursor Above** / **Add Cursor Below** も使えます。

## <a name="zen-mode"></a>Zen モード：小さな画面で表示領域を広げる

以下をオフにすると、コードを表示できる領域が広がります。

1. **環境設定 → エディタ設定 → 行番号を表示**
2. **環境設定 → 外観 → ファイルタブを表示**（代わりに ⌘ O でファイルを切り替えます）
3. **環境設定 → タッチ → タッチアクションバー**（代わりに追加のキーボードか ⌘ C / ⌘ V を使います）

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

[トークン](./git-support#git-credentials)、[プルリクエスト](./git-support#pull-request-management)、[マージの競合](./git-support#merge-conflict-resolution)、[制限](./git-support#git-limitations)については、[Git 対応](./git-support)をご覧ください。
