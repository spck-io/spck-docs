# <a name="tmux"></a>Utiliser tmux avec Spck CLI

Tmux garde les sessions de terminal actives après la fermeture de la fenêtre ou la perte de votre connexion SSH. Utilisez-le pour :

- [Partager une session entre votre ordinateur et votre téléphone](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile), par exemple un agent IA en cours d’exécution.
- [Garder la CLI active sur un serveur distant](#use-case-2-persistent-cli-on-a-remote-server) après une déconnexion SSH.

## <a name="installation"></a>Installation

<div class="ptabs">
  <div class="ptabs-nav">
    <button type="button" class="ptabs-btn" data-tab="mac">macOS</button>
    <button type="button" class="ptabs-btn" data-tab="linux">Linux</button>
    <button type="button" class="ptabs-btn" data-tab="windows">Windows (WSL)</button>
  </div>
  <div class="ptabs-body">
    <div class="ptabs-pane" data-tab="mac">

```bash
brew install tmux
```

</div>
    <div class="ptabs-pane" data-tab="linux">

```bash
sudo apt-get install tmux   # Ubuntu / Debian
sudo dnf install tmux       # Fedora / RHEL
sudo pacman -S tmux         # Arch
```

</div>
    <div class="ptabs-pane" data-tab="windows">

Tmux nécessite Linux. Installez [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) depuis PowerShell en tant qu’administrateur, puis installez tmux à l’intérieur :

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>Partager une session entre ordinateur et téléphone

1. Sur votre ordinateur, démarrez une session nommée et lancez-y votre outil :

   ```bash
   tmux new -s code
   claude
   ```

2. Sur votre téléphone, connectez Spck Editor à la CLI, ouvrez un terminal et attachez-vous à la session :

   ```bash
   tmux attach -t code
   ```

Les deux écrans affichent la même session en direct, historique de défilement compris. Lancez `tmux attach -t code` sur votre ordinateur pour la reprendre.

> Pour discuter avec Claude Code, Codex ou Gemini CLI au lieu de regarder son terminal, utilisez [ACP](./cli-acp).

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>Garder la CLI active sur un serveur

En SSH, la CLI s’arrête quand la connexion se termine. Démarrez-la plutôt dans tmux :

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

Appuyez sur **Ctrl+B**, puis sur **D** pour vous détacher. Vous pouvez maintenant fermer SSH : la CLI continue de tourner et Spck Editor peut toujours s’y connecter.

Pour y revenir plus tard :

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>Alternative : l’exécuter comme service Linux

Pour démarrer la CLI au lancement du système et la relancer si elle plante, exécutez-la comme service systemd. La [skill Claude](./claude-skill) peut le configurer pour vous ; sinon, faites-le à la main :

1. Installez la CLI globalement (`npm install -g spck`), puis lancez `spck` une fois dans le dossier du projet pour qu’elle se connecte et enregistre vos réglages.
2. Créez `/etc/systemd/system/spck-cli.service`. Indiquez votre nom d’utilisateur, le chemin de votre projet et la sortie de `which spck` :

   ```ini
   [Unit]
   Description=Spck CLI
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=simple
   User=your-username
   WorkingDirectory=/path/to/your/project
   ExecStart=/usr/local/bin/spck
   Restart=on-failure
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

3. Démarrez le service, puis vérifiez qu’il tourne :

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Commandes tmux

| Commande | Action |
| --- | --- |
| `tmux new -s name` | Démarrer une session nommée |
| `tmux attach -t name` | S’attacher à une session |
| `tmux ls` | Lister les sessions |
| `tmux kill-session -t name` | Terminer une session |
| Ctrl+B, D | Se détacher (la session continue) |
| Ctrl+B, C / N / P | Nouvelle fenêtre / fenêtre suivante / précédente |
| Ctrl+B, [ | Mode défilement (Q pour quitter) |
