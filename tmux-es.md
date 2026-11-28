# <a name="tmux"></a>Usar Tmux con Spck CLI

Tmux mantiene las sesiones de terminal en marcha aunque cierres la ventana o pierdas la conexión SSH. Úsalo para:

- [Compartir una sesión entre tu ordenador y tu teléfono](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile), como un agente de IA en ejecución.
- [Mantener la CLI en marcha en un servidor remoto](#use-case-2-persistent-cli-on-a-remote-server) después de que se corte SSH.

## <a name="installation"></a>Instalación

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

Tmux necesita Linux. Instala [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) desde PowerShell como administrador y luego instala tmux dentro:

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>Compartir una sesión entre el ordenador y el teléfono

1. En tu ordenador, inicia una sesión con nombre y ejecuta en ella tu herramienta:

   ```bash
   tmux new -s code
   claude
   ```

2. En tu teléfono, conecta Spck Editor a la CLI, abre un terminal y únete a la sesión:

   ```bash
   tmux attach -t code
   ```

Las dos pantallas muestran la misma sesión en directo, con el historial incluido. Ejecuta `tmux attach -t code` en tu ordenador para retomarla.

> Para chatear con Claude Code, Codex o Gemini CLI en lugar de mirar su terminal, usa [ACP](./cli-acp).

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>Mantener la CLI en marcha en un servidor

Por SSH, la CLI se detiene cuando termina la conexión. Iníciala dentro de tmux:

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

Pulsa **Ctrl+B** y luego **D** para desvincularte. Ya puedes cerrar SSH; la CLI sigue en marcha y Spck Editor puede seguir conectándose.

Para volver a ella más tarde:

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>Alternativa: ejecutarla como servicio de Linux

Para iniciar la CLI al arrancar y reiniciarla si se bloquea, ejecútala como servicio de systemd. La [Skill de Claude](./claude-skill) puede configurarlo por ti, o puedes hacerlo a mano:

1. Instala la CLI de forma global (`npm install -g spck`) y ejecuta `spck` una vez en la carpeta del proyecto para que inicie sesión y guarde tus ajustes.
2. Crea `/etc/systemd/system/spck-cli.service`. Usa tu nombre de usuario, la ruta de tu proyecto y la salida de `which spck`:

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

3. Inícialo y comprueba que está en marcha:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Comandos de tmux

| Comando | Acción |
| --- | --- |
| `tmux new -s name` | Inicia una sesión con nombre |
| `tmux attach -t name` | Se une a una sesión |
| `tmux ls` | Lista las sesiones |
| `tmux kill-session -t name` | Termina una sesión |
| Ctrl+B, D | Desvincularse (la sesión sigue en marcha) |
| Ctrl+B, C / N / P | Ventana nueva / siguiente / anterior |
| Ctrl+B, [ | Modo de desplazamiento (Q para salir) |
