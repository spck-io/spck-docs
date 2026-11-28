# <a name="cli-configuration"></a>Configuración de la CLI

<a name="configuration"></a>

Los ajustes de cada proyecto están en `.spck-editor/config/spck-cli.config.json`. Esa carpeta `config` es un enlace a `~/.spck-editor/projects/<project-id>/`, así que los secretos se quedan fuera de tu proyecto.

La mayoría de los interruptores también se pueden cambiar desde el [panel](./cli#dashboard) sin editar el archivo.

## <a name="default-config"></a>Configuración por defecto

```json
{
  "version": 1,
  "root": "/path/to/your/project",
  "name": "My Project",
  "terminal": {
    "enabled": true,
    "compactPrompt": true,
    "maxBufferedLines": 5000,
    "maxTerminals": 10
  },
  "security": {
    "userAuthenticationEnabled": false,
    "requirePin": false
  },
  "filesystem": {
    "maxFileSize": "10MB",
    "watchIgnorePatterns": [
      "**/.git/**",
      "**/.spck-editor/**",
      "**/node_modules/**",
      "**/*.log",
      "**/.DS_Store",
      "**/dist/**",
      "**/build/**"
    ]
  },
  "browserProxy": { "enabled": true },
  "acp": { "enabled": true }
}
```

Las opciones que no aparecen en el archivo usan sus valores por defecto.

## <a name="options"></a>Opciones

### <a name="terminal"></a>Terminal

| Opción | Por defecto | Descripción |
| --- | --- | --- |
| `terminal.enabled` | `true` | Permite los terminales. Tecla: `t`. |
| <a name="compact-prompt"></a>`terminal.compactPrompt` | `true` | Prompt corto en Bash, Zsh, Fish y PowerShell: `folder $`, o `folder #` como root. No se modifican los archivos de configuración de tu shell. Se aplica a los terminales nuevos. Tecla: `p`. |
| `terminal.maxBufferedLines` | `5000` | Líneas de historial que se guardan por terminal. |
| `terminal.maxTerminals` | `10` | Terminales abiertos a la vez. |

### <a name="files"></a>Archivos

| Opción | Por defecto | Descripción |
| --- | --- | --- |
| `filesystem.maxFileSize` | `"10MB"` | Tamaño máximo de archivo que el editor puede leer o escribir, como `"50MB"`. |
| `filesystem.watchIgnorePatterns` | Carpetas de compilación y de dependencias | Rutas en las que no se vigilan los cambios. Añade más para reducir el uso de CPU. |
| `filesystem.followLinksOutsideRoot` | `false` | Permite enlaces simbólicos y junctions que apunten fuera de la carpeta raíz. |

### <a name="features"></a>Funciones

| Opción | Por defecto | Descripción |
| --- | --- | --- |
| `browserProxy.enabled` | `true` | Permite que el editor muestre la vista previa de los servidores que se ejecutan en este ordenador. Tecla: `b`. |
| <a name="acp-settings"></a>`acp.enabled` | `true` | Permite que el editor ejecute un [agente de IA](./cli-acp) local en este ordenador. El agente puede ejecutar comandos y editar archivos. Tecla: `a`. |
| `languageServer.enabled` | `true` | Servidores de lenguaje remotos de TypeScript y Python. Tecla: `s`, o `--no-language-server`. Reinicia para aplicarlo. |
| <a name="fast-lane-settings"></a>`fastLane.enabled` | `true` | Permite las conexiones directas por [Carril rápido](./cli#fast-lane). Desactívalo en redes que bloqueen el tráfico peer-to-peer. Tecla: `f`. Reinicia para aplicarlo. |

### <a name="security-options"></a>Seguridad

| Opción | Por defecto | Descripción |
| --- | --- | --- |
| <a name="connection-pin"></a>`security.requirePin` | `false` | Pide un PIN cuando se conecta un editor. Tecla: `i`. |
| `security.userAuthenticationEnabled` | `false` | Verifica además la cuenta de Spck del editor. No es compatible con Lite. Tecla: `u`. Consulta [más abajo](#user-authentication). |

## <a name="pin"></a>PIN de conexión

Pulsa `i` en el panel y luego introduce y confirma un PIN de 4–6 dígitos. A partir de entonces, los editores muestran un teclado numérico antes de poder acceder a los archivos, Git, los terminales, la vista previa o los agentes.

- El PIN no se guarda en el teléfono ni se incluye en el código QR. La configuración solo guarda un hash con sal.
- Cinco intentos fallidos bloquean la entrada durante 60 segundos, en todos los dispositivos.
- Se aplica a las conexiones nuevas y a las reconexiones. Los editores que ya están conectados siguen conectados.
- Pulsa `i` otra vez para desactivarlo. Al volver a activarlo se pide un PIN nuevo.

## <a name="security"></a>Seguridad

- **Cifrado:** el tráfico del relay usa TLS (WSS/HTTPS). El [Carril rápido](./cli#fast-lane) usa el cifrado de WebRTC (DTLS).
- **Firmado:** cada solicitud se firma con un secreto generado en tu ordenador. El secreto nunca se envía por internet. No escanees el código QR con apps de terceros.

**Buenas prácticas:**

1. Mantén `.spck-editor/` en `.gitignore`. La configuración inicial ofrece añadirlo.
2. Sirve solo la carpeta que necesites: `spck --root /path/to/project`, no tu carpeta personal.
3. Desactiva lo que no uses: `terminal`, `browserProxy` o `acp`.
4. En equipos compartidos, ejecuta `spck --logout` cuando termines.

## <a name="user-authentication"></a>Verificación de usuario

Las solicitudes siempre van firmadas. La verificación de usuario añade una segunda comprobación: el editor debe demostrar que ha iniciado sesión en tu cuenta de Spck.

| | Desactivada (por defecto) | Activada |
| --- | --- | --- |
| Protección | Solicitudes firmadas | Solicitudes firmadas + comprobación de la cuenta |
| Primera conexión | Rápida | Entre 2 y 20 segundos más lenta |
| Spck Editor Lite | Funciona | **No puede conectarse** |
| Necesita internet para renovar el token | No | Sí |

Actívala si la CLI se ejecuta en un servidor expuesto a internet y no usas Lite:

```json
{ "security": { "userAuthenticationEnabled": true } }
```

