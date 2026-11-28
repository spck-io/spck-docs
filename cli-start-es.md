# <a name="getting-started"></a>Primeros pasos con Spck CLI

<a name="overview"></a>

Spck CLI conecta Spck Editor en tu teléfono o tableta con una carpeta de tu ordenador o servidor. Editas los archivos reales y usas Git, terminales, la vista previa de servidores locales y agentes de IA locales desde el teléfono. El tráfico pasa por un relay cifrado, o directamente por el [Carril rápido](./cli#fast-lane) con Seguidor y Oro.

![Editar un proyecto remoto en Spck Editor](https://docs.spck.io/assets/gifs/remote-cli-preview.gif)

<a name="demo"></a>[Ver el vídeo promocional](https://youtu.be/EtfEhd5EmKM)

## <a name="requirements"></a>Requisitos

| Requisito | Detalles |
| --- | --- |
| Node.js | 22.22.2+, 24.15.0+ o 26.0.0+ |
| Spck Editor | [Android](https://play.google.com/store/apps/details?id=io.spck) o [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) |
| Cuenta de Spck | Las cuentas gratuitas tienen 30 minutos al día. Seguidor y Oro son ilimitados. Lite usa el plan de la cuenta con la que ha iniciado sesión la CLI ([detalles](./plans#remote-projects)). |
| Git 2.20+ (opcional) | Para usar Git en proyectos remotos |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (opcional) | Hace mucho más rápida la búsqueda en el proyecto |

## <a name="installation"></a>Instalación

Ejecútala sin instalarla:

```bash
npx spck@latest
```

O instálala de forma global y luego ejecuta `spck`:

```bash
npm install -g spck
```

Actualiza una instalación global con `npm install -g spck@latest`.

## <a name="first-time-setup"></a>Primera ejecución

Ejecuta `spck` en la carpeta de tu proyecto. El asistente de configuración:

1. **Inicia tu sesión.** Pulsa Intro para abrir el navegador e iniciar sesión en tu cuenta de Spck. Si el navegador no puede llegar a este ordenador, escanea el código QR de inicio de sesión o abre el enlace que aparece en otro dispositivo.
2. **Configura el proyecto.** Elige la carpeta raíz a la que puede acceder el editor (por defecto, la carpeta actual) y un nombre visible.
3. **Protege los secretos.** Si la carpeta tiene un `.gitignore`, el asistente ofrece añadir `.spck-editor/`. Elige **Y**: esa carpeta enlaza con los secretos de tu conexión.

Tu sesión se guarda en `~/.spck-editor/.credentials.json`. Ejecuta `spck --setup` para cambiar estos ajustes más adelante.

## <a name="connecting"></a>Conectarse desde Spck Editor

1. En Spck Editor, abre **Proyectos → Conectar a la CLI**.
2. Toca el icono de QR y escanea el código del terminal. También puedes escanearlo con la app Cámara del teléfono.
3. Si la CLI pide un [PIN](./cli-config#connection-pin), introdúcelo.

¿No puedes escanearlo? En el mismo cuadro de diálogo, introduce el **ID de Cliente** y el **Secreto** que muestra el terminal, y toca **Conectar**.

El código QR aparece hasta que un editor se conecta por primera vez. Después, `spck` abre el [panel](./cli#dashboard); pulsa `c` para volver a mostrar el código. Si el código no cabe, agranda el terminal.

## <a name="next-steps"></a>Siguientes pasos

- [Referencia CLI](./cli): comandos, teclas del panel, relays, Carril rápido, límites, solución de problemas
- [Configuración](./cli-config): ajustes del terminal, de archivos, de seguridad y del PIN
- [Agentes de IA para programar (ACP)](./cli-acp): controla Claude Code, Codex o Gemini CLI desde el teléfono
- [Transferencia de archivos](./cli-file-transfer): copia archivos entre el teléfono y el ordenador
- [Usar Tmux](./tmux): mantén las sesiones en marcha después de desconectarte
