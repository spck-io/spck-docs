# <a name="git-support"></a>Prise en charge de Git

Spck intègre Git pour les projets locaux sur Android, sur iOS et dans le navigateur, ainsi que pour les projets distants via [Spck CLI](./cli-start).

| Fonctionnalité | Gratuit | Git avancé |
| --- | :---: | :---: |
| Clone, commit, push, pull, branches, historique | ✓ | ✓ |
| [Résoudre les conflits de fusion](#merge-conflict-resolution) | ✓ | ✓ |
| [Pull requests](#pull-request-management) : création, examen, fusion, fermeture | — | ✓ |
| [Diffs de commits](#enhanced-git-integration) : fichiers modifiés par n’importe quel commit | — | ✓ |

<a name="enhanced-git-integration"></a>**Git avancé** est inclus avec Lite, ainsi qu’avec Supporter, Or ou Node. Consultez [Formules](./plans#feature-access).

## <a name="git-credentials"></a>Ajouter le jeton de votre fournisseur

Il vous faut un jeton d’accès personnel pour pousser et pour utiliser les pull requests. Créez-en un avec le lien ci-dessous, puis collez-le dans **Menu Git → Identifiants**.

| Fournisseur | Créer un jeton | Autorisations à lui donner |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">Créer un jeton</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">Guide</a> | Choisissez le dépôt. Le lien présélectionne **Contents** et **Pull requests** (lecture et écriture) ainsi que **Metadata** (lecture). |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">Créer un jeton</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">Guide</a> | Le lien présélectionne `api`. |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">Créer un jeton</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">Guide</a> | Choisissez **Create API token with scopes → Bitbucket**, puis sélectionnez `read:repository:bitbucket`, `write:repository:bitbucket`, `read:pullrequest:bitbucket` et `write:pullrequest:bitbucket`. Connectez-vous avec l’adresse e-mail de votre compte Atlassian. |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">Guide</a> | Dans **User settings → Personal access tokens → New Token**, choisissez l’organisation et sélectionnez **Code (Read & write)**. |

## <a name="pull-request-management"></a>Pull requests

Fonctionne avec GitHub.com, GitLab.com (merge requests), Bitbucket Cloud et Azure DevOps. Nécessite [Git avancé](#enhanced-git-integration).

**En créer une :**

1. Faites un commit de votre travail sur une branche. Récupérez (fetch) la branche cible.
2. Ouvrez **Menu Git → Créer une pull request**, puis choisissez le dépôt distant, les identifiants et la branche cible. Si la branche n’a pas encore été poussée, touchez **Pousser (Push)**.
3. Rédigez un titre et une description, ou touchez **Générer avec l’IA** pour les rédiger à partir de vos commits.
4. Touchez **Créer une pull request**.

**Examiner et fusionner :**

1. Ouvrez **Menu Branches → Demandes de fusion**, puis choisissez le dépôt distant et les identifiants.
2. Sélectionnez une demande pour voir ses détails. Touchez un fichier modifié pour afficher son diff.
3. Touchez **Fusionner** ou **Fermer la demande**. Les règles de votre fournisseur s’appliquent toujours : revues obligatoires, vérifications et protection des branches. Les brouillons et les demandes en conflit ne peuvent pas être fusionnés ici.

Touchez **Actualiser** pour recharger. Pour les revues et les vérifications, suivez le lien vers le fournisseur.

Si une action échoue faute d’autorisations, mettez à jour votre jeton (voir [plus haut](#git-credentials)) et réessayez. Votre brouillon est conservé.

> **Générer avec l’IA** utilise vos [crédits IA](./plans#ai), ou de l’or si vous n’avez plus de crédits. Dans Lite, il utilise un [agent local](./cli-acp).

## <a name="commit-diffs"></a>Diffs de commits

Ouvrez **Git → Historique** et sélectionnez un commit (ou appuyez longuement dessus et choisissez **Afficher le Livraison**). Vous voyez ses fichiers ajoutés, modifiés et supprimés. Touchez un fichier pour le comparer au parent du commit. Vos fichiers de travail ne sont pas modifiés. Les fichiers binaires ne peuvent pas être affichés sous forme de diff.

## <a name="merge-conflict-resolution"></a>Résoudre les conflits de fusion

1. Ouvrez un fichier en conflit depuis la liste des modifications Git.
2. Pour chaque conflit, à côté de **Accepter**, touchez **Actuelle**, **Entrante** ou **Les deux**, ou modifiez le fichier à la main.
3. Quand il ne reste plus aucun marqueur de conflit, touchez **Marquer comme résolu** pour indexer le fichier.
4. Faites le commit de la fusion.

Sur les écrans tactiles, appuyez longuement sur les fichiers et les entrées Git pour plus d’actions.

## <a name="git-limitations"></a>Limites

<a name="git-limitations-overview"></a>

| Emplacement du projet | Moteur Git | Limites |
| --- | --- | --- |
| Application Android ou iOS (y compris Lite et NodeJS) | libgit2 natif | Le projet doit se trouver dans le stockage de l’appareil. Les très gros dépôts peuvent épuiser la mémoire ou le disque. |
| Navigateur ou éditeur intégré | [isomorphic-git](https://isomorphic-git.org/) | Limité par la mémoire et le stockage du navigateur. Le clonage des gros dépôts peut échouer. |
| Projet distant (Spck CLI) | Git installé sur cet ordinateur | Aucune limite propre à Spck. Utilise le Git, le disque et les réglages de cet ordinateur. |

- <a name="git-limitations-memory"></a>**« Native Git requires a device folder » :** le projet se trouve dans le stockage interne de l’application. Déplacez-le dans le stockage de l’appareil.
- **Gros dépôts :** faites un clone superficiel (shallow clone), ou passez par Spck CLI.
- <a name="git-limitations-symlinks"></a>**Liens symboliques :** les projets locaux stockent les liens symboliques sous une forme émulée, que certains outils de build ne comprennent pas. Utilisez un projet distant si vous avez besoin de vrais liens symboliques.
- **Les pull requests** passent directement par l’API de votre fournisseur, avec votre jeton enregistré.

## <a name="git-limitations-cli"></a>Utiliser Spck CLI pour les gros dépôts

Pour les gros dépôts, les vrais liens symboliques ou les commandes Git que l’éditeur ne propose pas, ouvrez le projet via [Spck CLI](./cli-start). Git s’exécute alors sur cet ordinateur, avec sa mémoire, son disque et ses outils, et vous l’utilisez toujours depuis votre téléphone. Un compte Spck gratuit a droit à 30 minutes par jour ; consultez [Formules](./plans#feature-access).

<a name="git-related-guides"></a>
