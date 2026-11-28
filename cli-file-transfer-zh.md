# <a name="cli-file-transfer"></a>在手机与电脑之间传输文件

<a name="overview"></a><a name="how-it-works"></a>

运行 [Spck CLI](./cli-start) 后，电脑上的文件夹会出现在 Spck Editor 中，与手机上的项目并列。您可以在两者之间双向复制粘贴文件或整个文件夹。无需数据线、AirDrop 或云存储。

复制文件夹时，会连同其中的所有内容一起复制。

## <a name="desktop-to-mobile"></a>电脑 → 手机

1. 在电脑上，于要复制的源文件夹中启动 CLI：`spck --root ~/projects`
2. 用 Spck Editor 连接到它。
3. 在远程项目中，长按文件或文件夹，然后点按 **复制**。
4. 在手机上打开（或新建）一个项目，长按目标文件夹，然后点按 **粘贴**。

## <a name="mobile-to-desktop"></a>手机 → 电脑

1. 在电脑上，于要复制到的目标文件夹中启动 CLI：`spck --root ~/Desktop/from-phone`
2. 用 Spck Editor 连接到它。
3. 在手机上的项目中，长按文件或文件夹，然后点按 **复制**。
4. 打开远程项目，长按目标文件夹，然后点按 **粘贴**。

<a name="transferring-projects"></a>要复制整个项目，请复制它的根文件夹。

## <a name="tips"></a>提示

- **大文件：** CLI 默认接受最大 10 MB 的文件。可以用 `filesystem.maxFileSize` 调高，例如 `"200MB"`。请参阅[配置](./cli-config#options)。
- **速度：** 文件是逐个复制的，因此大量小文件比少数大文件耗时更长。在家庭 Wi-Fi 下，几百个源文件通常只需几秒。
- **多个文件夹：** 一个 CLI 只提供一个文件夹。再运行一个使用不同 `--root` 的 CLI，就能同时使用两个文件夹。
- **安全：** 传输与所有 CLI 流量一样经过加密和签名。请参阅[安全](./cli-config#security)。
