# <a name="editor-lite"></a>Spck Editor Lite

<a name="overview"></a>

Spck Editor Lite est une application distincte pour [Android](https://play.google.com/store/apps/details?id=io.spck.lite) et [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286). Un seul achat débloque définitivement des outils premium d’édition et de Git, sans compte ni abonnement.

Elle comprend tout ce qu’offre l’application gratuite, plus :

- [Clavier prédictif](#predictive-keyboard) : des symboles accessibles d’un seul toucher, classés selon la position du curseur
- [Snippets personnalisés](#custom-snippets) : vos propres modèles de code dans l’autocomplétion
- **Palette de commandes** (⌘ K) : trouvez et lancez n’importe quelle action de l’éditeur
- [Pull requests et diffs de commits](#enhanced-git-integration)
- [Thème Neon](#neon-theme) et fond animé Flow, uniquement dans Lite
- [Prise en charge de l’iPhone Duo](./iphone-duo) sur iOS

## <a name="comparison"></a>Lite ou l’application complète

| | Lite | Application complète |
| --- | --- | --- |
| Prix | Achat unique | Gratuite, ou formule mensuelle |
| Clavier prédictif, palette de commandes | ✓ | Supporter ou Or |
| Snippets personnalisés | ✓ | Or |
| Pull requests et diffs de commits | ✓ | Supporter, Or ou Node |
| Thème Neon, fond Flow | ✓ | — |
| Chat IA | [Agents locaux](./cli-acp) uniquement | IA dans le cloud avec crédits, et agents locaux |
| Labs (projets de la communauté) et pièces d’or | — | ✓ |
| [Projets distants](#remote-projects) | 30 min/jour gratuites, ou illimité avec une formule sur le compte de la CLI | 30 min/jour gratuites, ou illimité avec une formule |

Consultez [Formules et Or](./plans) pour les formules de l’application complète.

## <a name="remote-projects"></a>Projets distants

Lite peut modifier des projets sur votre ordinateur ou sur un serveur via [Spck CLI](./cli-start). Lite ne propose pas de connexion à un compte : les limites viennent donc du compte Spck **auquel la CLI est connectée**. Un compte gratuit a droit à 30 minutes par jour. Pour un temps illimité et la Voie rapide, ce compte doit avoir Supporter ou Or, achetés dans l’application complète Spck Editor. Consultez [Formules : projets distants dans Lite](./plans#remote-projects).

## <a name="predictive-keyboard"></a>Clavier prédictif

Au lieu de maintenir des touches enfoncées sur le Clavier Supplémentaire, le clavier prédictif affiche les symboles dont vous aurez le plus probablement besoin à cet instant, selon la position du curseur. Il s’appuie sur la fréquence à laquelle chaque symbole apparaît à cette position dans du code réel.

Langages pris en charge : JavaScript, TypeScript, Python, HTML, CSS, JSON, Java, C++, Go, Markdown et texte brut.

Il est activé par défaut dans Lite. Désactivez-le dans **Préférences → Tactile → Clavier Prédictif** pour retrouver le Clavier Supplémentaire standard. Il n’apparaît qu’avec le clavier à l’écran, pas avec un clavier physique.

## <a name="custom-snippets"></a>Snippets personnalisés

Les snippets sont des modèles qui apparaissent dans l’autocomplétion quand vous tapez leur nom. Chacun appartient à un langage : les snippets JavaScript n’apparaissent donc pas dans les fichiers Python.

**En ajouter un :**

1. Ouvrez **Préférences → Éditeur → Snippets Personnalisées**.
2. Choisissez le langage et touchez **+**.
3. Saisissez le **déclencheur** que vous taperez et le **corps** à insérer.

Les **espaces réservés** vous permettent de parcourir le snippet avec Tab :

| Syntaxe | Signification |
| --- | --- |
| `$1`, `$2`, … | Arrêts de tabulation, dans l’ordre |
| `${1:text}` | Arrêt de tabulation avec un texte par défaut sélectionné |
| `$0` | Position finale du curseur |

Par exemple, le déclencheur `forloop` avec ce corps :

```
for (let ${1:i} = 0; ${1:i} < ${2:array}.length; ${1:i}++) {
  $0
}
```

Vous pouvez exporter vos snippets dans un fichier et les importer sur un autre appareil. Pour des packs prêts à l’emploi pour React, Vue, Django et d’autres, consultez [Snippets personnalisés](./custom-snippets).

## <a name="neon-theme"></a>Thème Neon et fond Flow

Neon est un thème sombre aux accents vifs, et le thème par défaut dans Lite. Changez-le dans **Préférences → Apparence → Thème**. Choisissez le fond animé Flow dans **Préférences → Apparence → Fond**.

## <a name="enhanced-git-integration"></a>Pull requests et diffs de commits

Lite inclut Git avancé pour les projets locaux :

- Créez, examinez, fusionnez et fermez des pull requests sur GitHub, GitLab, Bitbucket Cloud et Azure DevOps.
- Consultez les fichiers modifiés par n’importe quel commit, et leurs diffs.

Il vous faut toujours un jeton de votre fournisseur Git. Consultez [Prise en charge de Git](./git-support#git-credentials) pour la configuration. Dans Lite, les brouillons **Générer avec l’IA** utilisent un [agent local](./cli-acp) via Spck CLI.

## <a name="iphone-duo"></a>iPhone Duo

Sur iPhone Duo, Lite s’adapte au pliage, à la rotation et au clavier, et ajoute une barre d’actions. Consultez [Prise en charge de l’iPhone Duo](./iphone-duo).
