# <a name="claude-skill"></a>Skill Claude : exécuter Spck CLI comme service Linux

Cette [skill Claude Code](https://docs.claude.com/en/docs/claude-code/skills) configure Spck CLI comme service `systemd`, pour que la CLI démarre au lancement du système et redémarre si elle plante. Demandez à Claude Code d’« exécuter spck comme service » : il vérifie votre système, écrit le fichier d’unité avec vos vrais chemins, l’installe et confirme qu’il fonctionne.

Elle fait le même travail que la [configuration manuelle](./tmux#linux-service), avec en plus les vérifications faciles à oublier à la main.

## <a name="download"></a><a name="installation"></a>Installation

Installez la skill **sur la machine Linux qui exécutera `spck`**. Pour un serveur distant, lancez Claude Code sur ce serveur via SSH.

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

Vous pouvez aussi télécharger <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> et l’enregistrer dans ce dossier. Lancez ensuite Claude Code et exécutez `/skills` pour vérifier que `spck-cli-service` figure dans la liste. Si ce n’est pas le cas, redémarrez Claude Code.

Avant d’utiliser la skill, lancez `spck` une fois en mode interactif pour que la CLI se connecte à votre compte.

## <a name="usage"></a>Utilisation

Formulez votre demande en langage courant, par exemple :

- « Installe spck comme service systemd »
- « Fais démarrer Spck CLI au lancement du système »
- « Mon spck-cli.service redémarre sans arrêt, peux-tu le déboguer ? »

Claude Code demande votre accord avant chaque commande. Relisez-les, en particulier les commandes `sudo` qui écrivent dans `/etc/systemd/system/`.

## <a name="what-the-skill-does"></a>Ce qu’elle vérifie

<a name="why-a-skill-instead-of-copy-paste"></a>

- La machine tourne sous Linux avec `systemd`.
- `ExecStart` utilise le chemin absolu de `spck`. Le `PATH` d’un shell de connexion n’est pas disponible pour systemd.
- Node n’est pas installé via `nvm`, dont les chemins changent à chaque mise à jour de Node et cassent le service.
- Vous vous êtes connecté (`~/.spck-editor/.credentials.json` existe). Sans cela, le service s’arrête sans rien signaler.
- L’utilisateur du service est propriétaire du dossier du projet. Sinon, la CLI échoue avec `EACCES` et redémarre en boucle.
- Les services utilisateur sur les serveurs sans interface graphique ont `loginctl enable-linger`, pour tourner sans session ouverte.

Elle choisit ensuite un **service utilisateur** (`~/.config/systemd/user/spck-cli.service`, sans `sudo`) ou un **service système** (`/etc/systemd/system/spck-cli.service`), l’active et consulte les journaux pour confirmer que la CLI a bien joint le relais. Si le service tombe en panne plus tard, la skill aide Claude Code à le diagnostiquer au lieu de simplement réécrire le fichier.

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>Désinstallation

```bash
# User service
systemctl --user disable --now spck-cli
rm ~/.config/systemd/user/spck-cli.service
systemctl --user daemon-reload

# System service
sudo systemctl disable --now spck-cli
sudo rm /etc/systemd/system/spck-cli.service
sudo systemctl daemon-reload

# The skill itself
rm -rf ~/.claude/skills/spck-cli-service
```
