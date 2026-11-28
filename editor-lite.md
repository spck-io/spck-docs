# <a name="editor-lite"></a>Spck Editor Lite

<a name="overview"></a>

Spck Editor Lite is a separate app for [Android](https://play.google.com/store/apps/details?id=io.spck.lite) and [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286). One purchase unlocks premium editing and Git tools for good, with no account or subscription.

It includes everything in the free app, plus:

- [Predictive Keyboard](#predictive-keyboard): one-tap symbols ranked for where your cursor is
- [Custom Snippets](#custom-snippets): your own code templates in autocomplete
- **Command Palette** (⌘ K): find and run any editor action
- [Pull requests and commit diffs](#enhanced-git-integration)
- [Neon theme](#neon-theme) and the animated Flow background, only in Lite
- [iPhone Duo support](./iphone-duo) on iOS

## <a name="comparison"></a>Lite vs. the full app

| | Lite | Full app |
| --- | --- | --- |
| Price | One-time purchase | Free, or a monthly plan |
| Predictive Keyboard, Command Palette | ✓ | Supporter or Gold |
| Custom Snippets | ✓ | Gold |
| Pull requests and commit diffs | ✓ | Supporter, Gold, or Node |
| Neon theme, Flow background | ✓ | — |
| AI Chat | [Local agents](./cli-acp) only | Cloud AI with credits, and local agents |
| Labs (community projects) and Gold coins | — | ✓ |
| [Remote projects](#remote-projects) | Free 30 min/day, or unlimited with a plan on the CLI's account | Free 30 min/day, or unlimited with a plan |

See [Plans and Gold](./plans) for the full app's plans.

## <a name="remote-projects"></a>Remote projects

Lite can edit projects on your computer or a server through [Spck CLI](./cli-start). Lite has no sign-in, so limits come from the Spck account **the CLI is signed in to**. A free account gets 30 minutes a day. For unlimited time and Fast Lane, that account needs Supporter or Gold, bought in the full Spck Editor app. See [Plans: remote projects in Lite](./plans#remote-projects).

## <a name="predictive-keyboard"></a>Predictive Keyboard

Instead of pressing and holding keys on the Extra Keyboard, the Predictive Keyboard shows the symbols you're most likely to need right now, based on where the cursor is. It learns from how often each symbol appears in that position in real code.

Supported languages: JavaScript, TypeScript, Python, HTML, CSS, JSON, Java, C++, Go, Markdown, and plain text.

It's on by default in Lite. Turn it off in **Settings → Touch → Predictive Keyboard** to get the standard Extra Keyboard back. It only appears with the on-screen keyboard, not with a physical keyboard.

## <a name="custom-snippets"></a>Custom Snippets

Snippets are templates that show up in autocomplete when you type their name. Each one belongs to a language, so JavaScript snippets don't appear in Python files.

**Add one:**

1. Open **Settings → Editor → Custom Snippets**.
2. Pick the language and tap **+**.
3. Enter the **trigger** you'll type and the **body** to insert.

**Placeholders** let you jump through the snippet with Tab:

| Syntax | Meaning |
| --- | --- |
| `$1`, `$2`, … | Tab stops, in order |
| `${1:text}` | Tab stop with selected default text |
| `$0` | Where the cursor ends up |

For example, the trigger `forloop` with this body:

```
for (let ${1:i} = 0; ${1:i} < ${2:array}.length; ${1:i}++) {
  $0
}
```

You can export your snippets to a file and import them on another device. For ready-made packs for React, Vue, Django, and more, see [Custom Snippets](./custom-snippets).

## <a name="neon-theme"></a>Neon theme and Flow background

Neon is a dark theme with bright accents, and the default in Lite. Change it in **Settings → Appearance → Theme**. Set the animated Flow background in **Settings → Appearance → Background**.

## <a name="enhanced-git-integration"></a>Pull requests and commit diffs

Lite includes Enhanced Git for local projects:

- Create, review, merge, and close pull requests on GitHub, GitLab, Bitbucket Cloud, and Azure DevOps.
- See the files changed in any commit, and their diffs.

You still need a token from your Git provider. See [Git Support](./git-support#git-credentials) for setup. In Lite, **Generate with AI** drafts use a [local agent](./cli-acp) through Spck CLI.

## <a name="iphone-duo"></a>iPhone Duo

On iPhone Duo, Lite adapts to folding, rotation, and the keyboard, and adds an action bar. See [iPhone Duo Support](./iphone-duo).
