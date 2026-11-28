# <a name="cli-reference"></a>CLI 參考

<a name="key-features"></a>

第一次使用 CLI？請從[快速入門](./cli-start)開始。

## <a name="commands"></a>指令

<a name="cli-commands"></a>

| 指令 | 作用 |
| --- | --- |
| `spck` | 在目前的資料夾中啟動 CLI |
| `spck --setup` | 重新執行設定精靈 |
| `spck --account` | 顯示您的帳戶電子郵件和訂閱 |
| `spck --logout` | 登出並清除已儲存的憑證和連線設定 |
| `spck -r <dir>`, `--root <dir>` | 本次執行改為提供另一個資料夾 |
| `spck -c <file>`, `--config <file>` | 使用不同的[設定檔](./cli-config) |
| `spck -s <host>`, `--server <host>` | 使用指定的[中繼伺服器](#relay-server) |
| `spck --no-language-server` | 關閉遠端 TypeScript 和 Python 語言伺服器 |
| `spck --locale <code>` | 設定 CLI 語言，例如 `en`、`ja` 或 `zh-Hans` |
| `spck -h`, `spck -v` | 顯示說明或版本 |

## <a name="dashboard"></a>儀表板

在互動式終端機中，`spck` 會開啟全螢幕儀表板。它會顯示已連線的編輯器、延遲、連線類型（中繼或快速通道）和設定。從管線或服務執行時，則會改為輸出純文字記錄。

| 檢視 | 按鍵 |
| --- | --- |
| 主畫面 | `l` 記錄 · `c` QR 碼 · `r` 中繼 · `m` 終端機 · `w` 讓電腦保持喚醒 · `q` `q` 結束 |
| 設定（主畫面） | `t` 終端機 · `b` 瀏覽器預覽 · `a` AI 代理 · `s` 語言伺服器 · `u` 使用者驗證 · `f` 快速通道 · `p` 精簡提示字元 · `i` 要求 PIN |
| 記錄 | `↑` `↓` 或 `j` `k` 捲動 · `PgUp` `PgDn` 翻頁 · `←` `→` 左右平移 · `g` `G` 頂端 / 底端 · `Esc` 返回 |
| 終端機 | `↑` `↓` 或 `j` `k` 選取 · `x` `x` 關閉 · `Esc` 返回 |
| 中繼 | `↑` `↓` 選取 · `Enter` 切換 · `Esc` 返回 |

`Ctrl+L` 會重繪畫面。`Ctrl+C` 會結束；再按一次即可立即退出。

## <a name="relay-server"></a>中繼伺服器

CLI 和編輯器透過中繼伺服器相互連線。首次執行時，CLI 會選擇最快的中繼並記住它。

| 中繼 | 主機 |
| --- | --- |
| Relay US | `cli-na-1.spck.io` |
| Relay EU | `cli-eu-1.spck.io` |
| Relay Asia | `cli-ea-1.spck.io` |

**您不需要在編輯器中選擇中繼。** QR 碼中已包含 CLI 的中繼。手動輸入用戶端 ID 時，編輯器會先連到最近的中繼，再由它轉送到 CLI 所用的中繼。

若要切換，請在儀表板中按 `r` 查看每個中繼的延遲，或用 `spck -s <host>` 啟動。您的選擇會被儲存。舊的主機 `cli-sa-1` 和 `cli-sas-1` 仍可使用，分別指向 Relay US 和 Relay Asia。

## <a name="fast-lane"></a>快速通道

快速通道透過 WebRTC 將編輯器**直接**連到 CLI，而不是讓每則訊息都經過中繼。平均速度約快 2 倍，檔案、搜尋、Git 和終端機的回應都會更靈敏。建立連線時仍會使用中繼。

**需求：** CLI 所登入的帳戶擁有支持者或金方案訂閱、Spck CLI 0.7.0+，且兩台裝置都支援 WebRTC。

**開啟或關閉：**

- **編輯器：** 在 **連接到 CLI** 或編輯連線時，使用 **⚡ 快速通道** 開關。支持者和金方案的新連線預設開啟，Lite 中預設關閉。
- **CLI：** 在儀表板中按 `f`，或設定 [`fastLane.enabled`](./cli-config#fast-lane-settings)。重新啟動 CLI 後生效。

檔案面板會顯示目前使用的連線，例如 `Fast Lane · 24 ms` 或 `Relay · 80 ms`。

**若快速通道無法連線**，編輯器會改用中繼並告訴您原因。常見原因：CLI 版本過舊（`npm i -g spck`）、CLI 中已關閉快速通道、其中一端沒有 WebRTC，或網路封鎖點對點流量。

**安全性：** WebRTC 會加密流量（DTLS），且 CLI 的登入證明會綁定到該工作階段。請求仍會像透過中繼時一樣經過簽章。

## <a name="connection-limits"></a>方案與限制

| 方案 | 同時連線的 CLI | 每日時間 | 快速通道 |
| --- | :---: | :---: | :---: |
| 免費 | 1 | 30 分鐘 | — |
| 支持者 | 2 | 無限制 | ✓ |
| 金 | 5 | 無限制 | ✓ |

- 免費的每日限制會在 00:00 UTC 重設。
- 每個執行中的 CLI 佔用一個名額。一個 CLI 同時只能有一個編輯器連線。
- 限制取決於 **CLI** 所登入的帳戶，從 Lite 連線時也一樣。請參閱[方案](./plans#remote-projects)。
- 執行 `spck --account` 即可查看您的方案。

## <a name="troubleshooting"></a>疑難排解

<a name="daily-workflow"></a>

| 問題 | 解決方式 |
| --- | --- |
| 編輯器找不到 CLI | 確認雙方使用**相同的中繼**。然後試試 `spck --logout` 和 `spck`。確認防火牆允許連接埠 443 上的 WebSocket 流量。 |
| 「Fast Lane unavailable … using relay」 | 您仍透過中繼連線。原因請參閱[快速通道](#fast-lane)。 |
| 無法掃描 QR 碼 | 從 Spck Editor 的 **連接到 CLI** 掃描，或放大終端機。請避免使用第三方 QR 碼應用程式：QR 碼中含有您的密鑰。 |
| 找不到根目錄 | 執行 `spck --setup`，或 `spck --root /correct/path`。 |
| 設定看起來有問題 | 執行 `spck --logout`，再執行 `spck --setup`。 |
| Git 無法運作 | 安裝 Git 2.20+，並用 `git --version` 確認。 |
| 搜尋很慢 | 安裝 ripgrep（`brew install ripgrep`、`sudo apt-get install ripgrep` 或 `choco install ripgrep`）。CLI 會自動找到它。 |
| 權限遭拒 | 以擁有這些檔案的使用者身分執行 CLI。請勿使用 `sudo`。 |
| 「Maximum of X CLI connections reached」 | 關閉另一個執行中的 CLI，或升級方案。請參閱[限制](#connection-limits)。 |
| 「Daily free tier limit … reached」 | 等待 00:00 UTC 重設，或升級到支持者或金方案。 |

<a name="support"></a>仍有問題？請寄信至 [support@spck.io](mailto:support@spck.io)，或使用 Spck Editor 設定中的 **回報問題**。
