# <a name="getting-started"></a>Premiers pas avec Spck CLI

<a name="overview"></a>

Spck CLI relie Spck Editor, sur votre téléphone ou votre tablette, à un dossier de votre ordinateur ou de votre serveur. Vous modifiez les vrais fichiers et utilisez Git, des terminaux, l’aperçu des serveurs locaux et des agents IA locaux depuis votre téléphone. Le trafic passe par un relais chiffré, ou directement par la [Voie rapide](./cli#fast-lane) avec Supporter et Or.

![Modification d’un projet distant dans Spck Editor](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[Voir la vidéo de présentation](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>Prérequis

| Prérequis | Détails |
| --- | --- |
| Node.js | 22.22.2+, 24.15.0+ ou 26.0.0+ |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) ou [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Compte Spck | Les comptes gratuits ont droit à 30 minutes par jour. Supporter et Or sont illimités. Lite utilise la formule du compte auquel la CLI est connectée ([détails](./plans#remote-projects)). |
| Git 2.20+ (facultatif) | Pour Git dans les projets distants |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (facultatif) | Accélère nettement la recherche dans le projet |

## <a name="installation"></a>Installation

Lancez-la sans l’installer :

```bash
npx spck@latest
```

Ou installez-la globalement, puis lancez `spck` :

```bash
npm install -g spck
```

Mettez à jour une installation globale avec `npm install -g spck@latest`.

## <a name="first-time-setup"></a>Premier lancement

Lancez `spck` dans le dossier de votre projet. L’assistant de configuration :

1. **Vous connecte.** Appuyez sur Entrée pour ouvrir le navigateur et vous connecter à votre compte Spck. Si le navigateur ne peut pas joindre cet ordinateur, scannez le QR code de connexion ou ouvrez le lien affiché sur un autre appareil.
2. **Définit le projet.** Choisissez le dossier racine auquel l’éditeur peut accéder (par défaut : le dossier actuel) et un nom d’affichage.
3. **Protège les secrets.** Si le dossier contient un `.gitignore`, l’assistant propose d’y ajouter `.spck-editor/`. Choisissez **Y** : ce dossier pointe vers vos secrets de connexion.

Votre connexion est enregistrée dans `~/.spck-editor/.credentials.json`. Lancez `spck --setup` pour modifier ces réglages plus tard.

## <a name="connecting"></a>Se connecter depuis Spck Editor

1. Dans Spck Editor, ouvrez **Projets → Se connecter à la CLI**.
2. Touchez l’icône QR et scannez le code affiché dans le terminal. Vous pouvez aussi le scanner avec l’application Appareil photo de votre téléphone.
3. Si la CLI demande un [code PIN](./cli-config#connection-pin), saisissez-le.

Impossible de scanner ? Dans la même boîte de dialogue, saisissez l’**ID Client** et le **Secret** affichés dans le terminal, puis touchez **Se connecter**.

Le QR code s’affiche jusqu’à ce qu’un éditeur se connecte pour la première fois. Ensuite, `spck` ouvre le [tableau de bord](./cli#dashboard) ; appuyez sur `c` pour afficher de nouveau le code. Si le code ne tient pas, agrandissez le terminal.

## <a name="next-steps"></a>Étapes suivantes

- [Référence CLI](./cli) : commandes, touches du tableau de bord, relais, Voie rapide, limites, dépannage
- [Configuration](./cli-config) : réglages du terminal, des fichiers, de la sécurité et du code PIN
- [Agents IA de code (ACP)](./cli-acp) : pilotez Claude Code, Codex ou Gemini CLI depuis votre téléphone
- [Transfert de fichiers](./cli-file-transfer) : copiez des fichiers entre téléphone et ordinateur
- [Utiliser tmux](./tmux) : gardez vos sessions actives après la déconnexion
