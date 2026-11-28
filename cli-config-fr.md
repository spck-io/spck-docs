# <a name="cli-configuration"></a>Configuration de la CLI

<a name="configuration"></a>

Les réglages de chaque projet se trouvent dans `.spck-editor/config/spck-cli.config.json`. Ce dossier `config` est un lien vers `~/.spck-editor/projects/<project-id>/` : vos secrets restent ainsi hors de votre projet.

La plupart des options peuvent aussi être activées ou désactivées depuis le [tableau de bord](./cli#dashboard), sans modifier le fichier.

## <a name="default-config"></a>Configuration par défaut

```json
{
  "version": 1,
  "root": "/path/to/your/project",
  "name": "My Project",
  "terminal": {
    "enabled": true,
    "compactPrompt": true,
    "maxBufferedLines": 5000,
    "maxTerminals": 10
  },
  "security": {
    "userAuthenticationEnabled": false,
    "requirePin": false
  },
  "filesystem": {
    "maxFileSize": "10MB",
    "watchIgnorePatterns": [
      "**/.git/**",
      "**/.spck-editor/**",
      "**/node_modules/**",
      "**/*.log",
      "**/.DS_Store",
      "**/dist/**",
      "**/build/**"
    ]
  },
  "browserProxy": { "enabled": true },
  "acp": { "enabled": true }
}
```

Les options absentes du fichier prennent leur valeur par défaut.

## <a name="options"></a>Options

### <a name="terminal"></a>Terminal

| Option | Défaut | Description |
| --- | --- | --- |
| `terminal.enabled` | `true` | Autorise les terminaux. Touche : `t`. |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | Invite courte dans Bash, Zsh, Fish et PowerShell : `folder $`, ou `folder #` en root. Vos fichiers de configuration du shell ne sont pas modifiés. S’applique aux nouveaux terminaux. Touche : `p`. |
| `terminal.maxBufferedLines` | `5000` | Historique de défilement conservé par terminal. |
| `terminal.maxTerminals` | `10` | Nombre de terminaux ouverts en même temps. |

### <a name="files"></a>Fichiers

| Option | Défaut | Description |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | Taille maximale d’un fichier que l’éditeur peut lire ou écrire, par exemple `"50MB"`. |
| `filesystem.watchIgnorePatterns` | Dossiers de build et de dépendances | Chemins dont les modifications ne sont pas surveillées. Ajoutez-en pour réduire l’utilisation du CPU. |
| `filesystem.followLinksOutsideRoot` | `false` | Autorise les liens symboliques et les jonctions qui mènent hors du dossier racine. |

### <a name="features"></a>Fonctionnalités

| Option | Défaut | Description |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | Permet à l’éditeur de prévisualiser les serveurs qui tournent sur cet ordinateur. Touche : `b`. |
| <a name="acp-settings"></a>`acp.enabled` | `true` | Permet à l’éditeur d’exécuter un [agent IA](./cli-acp) local sur cet ordinateur. L’agent peut exécuter des commandes et modifier des fichiers. Touche : `a`. |
| `languageServer.enabled` | `true` | Serveurs de langage distants TypeScript et Python. Touche : `s`, ou `--no-language-server`. Redémarrez pour appliquer. |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | Autorise les connexions directes en [Voie rapide](./cli#fast-lane). Désactivez-la sur les réseaux qui bloquent le trafic pair-à-pair. Touche : `f`. Redémarrez pour appliquer. |

### <a name="security-options"></a>Sécurité

| Option | Défaut | Description |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | Demande un code PIN quand un éditeur se connecte. Touche : `i`. |
| `security.userAuthenticationEnabled` | `false` | Vérifie aussi le compte Spck de l’éditeur. Non pris en charge par Lite. Touche : `u`. Voir [plus bas](#user-authentication). |

## <a name="pin"></a>Code PIN de connexion

Appuyez sur `i` dans le tableau de bord, puis saisissez et confirmez un code PIN de 4 à 6 chiffres. Les éditeurs affichent alors un pavé numérique avant de pouvoir accéder aux fichiers, à Git, aux terminaux, à l’aperçu ou aux agents.

- Le code PIN n’est ni enregistré sur le téléphone ni inclus dans le QR code. La configuration n’en stocke qu’un hachage salé.
- Après cinq essais erronés, la saisie est bloquée pendant 60 secondes, sur tous les appareils.
- Il s’applique aux nouvelles connexions et aux reconnexions. Les éditeurs déjà connectés le restent.
- Appuyez de nouveau sur `i` pour le désactiver. Le réactiver demande un nouveau code PIN.

## <a name="security"></a>Sécurité

- **Chiffré :** le trafic du relais utilise TLS (WSS/HTTPS). La [Voie rapide](./cli#fast-lane) utilise le chiffrement de WebRTC (DTLS).
- **Signé :** chaque requête est signée avec un secret généré sur votre ordinateur. Ce secret n’est jamais envoyé sur Internet. Ne scannez pas le QR code avec des applications tierces.

**Bonnes pratiques :**

1. Gardez `.spck-editor/` dans `.gitignore`. La configuration initiale propose de l’ajouter.
2. Ne servez que le dossier nécessaire : `spck --root /path/to/project`, pas votre dossier personnel.
3. Désactivez ce que vous n’utilisez pas : `terminal`, `browserProxy` ou `acp`.
4. Sur une machine partagée, lancez `spck --logout` quand vous avez terminé.

## <a name="user-authentication"></a>Vérification de l’utilisateur

Les requêtes sont toujours signées. La vérification de l’utilisateur ajoute un second contrôle : l’éditeur doit prouver qu’il est connecté à votre compte Spck.

| | Désactivée (par défaut) | Activée |
| --- | --- | --- |
| Protection | Requêtes signées | Requêtes signées + vérification du compte |
| Première connexion | Rapide | 2 à 20 secondes plus lente |
| Spck Editor Lite | Fonctionne | **Ne peut pas se connecter** |
| Internet requis pour actualiser le jeton | Non | Oui |

Activez-la si la CLI tourne sur un serveur exposé à Internet et que vous n’utilisez pas Lite :

```json
{ "security": { "userAuthenticationEnabled": true } }
```

