# <a name="cli-file-transfer"></a>File Transfer Between Mobile and Desktop

<a name="overview"></a><a name="how-it-works"></a>

With [Spck CLI](./cli-start) running, your computer's folder shows up in Spck Editor next to the projects on your phone. Copy and paste files or whole folders between them, in either direction. No cable, AirDrop, or cloud storage needed.

Folders are copied with everything inside them.

## <a name="desktop-to-mobile"></a>Computer → phone

1. On your computer, start the CLI in the folder to copy from: `spck --root ~/projects`
2. Connect Spck Editor to it.
3. In the remote project, long-press a file or folder and tap **Copy**.
4. Open a project on your phone (or create one), long-press the destination folder, and tap **Paste**.

## <a name="mobile-to-desktop"></a>Phone → computer

1. On your computer, start the CLI in the folder to copy to: `spck --root ~/Desktop/from-phone`
2. Connect Spck Editor to it.
3. In a project on your phone, long-press a file or folder and tap **Copy**.
4. Open the remote project, long-press the destination folder, and tap **Paste**.

<a name="transferring-projects"></a>To copy a whole project, copy its root folder.

## <a name="tips"></a>Tips

- **Large files:** the CLI accepts files up to 10 MB by default. Raise it with `filesystem.maxFileSize`, for example `"200MB"`. See [Configuration](./cli-config#options).
- **Speed:** files are copied one at a time, so many small files take longer than a few large ones. A few hundred source files usually take seconds on home Wi-Fi.
- **Several folders:** the CLI serves one folder. Run a second CLI with another `--root` to have both available at once.
- **Security:** transfers are encrypted and signed like all CLI traffic. See [Security](./cli-config#security).
