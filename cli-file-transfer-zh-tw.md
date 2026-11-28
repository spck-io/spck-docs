# <a name="cli-file-transfer"></a>行動裝置與電腦之間的檔案傳輸

<a name="overview"></a><a name="how-it-works"></a>

執行 [Spck CLI](./cli-start) 後，電腦上的資料夾會出現在 Spck Editor 中，與手機上的專案並列。您可以在兩者之間雙向複製貼上檔案或整個資料夾。不需要傳輸線、AirDrop 或雲端儲存空間。

複製資料夾時會連同其中所有內容一起複製。

## <a name="desktop-to-mobile"></a>電腦 → 手機

1. 在電腦上，於要複製來源的資料夾中啟動 CLI：`spck --root ~/projects`
2. 將 Spck Editor 連接到它。
3. 在遠端專案中，長按檔案或資料夾，然後點選 **複製**。
4. 在手機上開啟（或建立）一個專案，長按目的地資料夾，然後點選 **貼上**。

## <a name="mobile-to-desktop"></a>手機 → 電腦

1. 在電腦上，於要複製到的資料夾中啟動 CLI：`spck --root ~/Desktop/from-phone`
2. 將 Spck Editor 連接到它。
3. 在手機上的專案中，長按檔案或資料夾，然後點選 **複製**。
4. 開啟遠端專案，長按目的地資料夾，然後點選 **貼上**。

<a name="transferring-projects"></a>若要複製整個專案，請複製其根資料夾。

## <a name="tips"></a>提示

- **大型檔案：** CLI 預設接受最大 10 MB 的檔案。可用 `filesystem.maxFileSize` 調高，例如 `"200MB"`。請參閱[配置](./cli-config#options)。
- **速度：** 檔案會逐一複製，因此大量小檔案比少數大檔案更花時間。在家用 Wi-Fi 上，數百個原始碼檔案通常幾秒內就能完成。
- **多個資料夾：** 一個 CLI 只提供一個資料夾。再以另一個 `--root` 執行第二個 CLI，即可同時使用兩個資料夾。
- **安全性：** 傳輸會像所有 CLI 流量一樣經過加密和簽章。請參閱[安全性](./cli-config#security)。
