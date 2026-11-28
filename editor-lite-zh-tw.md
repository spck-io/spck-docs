# <a name="editor-lite"></a>Spck Editor Lite

<a name="overview"></a>

Spck Editor Lite 是適用於 [Android](https://play.google.com/store/apps/details?id=io.spck.lite) 和 [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) 的獨立應用程式。只要購買一次，就能永久解鎖進階編輯與 Git 工具，不需要帳戶或訂閱。

它包含免費應用程式的所有功能，另外還有：

- [預測鍵盤](#predictive-keyboard)：依游標位置排序、一鍵即可輸入的符號
- [自訂程式碼片段](#custom-snippets)：在自動完成中使用您自己的程式碼範本
- **命令面板**（⌘ K）：尋找並執行任何編輯器動作
- [提取請求與提交差異](#enhanced-git-integration)
- [霓虹主題](#neon-theme)和動態 Flow 背景，Lite 獨有
- iOS 上的 [iPhone Duo 支援](./iphone-duo)

## <a name="comparison"></a>Lite 與完整版比較

| | Lite | 完整版 |
| --- | --- | --- |
| 價格 | 一次性購買 | 免費，或按月訂閱方案 |
| 預測鍵盤、命令面板 | ✓ | 支持者或金方案 |
| 自訂程式碼片段 | ✓ | 金方案 |
| 提取請求與提交差異 | ✓ | 支持者、金方案或 Node |
| 霓虹主題、Flow 背景 | ✓ | — |
| AI 聊天 | 僅限[本機代理](./cli-acp) | 使用積分的雲端 AI，以及本機代理 |
| Labs（社群專案）與金幣 | — | ✓ |
| [遠端專案](#remote-projects) | 免費每天 30 分鐘，或 CLI 帳戶有方案即無限制 | 免費每天 30 分鐘，或有方案即無限制 |

完整版的方案請參閱[方案與金幣](./plans)。

## <a name="remote-projects"></a>遠端專案

Lite 可以透過 [Spck CLI](./cli-start) 編輯您電腦或伺服器上的專案。Lite 沒有登入功能，因此限制取決於 **CLI 所登入的** Spck 帳戶。免費帳戶每天可使用 30 分鐘。若要無限時間和快速通道，該帳戶需要在完整版 Spck Editor 應用程式中購買支持者或金方案。請參閱[方案：Lite 中的遠端專案](./plans#remote-projects)。

## <a name="predictive-keyboard"></a>預測鍵盤

預測鍵盤不需要在額外的鍵盤上長按按鍵，而是根據游標位置，顯示您此刻最可能需要的符號。它依據每個符號在實際程式碼中出現在該位置的頻率來學習。

支援的語言：JavaScript、TypeScript、Python、HTML、CSS、JSON、Java、C++、Go、Markdown 和純文字。

Lite 中預設開啟。在 **設定 → 觸控功能 → 預測鍵盤** 中關閉，即可恢復標準的額外的鍵盤。它只會搭配螢幕鍵盤出現，使用實體鍵盤時不會顯示。

## <a name="custom-snippets"></a>自訂程式碼片段

程式碼片段是範本，輸入其名稱時會出現在自動完成中。每個程式碼片段屬於一種語言，因此 JavaScript 程式碼片段不會出現在 Python 檔案中。

**新增程式碼片段：**

1. 開啟 **設定 → 編輯器 → 自訂 Snippets**。
2. 選擇語言，然後點選 **+**。
3. 輸入您要鍵入的 **觸發詞**，以及要插入的 **內容**。

**預留位置** 可讓您用 Tab 在程式碼片段中跳轉：

| 語法 | 意思 |
| --- | --- |
| `$1`、`$2`、… | 依序排列的 Tab 停駐點 |
| `${1:text}` | 帶有已選取預設文字的 Tab 停駐點 |
| `$0` | 游標最後停留的位置 |

例如，觸發詞 `forloop` 搭配以下內容：

```
for (let ${1:i} = 0; ${1:i} < ${2:array}.length; ${1:i}++) {
  $0
}
```

您可以將程式碼片段匯出成檔案，再在另一台裝置上匯入。如需 React、Vue、Django 等現成的程式碼片段包，請參閱[自訂程式碼片段](./custom-snippets)。

## <a name="neon-theme"></a>霓虹主題與 Flow 背景

霓虹是帶有亮色點綴的深色主題，也是 Lite 的預設主題。請在 **設定 → 外觀 → 佈景主題** 中變更。在 **設定 → 外觀 → 背景** 中設定動態 Flow 背景。

## <a name="enhanced-git-integration"></a>提取請求與提交差異

Lite 為本機專案提供增強 Git 功能：

- 在 GitHub、GitLab、Bitbucket Cloud 和 Azure DevOps 上建立、檢視、合併和關閉提取請求。
- 查看任何提交中變更的檔案及其差異。

您仍需要 Git 供應商的權杖。設定方式請參閱 [Git 支援](./git-support#git-credentials)。在 Lite 中，**使用 AI 產生** 的草稿會透過 Spck CLI 使用[本機代理](./cli-acp)。

## <a name="iphone-duo"></a>iPhone Duo

在 iPhone Duo 上，Lite 會配合摺疊、旋轉和鍵盤調整版面，並加入動作列。請參閱 [iPhone Duo 支援](./iphone-duo)。
