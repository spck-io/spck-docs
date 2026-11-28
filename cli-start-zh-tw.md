# <a name="getting-started"></a>Spck CLI 快速入門

<a name="overview"></a>

Spck CLI 會將手機或平板上的 Spck Editor 連接到您電腦或伺服器上的資料夾。您可以在手機上編輯真實的檔案，並使用 Git、終端機、本機伺服器預覽和本機 AI 代理。流量會經過加密的中繼，支持者和金方案則可透過[快速通道](./cli#fast-lane)直接連線。

![在 Spck Editor 中編輯遠端專案](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[觀看宣傳影片](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>需求

| 需求 | 詳細資訊 |
| --- | --- |
| Node.js | 22.22.2+、24.15.0+ 或 26.0.0+ |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) 或 [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Spck 帳戶 | 免費帳戶每天 30 分鐘。支持者和金方案無限制。Lite 使用 CLI 所登入帳戶的方案（[詳細資訊](./plans#remote-projects)）。 |
| Git 2.20+（選用） | 用於遠端專案中的 Git |
| [ripgrep](https://github.com/BurntSushi/ripgrep)（選用） | 大幅加快專案搜尋速度 |

## <a name="installation"></a>安裝

不安裝直接執行：

```bash
npx spck@latest
```

或是全域安裝後執行 `spck`：

```bash
npm install -g spck
```

使用 `npm install -g spck@latest` 更新全域安裝。

## <a name="first-time-setup"></a>首次執行

在專案資料夾中執行 `spck`。設定精靈會：

1. **讓您登入。** 按 Enter 開啟瀏覽器並登入您的 Spck 帳戶。若瀏覽器無法連到這台電腦，請在另一台裝置上掃描登入 QR 碼，或開啟印出的連結。
2. **設定專案。** 選擇編輯器可存取的根資料夾（預設：目前的資料夾）和顯示名稱。
3. **保護機密資訊。** 若資料夾中有 `.gitignore`，精靈會提議加入 `.spck-editor/`。請選擇 **Y**，因為該資料夾連結到您的連線密鑰。

您的登入資訊會儲存在 `~/.spck-editor/.credentials.json`。之後若要變更這些設定，請執行 `spck --setup`。

## <a name="connecting"></a>從 Spck Editor 連線

1. 在 Spck Editor 中開啟 **專案 → 連接到 CLI**。
2. 點選 QR 圖示並掃描終端機中的 QR 碼。也可以用手機的相機應用程式掃描。
3. 若 CLI 要求輸入 [PIN](./cli-config#connection-pin)，請輸入。

無法掃描？請在同一個對話框中輸入終端機顯示的 **用戶端 ID** 和 **密鑰**，然後點選 **連接**。

在編輯器第一次連線之前，QR 碼會一直顯示。之後 `spck` 會開啟[儀表板](./cli#dashboard)；按 `c` 可再次顯示 QR 碼。若 QR 碼顯示不完整，請將終端機視窗放大。

## <a name="next-steps"></a>後續步驟

- [CLI 參考](./cli)：指令、儀表板按鍵、中繼、快速通道、限制、疑難排解
- [配置](./cli-config)：終端機、檔案、安全性與 PIN 設定
- [AI 程式設計助手 (ACP)](./cli-acp)：從手機操作 Claude Code、Codex 或 Gemini CLI
- [檔案傳輸](./cli-file-transfer)：在手機與電腦之間複製檔案
- [使用 Tmux](./tmux)：中斷連線後讓工作階段繼續執行
