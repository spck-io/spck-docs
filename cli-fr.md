# <a name="cli-reference"></a>Référence CLI

<a name="key-features"></a>

Vous découvrez la CLI ? Commencez par [Premiers pas](./cli-start).

## <a name="commands"></a>Commandes

<a name="cli-commands"></a>

| Commande | Effet |
| --- | --- |
| `spck` | Démarre la CLI dans le dossier actuel |
| `spck --setup` | Relance l’assistant de configuration |
| `spck --account` | Affiche l’adresse e-mail et l’abonnement de votre compte |
| `spck --logout` | Vous déconnecte et efface les identifiants et les réglages de connexion enregistrés |
| `spck -r <dir>`, `--root <dir>` | Sert un autre dossier pour cette exécution |
| `spck -c <file>`, `--config <file>` | Utilise un autre [fichier de configuration](./cli-config) |
| `spck -s <host>`, `--server <host>` | Utilise un [serveur relais](#relay-server) précis |
| `spck --no-language-server` | Désactive les serveurs de langage distants TypeScript et Python |
| `spck --locale <code>` | Définit la langue de la CLI, par exemple `en`, `ja` ou `zh-Hans` |
| `spck -h`, `spck -v` | Affiche l’aide ou la version |

## <a name="dashboard"></a>Tableau de bord

Dans un terminal interactif, `spck` ouvre un tableau de bord plein écran. Il affiche les éditeurs connectés, le ping, le type de connexion (Relais ou Fast Lane) et les réglages. Lancé depuis un pipe ou un service, il affiche plutôt des journaux en texte brut.

| Vue | Touches |
| --- | --- |
| Principale | `l` journaux · `c` QR code · `r` relais · `m` terminaux · `w` empêcher la veille de l’ordinateur · `q` `q` quitter |
| Réglages (vue principale) | `t` terminal · `b` aperçu navigateur · `a` agents IA · `s` serveur de langage · `u` vérification de l’utilisateur · `f` Voie rapide · `p` invite compacte · `i` exiger un code PIN |
| Journaux | `↑` `↓` ou `j` `k` défiler · `PgUp` `PgDn` page par page · `←` `→` défilement horizontal · `g` `G` début / fin · `Esc` retour |
| Terminaux | `↑` `↓` ou `j` `k` sélectionner · `x` `x` fermer · `Esc` retour |
| Relais | `↑` `↓` sélectionner · `Enter` changer · `Esc` retour |

`Ctrl+L` redessine l’écran. `Ctrl+C` quitte ; appuyez de nouveau pour quitter immédiatement.

## <a name="relay-server"></a>Serveurs relais

La CLI et l’éditeur se retrouvent via un serveur relais. Au premier lancement, la CLI choisit le plus rapide et le mémorise.

| Relais | Hôte |
| --- | --- |
| Relay US | `cli-na-1.spck.io` |
| Relay EU | `cli-eu-1.spck.io` |
| Relay Asia | `cli-ea-1.spck.io` |

**Vous ne choisissez pas de relais dans l’éditeur.** Le QR code contient le relais de la CLI. Quand vous saisissez l’ID client à la main, l’éditeur commence par le relais le plus proche, qui le redirige vers celui de la CLI.

Pour changer de relais, appuyez sur `r` dans le tableau de bord pour voir le ping de chacun, ou démarrez avec `spck -s <host>`. Votre choix est enregistré. Les anciens hôtes `cli-sa-1` et `cli-sas-1` fonctionnent toujours et pointent vers Relay US et Relay Asia.

## <a name="fast-lane"></a>Voie rapide (Fast Lane)

La Voie rapide relie l’éditeur **directement** à la CLI via WebRTC, au lieu de faire passer chaque message par le relais. Elle est en moyenne environ 2 fois plus rapide : les fichiers, la recherche, Git et les terminaux réagissent plus vite. Le relais sert toujours à établir la connexion.

**Prérequis :** un abonnement Supporter ou Or sur le compte auquel la CLI est connectée, Spck CLI 0.7.0+ et la prise en charge de WebRTC sur les deux appareils.

**L’activer ou la désactiver :**

- **Éditeur :** utilisez l’interrupteur **⚡ Voie rapide** dans **Se connecter à la CLI**, ou en modifiant une connexion. Il est activé par défaut pour les nouvelles connexions avec Supporter et Or, et désactivé par défaut dans Lite.
- **CLI :** appuyez sur `f` dans le tableau de bord, ou définissez [`fastLane.enabled`](./cli-config#fast-lane-settings). Redémarrez la CLI pour appliquer le changement.

Le panneau Fichiers indique le type de connexion utilisé, par exemple `Fast Lane · 24 ms` ou `Relay · 80 ms`.

**Si la Voie rapide ne parvient pas à se connecter**, l’éditeur repasse par le relais et vous en indique la raison. Causes fréquentes : une CLI obsolète (`npm i -g spck`), la Voie rapide désactivée dans la CLI, l’absence de WebRTC d’un côté, ou un réseau qui bloque le trafic pair-à-pair.

**Sécurité :** WebRTC chiffre le trafic (DTLS), et la preuve de connexion de la CLI est liée à cette session précise. Les requêtes restent signées, comme sur le relais.

## <a name="connection-limits"></a>Formules et limites

| Formule | CLI simultanées | Temps quotidien | Voie rapide |
| --- | :---: | :---: | :---: |
| Gratuit | 1 | 30 minutes | — |
| Supporter | 2 | Illimité | ✓ |
| Or | 5 | Illimité | ✓ |

- La limite quotidienne gratuite se réinitialise à 00:00 UTC.
- Chaque CLI en cours d’exécution occupe un emplacement. Un seul éditeur à la fois peut se connecter à une CLI.
- Les limites suivent le compte auquel la **CLI** est connectée, y compris quand vous vous connectez depuis Lite. Consultez [Formules](./plans#remote-projects).
- Lancez `spck --account` pour voir votre formule.

## <a name="troubleshooting"></a>Dépannage

<a name="daily-workflow"></a>

| Problème | Solution |
| --- | --- |
| L’éditeur ne trouve pas la CLI | Vérifiez que les deux utilisent le **même relais**. Essayez ensuite `spck --logout`, puis `spck`. Vérifiez que votre pare-feu autorise le trafic WebSocket sur le port 443. |
| « Fast Lane unavailable … using relay » | Vous êtes toujours connecté via le relais. Consultez [Voie rapide](#fast-lane) pour les causes possibles. |
| Le QR code ne se scanne pas | Scannez-le depuis **Se connecter à la CLI** dans Spck Editor, ou agrandissez le terminal. Évitez les applications QR tierces : le code contient votre secret. |
| Dossier racine introuvable | Lancez `spck --setup`, ou `spck --root /correct/path`. |
| Les réglages semblent corrompus | Lancez `spck --logout`, puis `spck --setup`. |
| Git ne fonctionne pas | Installez Git 2.20+ et vérifiez avec `git --version`. |
| La recherche est lente | Installez ripgrep (`brew install ripgrep`, `sudo apt-get install ripgrep` ou `choco install ripgrep`). La CLI le trouve automatiquement. |
| Permission refusée | Lancez la CLI avec l’utilisateur propriétaire des fichiers. N’utilisez pas `sudo`. |
| « Maximum of X CLI connections reached » | Fermez une autre CLI en cours d’exécution, ou passez à une formule supérieure. Consultez les [limites](#connection-limits). |
| « Daily free tier limit … reached » | Attendez la réinitialisation de 00:00 UTC, ou passez à Supporter ou Or. |

<a name="support"></a>Toujours bloqué ? Écrivez à [support@spck.io](mailto:support@spck.io) ou utilisez **Signaler un problème** dans les préférences de Spck Editor.
