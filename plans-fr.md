# <a name="plans"></a>Formules et Or

Spck Editor est gratuit. Les abonnements ajoutent des fonctionnalités, des crédits IA et de l’or chaque jour. Vous les achetez dans l’application Spck Editor pour iOS ou Android ; ils se renouvellent chaque mois et se résilient dans votre boutique d’applications. Consultez [spck.io/pricing](https://spck.io/pricing) pour les prix.

> **« Or » a deux sens.** **Or** est la formule d’abonnement la plus complète. L’**or** est aussi la monnaie de Spck dans l’application (des pièces), dont chaque compte dispose. Cette page couvre les deux.

## <a name="feature-access"></a>Ce que comprend chaque formule

Chaque formule comprend tout ce qu’offre celle qui se trouve à sa gauche.

| | Gratuit | Supporter | Or |
| --- | :---: | :---: | :---: |
| Édition, autocomplétion, Git, recherche, projets illimités | ✓ | ✓ | ✓ |
| [Pull requests et diffs de commits](./git-support#enhanced-git-integration) | — | ✓ | ✓ |
| [Clavier prédictif](./editor-lite#predictive-keyboard) et palette de commandes | — | ✓ | ✓ |
| [Snippets personnalisés](./custom-snippets) | — | — | ✓ |
| [Crédits IA](#ai) chaque mois | — | 500 | 1 250 |
| [Pièces d’or](#gold) chaque jour | — | +15 | +40 |
| Temps avec [Spck CLI](./cli-start) | 30 min/jour | Illimité | Illimité |
| CLI connectées en même temps | 1 | 2 | 5 |
| [Voie rapide](./cli#fast-lane) | — | ✓ | ✓ |

Votre formule est liée à votre compte Spck : elle fonctionne donc sur tous les appareils où vous vous connectez.

### <a name="other-apps"></a>Lite et Spck for NodeJS

Ce sont des applications distinctes :

- **[Spck Editor Lite](./editor-lite)** (achat unique) : pull requests, diffs de commits, clavier prédictif, palette de commandes et snippets personnalisés, ainsi que le thème Neon et le fond Flow. Aucun compte ni abonnement n’est nécessaire pour les projets locaux. Lite n’a ni crédits IA ni or ; son chat IA fonctionne uniquement avec des [agents locaux](./cli-acp).
- **Spck for NodeJS** (Android, mensuel ou à vie) : un terminal avec Node.js et npm, ainsi que les pull requests et les diffs de commits. L’abonnement Node donne aussi un temps de CLI illimité, avec 1 CLI à la fois.

### <a name="remote-projects"></a>Projets distants dans Lite

Lite peut ouvrir des projets sur votre ordinateur ou sur un serveur via [Spck CLI](./cli-start). Lite ne propose pas de connexion à un compte : les limites viennent donc du compte Spck **auquel la CLI est connectée** :

- **Compte gratuit :** 30 minutes par jour, 1 CLI à la fois.
- **Supporter ou Or** (acheté dans l’application complète Spck Editor) : temps illimité, davantage de CLI et Voie rapide.

Les projets locaux et Git dans Lite restent inclus dans l’achat unique.

## <a name="ai"></a>Crédits IA

Les fonctionnalités d’IA dans le cloud (chat IA, Créer avec l’IA, brouillons de PR) utilisent des crédits. Il en existe deux sortes :

| | Crédits mensuels | Crédits supplémentaires |
| --- | --- | --- |
| Comment les obtenir | Supporter : 500, Or : 1 250 chaque mois | Achetez-les avec des [pièces d’or](#gold) : 1 pièce d’or = 1 crédit |
| Crédits non utilisés | Remis à votre quota à chaque renouvellement ; ils ne sont pas reportés | N’expirent jamais |
| Sans abonnement | Inutilisables | Toujours utilisables |

Le panneau du compte affiche les deux soldes et la date de réinitialisation des crédits mensuels. Les [agents locaux](./cli-acp) (Claude Code, Codex, Gemini CLI) n’utilisent pas de crédits ; c’est votre fournisseur d’IA qui les facture.

## <a name="gold"></a>Pièces d’or

L’or est la monnaie de Spck dans l’application. Vous avez un seul solde, lié à votre compte et identique sur tous vos appareils. Il s’affiche dans le panneau du compte.

### <a name="earn-gold"></a>Gagner de l’or

| Comment | Montant |
| --- | --- |
| Créer un compte | 30 pièces d’or |
| Abonnement Supporter | +15 pièces d’or par jour (environ 450 par mois) |
| Abonnement Or | +40 pièces d’or par jour (environ 1 200 par mois) |
| Pourboires laissés en commentaire sur vos labs | La moitié de chaque pourboire. Réclamez-la sur la page de votre lab en acceptant ses commentaires. |
| Clones payants de vos labs | 1 pièce d’or par clone, quand vous activez **Exiger de l’or pour cloner** |

L’or quotidien est ajouté quand vous ouvrez Spck Editor pendant votre abonnement. Les jours manqués sont ajoutés la fois suivante, jusqu’à 30 jours en arrière.

L’or ne s’achète pas avec de l’argent.

### <a name="spend-gold"></a>Dépenser de l’or

| Pour | Coût |
| --- | --- |
| Un commentaire avec pourboire sur le lab de quelqu’un d’autre | 2, 10, 30, 50 ou 100 (au choix) |
| Promouvoir un lab | 25 (1 jour), 60 (3 jours) ou 120 (7 jours) |
| Publier une copie d’un autre lab, ou un projet importé | 40 |
| Cloner un lab qui exige de l’or | 2 |
| Changer votre nom d’utilisateur | 50 |
| Crédits IA supplémentaires | 1 par crédit |
| Créer avec l’IA ou un brouillon de PR, quand vous n’avez plus de crédits | Facturé par requête, selon le modèle. Remboursé si la requête échoue. |

La moitié de chaque pourboire et de chaque frais de clonage revient à l’auteur ; l’autre moitié est retirée pour limiter le spam.

## <a name="subscription-ends"></a>À la fin d’un abonnement

| | Ce qui se passe |
| --- | --- |
| **Pièces d’or** | **Vous gardez votre solde** et pouvez toujours le dépenser. L’or quotidien s’arrête. |
| Crédits IA supplémentaires | Conservés, et toujours utilisables. |
| Crédits IA mensuels | Ne fonctionnent plus. |
| Fonctionnalités de la formule | Désactivées : pull requests et diffs de commits, clavier prédictif, palette de commandes, ajout ou modification de snippets personnalisés, et Voie rapide. |
| Snippets personnalisés | Les snippets enregistrés restent sur votre appareil et apparaissent toujours dans l’autocomplétion. |
| Spck CLI | Retour aux limites gratuites : 30 minutes par jour, 1 CLI à la fois. |
| Projets et fichiers | Non concernés. |

Ouvrez Spck Editor avant la fin de votre abonnement pour récupérer l’or quotidien manqué. Si vous vous abonnez de nouveau plus tard, l’or quotidien reprend à partir de ce jour ; les jours sans abonnement ne sont pas versés.

Supprimer votre compte Spck supprime votre or.

## <a name="faq"></a>FAQ

**Mon or est-il conservé après la fin de mon abonnement ?** Oui. Les pièces d’or n’expirent jamais, et vous pouvez les dépenser sans abonnement. Seul l’or quotidien s’arrête.

**Les crédits IA mensuels sont-ils reportés ?** Non. Ils reviennent chaque mois au quota de votre formule. Pour garder des crédits, convertissez de l’or en crédits supplémentaires, qui n’expirent jamais.

**Mon or fonctionne-t-il sur tous mes appareils ?** Oui. Il est enregistré avec votre compte. Connectez-vous avec le même compte.

**Puis-je acheter de l’or ?** Non. Vous l’obtenez avec un abonnement, ou grâce aux pourboires et aux clones de vos labs.

**L’achat de Lite inclut-il un abonnement ?** Non. Lite est un achat unique. Les projets distants utilisent la formule du compte auquel la CLI est connectée : les comptes gratuits ont droit à 30 minutes par jour. Voir [plus haut](#remote-projects).
