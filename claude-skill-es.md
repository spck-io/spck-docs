# <a name="claude-skill"></a>Skill de Claude: ejecutar Spck CLI como servicio de Linux

Esta [skill de Claude Code](https://docs.claude.com/en/docs/claude-code/skills) configura Spck CLI como un servicio de `systemd`, para que se inicie al arrancar y se reinicie si se bloquea. Pide a Claude Code que «ejecute spck como servicio» y comprobará tu sistema, escribirá el archivo de unidad con tus rutas reales, lo instalará y confirmará que está en marcha.

Hace lo mismo que la [configuración manual](./tmux#linux-service), más las comprobaciones que es fácil pasar por alto a mano.

## <a name="download"></a><a name="installation"></a>Instalación

Instala la skill **en la máquina Linux que va a ejecutar `spck`**. Para un servidor remoto, ejecuta Claude Code en ese servidor por SSH.

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

O descarga <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> y guárdalo en esa carpeta. Después inicia Claude Code y ejecuta `/skills` para comprobar que aparece `spck-cli-service`. Si no aparece, reinicia Claude Code.

Antes de usar la skill, ejecuta `spck` una vez de forma interactiva para que inicie sesión.

## <a name="usage"></a>Uso

Pídelo con tus propias palabras, por ejemplo:

- «Instala spck como servicio de systemd»
- «Haz que Spck CLI se inicie al arrancar»
- «Mi spck-cli.service se reinicia una y otra vez, ¿puedes depurarlo?»

Claude Code pregunta antes de cada comando. Revísalos, sobre todo los comandos `sudo` que escriben en `/etc/systemd/system/`.

## <a name="what-the-skill-does"></a>Qué comprueba

<a name="why-a-skill-instead-of-copy-paste"></a>

- La máquina usa Linux con `systemd`.
- `ExecStart` usa la ruta absoluta de `spck`. El `PATH` de una shell de inicio de sesión no está disponible para systemd.
- Node no está instalado con `nvm`, cuyas rutas cambian con cada actualización de Node y rompen el servicio.
- Has iniciado sesión (existe `~/.spck-editor/.credentials.json`). Sin ese archivo, el servicio termina sin avisar.
- El usuario del servicio es el propietario de la carpeta del proyecto. Si no, la CLI falla con `EACCES` y se reinicia en bucle.
- Los servicios de usuario en servidores sin pantalla tienen `loginctl enable-linger`, para que se ejecuten sin una sesión iniciada.

Después elige un **servicio de usuario** (`~/.config/systemd/user/spck-cli.service`, sin `sudo`) o un **servicio del sistema** (`/etc/systemd/system/spck-cli.service`), lo activa y revisa los registros para confirmar que la CLI llegó al relay. Si más adelante el servicio falla, la skill ayuda a Claude Code a diagnosticarlo en lugar de limitarse a reescribir el archivo.

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>Desinstalación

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
