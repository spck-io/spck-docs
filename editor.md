# <a name="getting-started"></a>Getting Started

<a name="getting-started-overview"></a>

Spck Editor is a code editor built for phones and tablets, with Git, project preview, and AI built in.

## <a name="versions"></a>Get the app

| App | Platforms | What it is |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [Browser](https://spck.io/editor) | Free, with optional Supporter and Gold subscriptions |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | One-time purchase that unlocks premium editing and Git tools |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | Adds a terminal with Node.js and npm |

To put the editor on your own website, see [Embedding the Editor](./editor-embed). To compare plans, and learn about Gold and AI credits, see [Plans and Gold](./plans).

## <a name="getting-started-terminology"></a>Terms used in these docs

| Term | Meaning |
| --- | --- |
| Extra Keyboard | Row of coding symbols above the phone keyboard. Press and hold a key for more symbols. |
| Touch Keyboard | Row with arrow keys, Tab, and other editing keys. |
| Touch Action Bar | Copy / Cut / Paste bar that appears above selected text. |
| Touch Cursors | On-screen handles for moving the cursor and selection. |
| ⌘ / ⌥ keys | Ctrl (Command on Mac) and Alt (Option on Mac) on the Touch Keyboard. Turn them on in **Settings → Touch**. |
| Files menu | The **Files** tab in the side menu. |
| Tablet Mode | Desktop-style layout for large screens, in **Settings → Touch**. |

## <a name="keyboard-shortcuts"></a>Keyboard shortcuts

<a name="keyboard-shortcuts-overview"></a>

These work with a physical keyboard, or with the ⌘ and ⌥ keys on the Touch Keyboard. See all of them in **Settings → Editor → Keyboard Shortcuts**.

### <a name="keyboard-shortcuts-editor"></a>Editing

| Shortcut | Action |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | Undo / Redo |
| ⌘ D | Duplicate line |
| ⌘ / | Comment or uncomment line |
| ⌥ F | Format code |
| ⌘ F | Find |
| ⌘ G / ⌘ ⇧ G | Find next / previous (uses the selected text) |
| ⌘ L | Go to line |

### <a name="keyboard-shortcuts-quick-actions"></a>App

| Shortcut | Action |
| --- | --- |
| ⌘ O | Recent files |
| ⌘ M | Show or hide the menu |
| ⌘ ⇧ C | Git commit |
| ⌘ ⇧ P | Run project preview |
| ⌘ ⌥ P | Show or hide project preview |
| ⌘ P | Preview the current file (Markdown, SVG) |
| ⌘ ⇧ B | Open browser preview (remote projects) |
| ⌘ K | Command Palette (Supporter, Gold, or Lite) |

<a name="screen-reader-support"></a>For keyboard-only and screen reader use, see [Screen Reader Support](./screen-reader-support).

## <a name="touch-settings"></a>Touch settings

All of these are in **Settings → Touch**:

| Setting | What it does |
| --- | --- |
| <a name="touch-settings-extra"></a>Extra Keyboard | Coding symbols above the keyboard. |
| <a name="touch-settings-predictive"></a>Predictive Keyboard | Replaces the Extra Keyboard with one-tap symbols ranked by what you'll likely type next. On by default in Lite. Needs Supporter, Gold, or Lite. [More](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>Touch Keyboard | Arrow keys, Tab, and more. Keys can be customized. |
| Show ⌘ Key / Show ⌥ Key | Adds Ctrl and Alt to the Touch Keyboard for shortcuts and multiple cursors. |
| <a name="touch-settings-action-bar"></a>Touch Action Bar | Copy / Cut / Paste bar on selection. |
| <a name="touch-settings-cursors"></a>Touch Cursors | Selection handles. Only turn these off if you use a mouse or trackpad. |
| Tablet Mode | Desktop-style layout for large screens. |

## <a name="file-navigation"></a>Moving between files

<a name="file-navigation-overview"></a>

- **Files menu:** browse the project. Tap the locate icon to jump to the open file.
- **Breadcrumb:** browse from the current file's folder.
- **Recent files (⌘ O):** search files by name.
- **Search** and **Source Control** menus: open files from search results or Git changes.

### <a name="file-navigation-tabs"></a>File tabs

A newly opened file's tab is temporary until you edit it (**Settings → Appearance → File Tab Mode**: *Pin on Edit*). Choose *Always Pin* to keep every tab. Tabs can be sorted by name, extension, or path. To hide tabs, turn off **Settings → Appearance → Show File Tabs**.

## <a name="advanced-editing"></a>Editing tips

- **Select a word:** double-tap it.
- **Wrap a selection** in `()`, `[]`, `{}`, `''`, or `""`: select text, then type the opening character.
- **Indent a block:** select it and press Tab.
- <a name="multiple-cursors"></a>**Multiple cursors:** turn on the ⌥ key, hold ⌥ and ⌘, then tap where you want each cursor. Or use **Add Cursor Above** / **Add Cursor Below** in the Command Palette.

## <a name="zen-mode"></a>Zen Mode: more room on small screens

Turn these off to give the code more space:

1. **Settings → Editor → Line Numbers**
2. **Settings → Appearance → Show File Tabs** (use ⌘ O to switch files instead)
3. **Settings → Touch → Touch Action Bar** (use the Extra Keyboard or ⌘ C / ⌘ V instead)

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

See [Git Support](./git-support) for [tokens](./git-support#git-credentials), [pull requests](./git-support#pull-request-management), [merge conflicts](./git-support#merge-conflict-resolution), and [limitations](./git-support#git-limitations).
