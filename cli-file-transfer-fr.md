# <a name="cli-file-transfer"></a>Transfert de fichiers entre mobile et ordinateur

<a name="overview"></a><a name="how-it-works"></a>

Quand [Spck CLI](./cli-start) tourne, le dossier de votre ordinateur apparaît dans Spck Editor à côté des projets de votre téléphone. Copiez et collez des fichiers ou des dossiers entiers entre les deux, dans un sens comme dans l’autre. Ni câble, ni AirDrop, ni stockage dans le cloud.

Les dossiers sont copiés avec tout leur contenu.

## <a name="desktop-to-mobile"></a>Ordinateur → téléphone

1. Sur votre ordinateur, démarrez la CLI dans le dossier à copier : `spck --root ~/projects`
2. Connectez-y Spck Editor.
3. Dans le projet distant, appuyez longuement sur un fichier ou un dossier et touchez **Copier**.
4. Ouvrez un projet sur votre téléphone (ou créez-en un), appuyez longuement sur le dossier de destination et touchez **Coller**.

## <a name="mobile-to-desktop"></a>Téléphone → ordinateur

1. Sur votre ordinateur, démarrez la CLI dans le dossier de destination : `spck --root ~/Desktop/from-phone`
2. Connectez-y Spck Editor.
3. Dans un projet de votre téléphone, appuyez longuement sur un fichier ou un dossier et touchez **Copier**.
4. Ouvrez le projet distant, appuyez longuement sur le dossier de destination et touchez **Coller**.

<a name="transferring-projects"></a>Pour copier un projet entier, copiez son dossier racine.

## <a name="tips"></a>Conseils

- **Gros fichiers :** par défaut, la CLI accepte les fichiers jusqu’à 10 Mo. Augmentez cette limite avec `filesystem.maxFileSize`, par exemple `"200MB"`. Consultez [Configuration](./cli-config#options).
- **Vitesse :** les fichiers sont copiés un par un, donc beaucoup de petits fichiers prennent plus de temps que quelques gros. Quelques centaines de fichiers sources prennent généralement quelques secondes sur un Wi-Fi domestique.
- **Plusieurs dossiers :** la CLI sert un seul dossier. Lancez une deuxième CLI avec un autre `--root` pour disposer des deux en même temps.
- **Sécurité :** les transferts sont chiffrés et signés, comme tout le trafic de la CLI. Consultez [Sécurité](./cli-config#security).
