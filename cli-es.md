# <a name="cli-reference"></a>Referencia CLI

<a name="key-features"></a>

¿Es la primera vez que usas la CLI? Empieza por [Primeros pasos](./cli-start).

## <a name="commands"></a>Comandos

<a name="cli-commands"></a>

| Comando | Qué hace |
| --- | --- |
| `spck` | Inicia la CLI en la carpeta actual |
| `spck --setup` | Vuelve a ejecutar el asistente de configuración |
| `spck --account` | Muestra el correo y la suscripción de tu cuenta |
| `spck --logout` | Cierra la sesión y borra las credenciales y los ajustes de conexión guardados |
| `spck -r <dir>`, `--root <dir>` | Sirve otra carpeta en esta ejecución |
| `spck -c <file>`, `--config <file>` | Usa otro [archivo de configuración](./cli-config) |
| `spck -s <host>`, `--server <host>` | Usa un [servidor relay](#relay-server) concreto |
| `spck --no-language-server` | Desactiva los servidores de lenguaje remotos de TypeScript y Python |
| `spck --locale <code>` | Establece el idioma de la CLI, como `en`, `ja` o `zh-Hans` |
| `spck -h`, `spck -v` | Muestra la ayuda o la versión |

## <a name="dashboard"></a>Panel

En un terminal interactivo, `spck` abre un panel a pantalla completa. Muestra los editores conectados, el ping, el tipo de conexión (Relay o Fast Lane) y los ajustes. Cuando se ejecuta desde una tubería o como servicio, imprime registros de texto sin más.

| Vista | Teclas |
| --- | --- |
| Principal | `l` registros · `c` código QR · `r` relays · `m` terminales · `w` mantener el ordenador despierto · `q` `q` salir |
| Ajustes (vista principal) | `t` terminal · `b` vista previa del navegador · `a` agentes de IA · `s` servidor de lenguaje · `u` verificación de usuario · `f` Fast Lane · `p` prompt compacto · `i` exigir PIN |
| Registros | `↑` `↓` o `j` `k` desplazarse · `PgUp` `PgDn` página · `←` `→` desplazamiento horizontal · `g` `G` principio / final · `Esc` volver |
| Terminales | `↑` `↓` o `j` `k` seleccionar · `x` `x` cerrar · `Esc` volver |
| Relays | `↑` `↓` seleccionar · `Enter` cambiar · `Esc` volver |

`Ctrl+L` vuelve a dibujar la pantalla. `Ctrl+C` sale; púlsalo otra vez para salir de inmediato.

## <a name="relay-server"></a>Servidores relay

La CLI y el editor se encuentran a través de un servidor relay. En la primera ejecución, la CLI elige el más rápido y lo recuerda.

| Relay | Host |
| --- | --- |
| Relay US | `cli-na-1.spck.io` |
| Relay EU | `cli-eu-1.spck.io` |
| Relay Asia | `cli-ea-1.spck.io` |

**En el editor no se elige ningún relay.** El código QR lleva el relay de la CLI. Si introduces el ID de Cliente a mano, el editor empieza por el relay más cercano, que lo redirige al de la CLI.

Para cambiarlo, pulsa `r` en el panel para ver el ping de cada relay, o inicia con `spck -s <host>`. Tu elección se guarda. Los hosts antiguos `cli-sa-1` y `cli-sas-1` siguen funcionando y apuntan a Relay US y Relay Asia.

## <a name="fast-lane"></a>Carril rápido (Fast Lane)

El Carril rápido conecta el editor **directamente** con la CLI mediante WebRTC, en lugar de pasar cada mensaje por el relay. De media es unas 2× más rápido, así que los archivos, la búsqueda, Git y los terminales responden mejor. El relay se sigue usando para establecer la conexión.

**Requisitos:** una suscripción Seguidor u Oro en la cuenta con la que ha iniciado sesión la CLI, Spck CLI 0.7.0+ y compatibilidad con WebRTC en los dos dispositivos.

**Activarlo o desactivarlo:**

- **Editor:** usa el interruptor **⚡ Carril rápido** en **Conectar a la CLI**, o al editar una conexión. Está activado por defecto en las conexiones nuevas con Seguidor y Oro, y desactivado por defecto en Lite.
- **CLI:** pulsa `f` en el panel, o establece [`fastLane.enabled`](./cli-config#fast-lane-settings). Reinicia la CLI para aplicarlo.

El panel Archivos muestra qué conexión usas, por ejemplo `Fast Lane · 24 ms` o `Relay · 80 ms`.

**Si el Carril rápido no puede conectarse**, el editor vuelve al relay y te indica el motivo. Causas habituales: una CLI desactualizada (`npm i -g spck`), el Carril rápido desactivado en la CLI, falta de WebRTC en uno de los lados o una red que bloquea el tráfico peer-to-peer.

**Seguridad:** WebRTC cifra el tráfico (DTLS), y la prueba de inicio de sesión de la CLI está vinculada a esa sesión concreta. Las solicitudes se siguen firmando, igual que en el relay.

## <a name="connection-limits"></a>Planes y límites

| Plan | CLI a la vez | Tiempo diario | Carril rápido |
| --- | :---: | :---: | :---: |
| Gratis | 1 | 30 minutos | — |
| Seguidor | 2 | Ilimitado | ✓ |
| Oro | 5 | Ilimitado | ✓ |

- El límite diario gratuito se reinicia a las 00:00 UTC.
- Cada CLI en ejecución ocupa un hueco. Solo un editor puede conectarse a una CLI a la vez.
- Los límites dependen de la cuenta con la que ha iniciado sesión la **CLI**, también cuando te conectas desde Lite. Consulta [Planes](./plans#remote-projects).
- Ejecuta `spck --account` para ver tu plan.

## <a name="troubleshooting"></a>Solución de problemas

<a name="daily-workflow"></a>

| Problema | Solución |
| --- | --- |
| El editor no encuentra la CLI | Comprueba que los dos usan el **mismo relay**. Después prueba `spck --logout` y `spck`. Asegúrate de que tu cortafuegos permite el tráfico WebSocket en el puerto 443. |
| «Carril rápido no disponible … usando retransmisión» | Sigues conectado a través del relay. Consulta [Carril rápido](#fast-lane) para ver las causas. |
| El código QR no se escanea | Escanéalo desde **Conectar a la CLI** en Spck Editor, o agranda el terminal. Evita las apps de QR de terceros: el código contiene tu secreto. |
| No se encuentra el directorio raíz | Ejecuta `spck --setup` o `spck --root /correct/path`. |
| Los ajustes parecen rotos | Ejecuta `spck --logout` y luego `spck --setup`. |
| Git no funciona | Instala Git 2.20+ y compruébalo con `git --version`. |
| La búsqueda es lenta | Instala ripgrep (`brew install ripgrep`, `sudo apt-get install ripgrep` o `choco install ripgrep`). La CLI lo detecta automáticamente. |
| Permiso denegado | Ejecuta la CLI con el usuario propietario de los archivos. No uses `sudo`. |
| «Se alcanzó el máximo de X conexiones CLI» | Cierra otra CLI en ejecución o mejora tu plan. Consulta los [límites](#connection-limits). |
| «Se ha alcanzado el límite diario gratuito …» | Espera al reinicio de las 00:00 UTC o pasa a Seguidor u Oro. |

<a name="support"></a>¿Sigues atascado? Escribe a [support@spck.io](mailto:support@spck.io) o usa **Reportar un Problema** en las opciones de Spck Editor.
