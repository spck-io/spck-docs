# <a name="screen-reader-support"></a>Prise en charge des lecteurs d’écran (expérimental)

La prise en charge des lecteurs d’écran est **expérimentale**. Elle couvre les principales tâches d’édition, et les résultats varient selon l’appareil, le système d’exploitation et le lecteur d’écran.

## <a name="screen-reader-activation"></a>L’activer

Activez le lecteur d’écran de votre appareil (TalkBack ou VoiceOver). Dans les applications Android et iOS, Spck le détecte et bascule le fichier ouvert dans un champ de texte accessible. Aucun réglage n’est à modifier dans Spck.

Dans ce mode, vous pouvez lire, sélectionner et modifier du texte comme d’habitude. L’enregistrement automatique, l’annulation et le rétablissement fonctionnent toujours, et les fichiers en lecture seule le restent. Désactivez le lecteur d’écran pour retrouver l’éditeur normal.

## <a name="screen-reader-navigation"></a>Ce qui fonctionne

- Les boutons, les onglets, les onglets de fichiers, la recherche et les actions Git ont des libellés dans la langue de votre application.
- Les lignes de fichiers et de projets peuvent être ouvertes avec le lecteur d’écran ou un clavier. Les dossiers indiquent s’ils sont développés.
- Les lettres d’état Git sont lues avec les noms de fichiers : vous n’avez pas besoin des couleurs.
- Les réglages annoncent leurs libellés et leurs états. Les formulaires annoncent les erreurs.
- Les boîtes de dialogue gardent le focus à l’intérieur tant qu’elles sont ouvertes, et le rendent à leur fermeture.

**Avec un clavier physique :** **Tab** passe d’un contrôle à l’autre, **Entrée** ou **Espace** active, **Échap** ferme les menus, et **←** / **→** réduisent et développent les dossiers.

## <a name="screen-reader-limitations"></a>Limites

- Le champ de texte accessible ne s’active que dans les applications Android et iOS. Le navigateur et l’éditeur intégré ne basculent pas automatiquement.
- Les fonctionnalités d’édition avancées et certains autres écrans peuvent mal fonctionner avec certains lecteurs d’écran.

## <a name="screen-reader-feedback"></a>Envoyer vos commentaires

Si un contrôle n’a pas de libellé, si le focus se perd, ou si la lecture ou l’édition ne fonctionne pas, écrivez à [support@spck.io](mailto:support@spck.io). Indiquez la version de l’application, l’appareil, la version du système, le lecteur d’écran et les étapes pour reproduire le problème.
