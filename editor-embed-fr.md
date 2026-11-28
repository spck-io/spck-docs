# Intégrer l’éditeur

Placez Spck Editor dans un iframe pour créer des exemples modifiables, des tutoriels ou des outils de code. Le wrapper `SpckEditor` communique avec l’iframe par `postMessage` : votre page n’a donc pas besoin d’accéder à son DOM.

- Sources et types TypeScript : [spckio/spck-embed](https://github.com/spckio/spck-embed). Utilisez le wrapper actuel avec l’éditeur actuel ; les anciennes versions comme `spck-embed@0.2.0` ont des bugs d’événements et de promesses.
- L’éditeur intégré n’active pas automatiquement le [mode lecteur d’écran](./screen-reader-support#screen-reader-limitations).

## <a name="quick-start"></a>Démarrage rapide

Cette page crée un éditeur, définit son texte et affiche chaque modification. Servez-la depuis un serveur web (pas en `file://`).

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Spck Editor example</title>
</head>
<body>
  <iframe
    id="editor"
    title="JavaScript editor"
    src="https://embed.spck.io/?theme=dracula"
    style="width:100%;height:420px;border:0"
  ></iframe>
  <p id="status">Connecting…</p>
  <pre id="output"></pre>

  <script src="https://embed.spck.io/embed/spck-embed.min.js"></script>
  <script>
    const editor = new SpckEditor('#editor');
    const output = document.getElementById('output');
    const status = document.getElementById('status');

    editor.on({
      textChange: (text) => { output.textContent = text; }
    });

    async function initialize() {
      await editor.connect();
      await editor.send({
        editor: {
          mode: 'javascript',
          text: 'console.log("Hello from Spck!");',
          fontSize: '14px',
          tabSize: 2,
          gutter: true
        }
      });
      output.textContent = await editor.getText();
      status.textContent = 'Ready';
    }

    initialize().catch((error) => {
      status.textContent = error.message || String(error);
    });
  </script>
</body>
</html>
```

- Enregistrez les gestionnaires avec `on()` avant `connect()` pour capter les événements de démarrage.
- Attendez la fin de `connect()` (avec await) avant les autres appels, et celle de `send()` quand l’étape suivante en dépend. Les deux renvoient des promesses ; les callbacks ne sont pas pris en charge.

## <a name="loading-the-wrapper"></a>Charger le wrapper

**HTML simple :** chargez le script hébergé comme ci-dessus. Il définit une variable globale `SpckEditor`.

**Bundlers :** installez le wrapper depuis une copie locale de son dépôt :

```sh
git clone https://github.com/spckio/spck-embed.git
npm install ./spck-embed
```

Utilisez ensuite son export nommé dans du code exécuté dans le navigateur :

```javascript
import { SpckEditor } from 'spck-embed';

const editor = new SpckEditor('#editor');
await editor.connect();
```

CommonJS fonctionne aussi : `const { SpckEditor } = require('spck-embed')`. Passez un sélecteur vers un iframe existant, ou l’élément iframe lui-même.

## <a name="iframe-url-options"></a>Options de l’URL de l’iframe

| Paramètre | Comportement |
| --- | --- |
| `files` | Affiche le menu des fichiers s’il est présent, sauf si sa valeur est `0`. Masqué s’il est omis. |
| `preview` | Active les contrôles d’exécution et d’aperçu s’il est présent, sauf si sa valeur est `0`. Masqués s’il est omis. |
| `touch` | Active le mode tactile uniquement si sa valeur est `1`. |
| `theme` | Sélectionne le thème initial. |
| `project` | Définit le nom du projet initial ; `main` par défaut. |
| `config_url` | Charge une configuration initiale depuis une URL JSON. Voir [Configuration initiale](#initial-configuration). |

Les thèmes pris en charge dans l’URL sont `chrome`, `xcode`, `ayu-light`, `dracula`, `monokai`, `ayu-mirage`, `one-light`, `one-dark` et `github-dark`.

```html
<iframe
  id="editor"
  title="Web project editor"
  src="https://embed.spck.io/?files=1&amp;preview=1&amp;touch=1&amp;theme=one-dark"
  style="width:100%;height:600px;border:0"
></iframe>
```

Utilisez `files=0&preview=0` pour masquer explicitement les deux fonctionnalités. Les options d’URL sont lues au chargement de l’iframe ; configurez le texte et l’apparence de l’éditeur avec `send()` après la connexion.

## <a name="connection-and-custom-origins"></a>Connexion et origines personnalisées

`new SpckEditor(iframeOrSelector, origin?)` utilise par défaut l’origine de l’éditeur `https://embed.spck.io`. Si vous hébergez l’éditeur vous-même, passez l’origine de l’iframe, avec son schéma et son port, sans chemin d’URL :

```javascript
const iframe = document.getElementById('editor');
iframe.src = 'http://localhost:8123/?files=1';
const editor = new SpckEditor(iframe, 'http://localhost:8123');

const { tries } = await editor.connect({ maxTries: 40, interval: 250 });
console.log(`Connected after ${tries} attempt(s)`);
```

L’iframe doit servir une build intégrable de l’éditeur. Le second argument du constructeur identifie l’origine de **l’éditeur** ; le stockage des projets est cloisonné séparément selon l’origine de **la page parente**.

`connect()` fait par défaut 20 tentatives, espacées de 500 millisecondes. Sa promesse se résout avec `{ tries }` une fois l’éditeur initialisé et la configuration initiale appliquée. Elle est rejetée si les tentatives de connexion ou l’initialisation échouent. Si vous changez la page de l’iframe ou le remplacez, créez un wrapper pour le nouvel iframe et reconnectez-vous.

## <a name="projects-and-files"></a>Projets et fichiers

Toutes les propriétés de `send()` sont facultatives. Sa promesse se résout avec `{ success: true }` une fois les opérations demandées terminées, ou est rejetée avec une `Error` si le traitement échoue. Un même message peut créer un projet, écrire des fichiers, ouvrir des onglets et configurer l’éditeur.

| Propriété | Type | Signification |
| --- | --- | --- |
| `project` | `string` | Crée ou ouvre ce projet. Si `appendFiles` est omis ou vaut `false`, remplace ses fichiers existants. |
| `appendFiles` | `boolean` | Avec un projet nommé, `true` conserve les fichiers existants et n’écrit ou n’écrase que les chemins fournis. |
| `files` | `{ path, text?, url? }[]` | Écrit des fichiers dans le projet actuel ou nommé, en créant les dossiers parents si nécessaire. |
| `open` | `string` ou `string[]` | Ouvre un fichier relatif au projet, ou définit la liste des onglets et active le premier fichier du tableau. Un tableau vide laisse les onglets inchangés. |
| `clearProjects` | `boolean` ou `string[]` | `true` efface les projets de cette origine parente ; un tableau ne supprime que les projets nommés. |
| `editor` | `object` | Met à jour le buffer actif de l’éditeur et ses réglages. Voir [Réglages de l’éditeur](#editor-settings). |

### <a name="create-a-web-project"></a>Créer un projet web

Avec `files=1&preview=1` dans l’URL de l’iframe, cet exemple fournit une page d’entrée HTML, du CSS et du JavaScript. Utilisez le bouton d’exécution de l’éditeur pour prévisualiser le projet.

```javascript
await editor.send({
  project: 'web-demo',
  files: [
    {
      path: 'index.html',
      text: '<!doctype html><html><head><link rel="stylesheet" href="style.css"></head><body><h1 id="greeting"></h1><script src="index.js"></script></body></html>'
    },
    { path: 'style.css', text: 'body { font-family: sans-serif; padding: 2rem; }' },
    { path: 'index.js', text: 'document.getElementById("greeting").textContent = "Hello!";' }
  ],
  open: ['index.html', 'index.js', 'style.css']
});
```

La chaîne HTML ci-dessus doit se trouver dans un module JavaScript ou un fichier de script externe. Si vous la placez dans un élément HTML `<script>`, échappez la balise fermante qu’elle contient en `<\/script>` pour que le navigateur ne termine pas trop tôt le script qui l’englobe.

### <a name="update-files-without-replacing-the-project"></a>Mettre à jour des fichiers sans remplacer le projet

```javascript
await editor.send({
  project: 'web-demo',
  appendFiles: true,
  files: [{ path: 'src/helpers.js', text: 'export const double = n => n * 2;' }],
  open: 'src/helpers.js'
});

// Open another existing file without writing files or replacing the project.
await editor.send({ open: 'index.js' });
```

Quand `project` est omis, les écritures de fichiers utilisent le projet actif sans le remplacer. S’il n’y a pas de projet actif pour cette origine parente, l’éditeur crée `main` pour les requêtes d’écriture et d’ouverture de fichiers. Fournir un nom de projet sans fichiers et sans `appendFiles: true` remplace quand même ce projet : utilisez donc `appendFiles: true` pour rouvrir un projet que vous voulez conserver.

### <a name="load-a-file-from-a-url"></a>Charger un fichier depuis une URL

```javascript
await editor.send({
  project: 'remote-example',
  files: [{ path: 'example.js', url: 'https://example.com/examples/example.js' }],
  open: 'example.js'
});
```

C’est l’iframe de l’éditeur qui récupère l’URL. Si elle est sur une autre origine, la réponse doit autoriser l’accès depuis l’origine de l’éditeur via CORS. Si `url` et `text` sont tous deux fournis, le contenu récupéré l’emporte.

### <a name="storage-and-paths"></a>Stockage et chemins

Les projets sont stockés dans le système de fichiers du navigateur de l’éditeur, sous une racine propre à chaque origine parente, schéma et port compris. Des origines différentes n’écrasent pas leurs projets homonymes respectifs. Les intégrations sur une même origine parente partagent ce stockage : utilisez donc des noms de projet distincts pour des exemples indépendants. Les réglages de stockage du navigateur déterminent si les données persistent d’une visite à l’autre.

`files[].path` et `open` sont des entrées relatives au projet, comme `src/index.js`. Les chemins absolus, les schémas d’URL, les barres obliques inverses et les segments de chemin `..` sont refusés. Les événements et `get('currentFile')` renvoient en revanche des chemins internes complets. Traitez ces chemins comme des identifiants ; convertissez-les en chemins relatifs au projet avant de les renvoyer comme entrées.

L’implémentation mise à jour utilise de nouvelles racines par origine. Les projets créés par d’anciennes builds dans la racine partagée ne sont pas migrés automatiquement.

### <a name="clear-projects"></a>Effacer des projets

```javascript
// Delete only these projects for the current parent origin.
await editor.send({ clearProjects: ['web-demo', 'remote-example'] });

// Clear every project for this parent origin.
await editor.send({ clearProjects: true });
```

Ces opérations suppriment les fichiers de projet stockés. Aucune des deux formes ne supprime les projets d’une autre origine parente.

## <a name="editor-settings"></a>Réglages de l’éditeur

```javascript
await editor.send({
  editor: {
    mode: 'javascript',
    text: 'const answer = 42;\nconsole.log(answer);',
    fontSize: '16px',
    tabSize: 2,
    gutter: false,
    theme: 'dracula',
    position: { row: 1, column: 0 }
  }
});
```

| Réglage | Type | Signification |
| --- | --- | --- |
| `mode` | `string` | Mode de langage Ace, comme `javascript`, `typescript`, `html`, `css`, `json` ou `markdown`. |
| `text` | `string` | Remplace le buffer actif ; `''` le vide. N’écrit pas de fichier de projet et n’émet pas `textChange`. Utilisez `files` pour écrire le contenu des fichiers stockés. |
| `fontSize` | `string` | Taille de police, comme `14px`. |
| `tabSize` | `number` | Taille d’indentation positive, comme `2` ou `4`. |
| `gutter` | `boolean` | Affiche ou masque les numéros de ligne ; `false` est pris en charge. |
| `theme` | `string` | Change le thème de l’éditeur. |
| `position` | `{ row, column }` | Déplace le curseur et fait défiler jusqu’à cette ligne. Les deux coordonnées commencent à zéro. |

Les réglages s’appliquent après la création et l’ouverture des fichiers. Si un message contient à la fois `open` et `editor.text`, le remplacement du texte s’applique au buffer nouvellement ouvert. Lisez-le explicitement avec `getText()` si votre interface hôte a besoin du résultat d’une mise à jour du texte par programme.

## <a name="read-editor-state"></a>Lire l’état de l’éditeur

| Méthode | Valeur résolue |
| --- | --- |
| `getText()` | Texte du buffer actif. |
| `getMode()` | Nom du mode de langage. |
| `getTheme()` | Nom du thème. |
| `getTabSize()` | Taille de tabulation (nombre). |
| `getPosition()` | `{ row, column }`, en coordonnées commençant à zéro. |
| `get('currentFile')` | Chemin interne complet du fichier actif, ou aucun chemin pour une session vide. |

```javascript
const [text, position, path] = await Promise.all([
  editor.getText(),
  editor.getPosition(),
  editor.get('currentFile')
]);
console.log({ text, position, path });
```

Le `get()` générique accepte aussi `text`, `mode`, `theme`, `tabSize` et `position`. Les noms de propriété non pris en charge sont rejetés avec une erreur.

## <a name="subscribe-to-events"></a>S’abonner aux événements

Ne passez à `on()` que les gestionnaires dont vous avez besoin. Chaque nouveau gestionnaire remplace le précédent pour le même événement ; les gestionnaires des autres événements restent enregistrés.

| Événement | Arguments du callback |
| --- | --- |
| `textChange` | `(text, path)` ; le buffer actif complet et son chemin interne complet, ou `null` pour une session vide. |
| `positionChange` | `({ row, column })`. |
| `selectionChange` | `({ selectedText, selectionRanges })` ; chaque plage a des positions `start` et `end`. |
| `fileOpen` | `(path)` ; une chaîne contenant le chemin interne complet, et non un objet fichier. |
| `projectOpen` | `(project)` ; un objet projet avec une propriété `dir`, et non une chaîne contenant le nom du projet. |
| `projectClose` | Aucun argument. |
| `focus` | Aucun argument. |
| `blur` | Aucun argument. |

Cet exemple convertit un événement de fichier en chemin relatif et affiche le texte sélectionné. Enregistrez-le avant `connect()` pour capter aussi les événements de démarrage.

```javascript
let projectDir = '';

editor.on({
  projectOpen: (project) => { projectDir = project.dir; },
  projectClose: () => { projectDir = ''; },
  fileOpen: (path) => {
    const prefix = projectDir + '/';
    const relativePath = projectDir && path.startsWith(prefix)
      ? path.slice(prefix.length)
      : path;
    console.log('Opened:', relativePath);
  },
  positionChange: ({ row, column }) => {
    console.log(`Line ${row + 1}, column ${column + 1}`);
  },
  selectionChange: ({ selectedText, selectionRanges }) => {
    console.log('Selection:', selectedText, selectionRanges);
  }
});
```

`textChange` signale les modifications interactives, pas la confirmation de l’enregistrement d’un fichier. Un gestionnaire s’exécute de façon synchrone sur l’hôte à l’arrivée de son message ; appliquez un debounce aux traitements coûteux côté hôte, comme l’envoi des modifications à votre serveur.

## <a name="initial-configuration"></a>Configuration initiale

Utilisez `config_url` pour charger automatiquement un message JSON au démarrage de l’iframe, au lieu d’envoyer le projet initial depuis le JavaScript de votre page hôte. Un simple iframe suffit, sans le wrapper ni appel à `connect()`. Le JSON accepte les mêmes propriétés que `send()` :

```json
{
  "project": "configured-demo",
  "appendFiles": true,
  "files": [
    { "path": "index.js", "text": "console.log('Configured demo');" }
  ],
  "open": "index.js",
  "editor": { "fontSize": "14px", "tabSize": 2 }
}
```

Construisez l’URL de l’iframe avec `URLSearchParams` pour que l’URL de configuration soit correctement encodée :

```javascript
const url = new URL('https://embed.spck.io/');
url.searchParams.set('files', '1');
url.searchParams.set('config_url', 'https://example.com/embed-config.json');

const iframe = document.getElementById('editor');
iframe.src = url.href;
const editor = new SpckEditor(iframe);
await editor.connect();
```

L’URL JSON doit être lisible par l’iframe de l’éditeur, y compris toute autorisation CORS requise. Son `project` l’emporte sur le paramètre de requête `project` de l’iframe. Si aucun des deux ne fournit de nom, le projet initial est `main`. La configuration initiale conserve par défaut les fichiers existants (`appendFiles: true`) ; définissez explicitement `appendFiles: false` pour partir d’un projet vierge au chargement. À l’inverse, un `send({ project: ... })` ultérieur remplace le projet par défaut.

## <a name="troubleshooting"></a>Dépannage

- **La connexion échoue :** vérifiez que l’iframe a chargé une build d’intégration, que l’origine passée au constructeur correspond exactement à la sienne et que le navigateur prend en charge `MessageChannel`. Autorisez davantage de tentatives si le chargement dépasse la durée de reconnexion par défaut.
- **Un `send()` attendu ne se termine jamais ou des arguments d’événement manquent :** utilisez ensemble l’iframe et le wrapper mis à jour. Les anciennes builds n’accusent pas réception des requêtes de configuration et envoient des données d’événement incompatibles.
- **Des fichiers disparaissent après l’ouverture d’un projet :** ajoutez `appendFiles: true` quand vous envoyez le nom d’un projet existant.
- **L’ouverture d’un fichier échoue :** utilisez son chemin relatif au projet, dossiers compris, et attendez d’abord la fin de la requête qui le crée.
- **Les fichiers distants ou la configuration ne se chargent pas :** vérifiez l’URL et les autorisations CORS depuis l’origine de l’iframe, et pas seulement depuis votre page hôte.
- **Définir le texte ne met pas à jour l’aperçu de la page hôte :** `editor.text` est silencieux ; mettez à jour votre interface hôte à partir de `await editor.getText()` une fois la promesse de `send()` résolue.
