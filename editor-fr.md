# <a name="getting-started"></a>Premiers pas

<a name="getting-started-overview"></a>

Spck Editor est un éditeur de code conçu pour les téléphones et les tablettes, avec Git, l’aperçu de projet et l’IA intégrés.

## <a name="versions"></a>Obtenir l’application

| Application | Plateformes | Description |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [Navigateur](https://spck.io/editor) | Gratuite, avec les abonnements facultatifs Supporter et Or |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | Achat unique qui débloque des outils premium d’édition et de Git |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | Ajoute un terminal avec Node.js et npm |

Pour intégrer l’éditeur à votre propre site web, consultez [Intégrer l’éditeur](./editor-embed). Pour comparer les formules et découvrir l’or et les crédits IA, consultez [Formules et Or](./plans).

## <a name="getting-started-terminology"></a>Termes utilisés dans cette documentation

| Terme | Signification |
| --- | --- |
| Clavier Supplémentaire | Rangée de symboles de code au-dessus du clavier du téléphone. Maintenez une touche enfoncée pour obtenir d’autres symboles. |
| Clavier Tactile | Rangée avec les touches fléchées, Tab et d’autres touches d’édition. |
| Barre Action | Barre Copier / Couper / Coller qui apparaît au-dessus du texte sélectionné. |
| Curseurs Tactiles | Poignées à l’écran pour déplacer le curseur et la sélection. |
| Touches ⌘ / ⌥ | Ctrl (Command sur Mac) et Alt (Option sur Mac) sur le Clavier Tactile. Activez-les dans **Préférences → Tactile**. |
| Menu Fichiers | L’onglet **Fichiers** du menu latéral. |
| Mode Tablette | Disposition de type ordinateur pour les grands écrans, dans **Préférences → Tactile**. |

## <a name="keyboard-shortcuts"></a>Raccourcis clavier

<a name="keyboard-shortcuts-overview"></a>

Ils fonctionnent avec un clavier physique, ou avec les touches ⌘ et ⌥ du Clavier Tactile. Retrouvez-les tous dans **Préférences → Éditeur → Raccourcis Clavier**.

### <a name="keyboard-shortcuts-editor"></a>Édition

| Raccourci | Action |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | Annuler / Rétablir |
| ⌘ D | Dupliquer la ligne |
| ⌘ / | Commenter ou décommenter la ligne |
| ⌥ F | Formater le code |
| ⌘ F | Rechercher |
| ⌘ G / ⌘ ⇧ G | Occurrence suivante / précédente (utilise le texte sélectionné) |
| ⌘ L | Aller à la ligne |

### <a name="keyboard-shortcuts-quick-actions"></a>Application

| Raccourci | Action |
| --- | --- |
| ⌘ O | Fichiers récents |
| ⌘ M | Afficher ou masquer le menu |
| ⌘ ⇧ C | Commit Git |
| ⌘ ⇧ P | Lancer l’aperçu du projet |
| ⌘ ⌥ P | Afficher ou masquer l’aperçu du projet |
| ⌘ P | Prévisualiser le fichier actuel (Markdown, SVG) |
| ⌘ ⇧ B | Ouvrir l’aperçu navigateur (projets distants) |
| ⌘ K | Palette de commandes (Supporter, Or ou Lite) |

<a name="screen-reader-support"></a>Pour une utilisation au clavier seul ou avec un lecteur d’écran, consultez [Prise en charge des lecteurs d’écran](./screen-reader-support).

## <a name="touch-settings"></a>Réglages tactiles

Tous ces réglages se trouvent dans **Préférences → Tactile** :

| Réglage | Effet |
| --- | --- |
| <a name="touch-settings-extra"></a>Clavier Supplémentaire | Symboles de code au-dessus du clavier. |
| <a name="touch-settings-predictive"></a>Clavier Prédictif | Remplace le Clavier Supplémentaire par des symboles accessibles d’un seul toucher, classés selon ce que vous allez probablement taper. Activé par défaut dans Lite. Nécessite Supporter, Or ou Lite. [En savoir plus](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>Clavier Tactile | Touches fléchées, Tab et plus encore. Les touches sont personnalisables. |
| Afficher la touche ⌘ / Afficher la touche ⌥ | Ajoute Ctrl et Alt au Clavier Tactile pour les raccourcis et les curseurs multiples. |
| <a name="touch-settings-action-bar"></a>Barre Action | Barre Copier / Couper / Coller sur la sélection. |
| <a name="touch-settings-cursors"></a>Curseurs Tactiles | Poignées de sélection. Ne les désactivez que si vous utilisez une souris ou un trackpad. |
| Mode Tablette | Disposition de type ordinateur pour les grands écrans. |

## <a name="file-navigation"></a>Passer d’un fichier à l’autre

<a name="file-navigation-overview"></a>

- **Menu Fichiers :** parcourez le projet. Touchez l’icône de localisation pour aller au fichier ouvert.
- **Fil d’Ariane :** parcourez les fichiers à partir du dossier du fichier actuel.
- **Fichiers récents (⌘ O) :** recherchez des fichiers par leur nom.
- Menus **Rechercher** et **Contrôle des Versions** : ouvrez des fichiers depuis les résultats de recherche ou les modifications Git.

### <a name="file-navigation-tabs"></a>Onglets de fichiers

L’onglet d’un fichier que vous venez d’ouvrir reste temporaire jusqu’à ce que vous le modifiiez (**Préférences → Apparence → Mode Onglets Fichier** : *Épinglé sur Modifier*). Choisissez *Toujours épingler* pour garder tous les onglets. Les onglets peuvent être triés par nom, extension ou chemin. Pour masquer les onglets, désactivez **Préférences → Apparence → Onglets Fichier**.

## <a name="advanced-editing"></a>Astuces d’édition

- **Sélectionner un mot :** touchez-le deux fois.
- **Entourer une sélection** de `()`, `[]`, `{}`, `''` ou `""` : sélectionnez le texte, puis tapez le caractère ouvrant.
- **Indenter un bloc :** sélectionnez-le et appuyez sur Tab.
- <a name="multiple-cursors"></a>**Curseurs multiples :** activez la touche ⌥, maintenez ⌥ et ⌘, puis touchez chaque endroit où vous voulez un curseur. Vous pouvez aussi utiliser **Add Cursor Above** / **Add Cursor Below** dans la palette de commandes.

## <a name="zen-mode"></a>Mode zen : plus de place sur les petits écrans

Désactivez ces options pour laisser plus d’espace au code :

1. **Préférences → Éditeur → Numéros de Ligne**
2. **Préférences → Apparence → Onglets Fichier** (utilisez plutôt ⌘ O pour changer de fichier)
3. **Préférences → Tactile → Barre Action** (utilisez plutôt le Clavier Supplémentaire ou ⌘ C / ⌘ V)

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

Consultez [Prise en charge de Git](./git-support) pour les [jetons](./git-support#git-credentials), les [pull requests](./git-support#pull-request-management), les [conflits de fusion](./git-support#merge-conflict-resolution) et les [limites](./git-support#git-limitations).
