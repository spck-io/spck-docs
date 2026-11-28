# <a name="cli-advanced-usage"></a>Utilisation avancée de la CLI

<a name="cli-commands"></a>Pour toutes les commandes et les touches du tableau de bord, consultez la [Référence CLI](./cli#commands).

## <a name="advanced-usage"></a>Plusieurs projets

Lancez une CLI par projet, chacune dans son propre terminal. Chacune garde sa propre configuration et sa propre connexion, et occupe l’un des [emplacements de CLI](./cli#connection-limits) de votre formule.

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

Les deux apparaissent dans le panneau **Projets** de Spck Editor. C’est aussi ainsi que vous pouvez [copier des fichiers d’un dossier à l’autre](./cli-file-transfer).

## <a name="custom-config"></a>Fichiers de configuration personnalisés

Gardez des configurations distinctes pour différents usages et choisissez-en une avec `-c` :

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

Par exemple, sur un serveur exposé à Internet, vous pouvez désactiver les terminaux et activer la [vérification de l’utilisateur](./cli-config#user-authentication) :

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>Réduire l’utilisation du CPU

Si la CLI consomme beaucoup de CPU, c’est généralement qu’elle surveille trop de fichiers. Ajoutez les dossiers générés à `watchIgnorePatterns` :

```json
{
  "filesystem": {
    "watchIgnorePatterns": [
      "**/.git/**", "**/.spck-editor/**", "**/node_modules/**",
      "**/dist/**", "**/build/**", "**/.next/**", "**/coverage/**", "**/.cache/**"
    ]
  }
}
```

Vous pouvez aussi réduire `terminal.maxTerminals`.

## <a name="mobile-prompt"></a>Invite de shell courte

Les invites longues passent à la ligne sur un écran de téléphone. La CLI utilise déjà une [invite compacte](./cli-config#compact-prompt) (`folder $`) dans Bash, Zsh, Fish et PowerShell. Pour les autres shells, ou pour une invite de votre choix, définissez-la vous-même :

| Shell | Ajoutez | Appliquez avec |
| --- | --- | --- |
| Bash (`~/.bashrc`) | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh (`~/.zshrc`) | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell (`$PROFILE`) | `function prompt { "$ " }` | `. $PROFILE` |
| Invite de commandes | `PROMPT $$` | Session actuelle uniquement. Pour la conserver, ajoutez une variable d’environnement `PROMPT` avec la valeur `$$`. |

Si vous définissez votre propre invite, désactivez l’invite intégrée avec `p` dans le tableau de bord.

## <a name="ai-coding-agents"></a>Agents IA et longues sessions

- [Agents IA de code (ACP)](./cli-acp) : lancez Claude Code, Codex ou Gemini CLI depuis le chat IA de Spck Editor.
- [Utiliser tmux](./tmux) : gardez la CLI et les agents actifs après la déconnexion.
- [Skill Claude : service Linux](./claude-skill) : démarrez la CLI automatiquement au lancement du système.
