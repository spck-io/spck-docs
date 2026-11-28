# <a name="getting-started"></a>快速入門

<a name="getting-started-overview"></a>

Spck Editor 是專為手機和平板打造的程式碼編輯器，內建 Git、專案預覽和 AI。

## <a name="versions"></a>取得應用程式

| 應用程式 | 平台 | 說明 |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [瀏覽器](https://spck.io/editor) | 免費，可選擇訂閱支持者或金方案 |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | 一次性購買，解鎖進階編輯與 Git 工具 |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | 加入內含 Node.js 和 npm 的終端機 |

若要將編輯器放到您自己的網站上，請參閱[嵌入編輯器](./editor-embed)。若要比較方案，並了解金幣和 AI 積分，請參閱[方案與金幣](./plans)。

## <a name="getting-started-terminology"></a>本文件使用的術語

| 術語 | 意思 |
| --- | --- |
| 額外的鍵盤 | 手機鍵盤上方的一列程式符號。長按按鍵可取得更多符號。 |
| 軟鍵盤 | 包含方向鍵、Tab 和其他編輯按鍵的一列按鍵。 |
| 操作介面 | 選取文字時出現在上方的複製 / 剪下 / 貼上列。 |
| 觸控游標 | 螢幕上用來移動游標和選取範圍的控點。 |
| ⌘ / ⌥ 鍵 | 軟鍵盤上的 Ctrl（Mac 上為 Command）和 Alt（Mac 上為 Option）。請在 **設定 → 觸控功能** 中開啟。 |
| 檔案選單 | 側邊選單中的 **檔案** 分頁。 |
| 平板電腦模式 | 適合大螢幕的桌面式版面，位於 **設定 → 觸控功能**。 |

## <a name="keyboard-shortcuts"></a>鍵盤快捷鍵

<a name="keyboard-shortcuts-overview"></a>

這些快捷鍵可搭配實體鍵盤使用，也可搭配軟鍵盤上的 ⌘ 和 ⌥ 鍵使用。完整清單請見 **設定 → 編輯器 → 鍵盤快捷鍵**。

### <a name="keyboard-shortcuts-editor"></a>編輯

| 快捷鍵 | 動作 |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | 復原 / 重做 |
| ⌘ D | 複製目前這一行 |
| ⌘ / | 註解或取消註解這一行 |
| ⌥ F | 格式化程式碼 |
| ⌘ F | 尋找 |
| ⌘ G / ⌘ ⇧ G | 尋找下一個 / 上一個（使用選取的文字） |
| ⌘ L | 跳至指定行 |

### <a name="keyboard-shortcuts-quick-actions"></a>應用程式

| 快捷鍵 | 動作 |
| --- | --- |
| ⌘ O | 最近的文件 |
| ⌘ M | 顯示或隱藏選單 |
| ⌘ ⇧ C | Git 提交 |
| ⌘ ⇧ P | 執行專案預覽 |
| ⌘ ⌥ P | 顯示或隱藏專案預覽 |
| ⌘ P | 預覽目前的檔案（Markdown、SVG） |
| ⌘ ⇧ B | 開啟瀏覽器預覽（遠端專案） |
| ⌘ K | 命令面板（支持者、金方案或 Lite） |

<a name="screen-reader-support"></a>若只用鍵盤操作或使用螢幕閱讀器，請參閱[螢幕閱讀器支援](./screen-reader-support)。

## <a name="touch-settings"></a>觸控設定

以下設定都在 **設定 → 觸控功能** 中：

| 設定 | 作用 |
| --- | --- |
| <a name="touch-settings-extra"></a>額外的鍵盤 | 鍵盤上方的程式符號。 |
| <a name="touch-settings-predictive"></a>預測鍵盤 | 以一鍵輸入的符號取代額外的鍵盤，並依您接下來最可能輸入的內容排序。Lite 中預設開啟。需要支持者方案、金方案或 Lite。[了解更多](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>軟鍵盤 | 方向鍵、Tab 等按鍵。按鍵可以自訂。 |
| 顯示 ⌘ 鍵 / 顯示 ⌥ 鍵 | 在軟鍵盤加入 Ctrl 和 Alt，用於快捷鍵和多重游標。 |
| <a name="touch-settings-action-bar"></a>操作介面 | 選取時出現的複製 / 剪下 / 貼上列。 |
| <a name="touch-settings-cursors"></a>觸控游標 | 選取控點。只有在使用滑鼠或觸控板時才建議關閉。 |
| 平板電腦模式 | 適合大螢幕的桌面式版面。 |

## <a name="file-navigation"></a>在檔案之間切換

<a name="file-navigation-overview"></a>

- **檔案選單：** 瀏覽專案。點選定位圖示即可跳到已開啟的檔案。
- **路徑列：** 從目前檔案所在的資料夾開始瀏覽。
- **最近的文件（⌘ O）：** 依名稱搜尋檔案。
- **搜索** 和 **源代碼控制** 選單：從搜尋結果或 Git 變更中開啟檔案。

### <a name="file-navigation-tabs"></a>檔案分頁

新開啟檔案的分頁在您編輯之前都是暫時的（**設定 → 外觀 → 文件選項卡模式**：*固定在編輯上*）。選擇 *始終固定* 可保留每個分頁。分頁可依名稱、副檔名或路徑排序。若要隱藏分頁，請關閉 **設定 → 外觀 → 文件選項卡**。

## <a name="advanced-editing"></a>編輯技巧

- **選取單字：** 點兩下該單字。
- **用 `()`、`[]`、`{}`、`''` 或 `""` 包住選取內容：** 選取文字後，輸入開頭的字元。
- **縮排區塊：** 選取區塊後按 Tab。
- <a name="multiple-cursors"></a>**多重游標：** 開啟 ⌥ 鍵，按住 ⌥ 和 ⌘，再點選要放置游標的每個位置。也可以在命令面板中使用 **Add Cursor Above** / **Add Cursor Below**。

## <a name="zen-mode"></a>禪模式：在小螢幕上騰出更多空間

關閉以下設定，讓程式碼有更多空間：

1. **設定 → 編輯器 → 顯示行號**
2. **設定 → 外觀 → 文件選項卡**（改用 ⌘ O 切換檔案）
3. **設定 → 觸控功能 → 操作介面**（改用額外的鍵盤或 ⌘ C / ⌘ V）

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

請參閱 [Git 支援](./git-support)，了解[權杖](./git-support#git-credentials)、[提取請求](./git-support#pull-request-management)、[合併衝突](./git-support#merge-conflict-resolution)和[限制](./git-support#git-limitations)。
