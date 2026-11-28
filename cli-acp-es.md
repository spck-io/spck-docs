# <a name="ai-coding-agents-acp"></a>Agentes de IA para programar desde el móvil (ACP)

Ejecuta **Claude Code**, **OpenAI Codex** o **Gemini CLI** en tu ordenador y contrólalo desde el **Chat de IA** de Spck Editor en tu teléfono. El agente trabaja con tus archivos reales y con tu propia suscripción de IA. Spck CLI transporta los mensajes mediante el [Agent Client Protocol (ACP)](https://agentclientprotocol.com/), un protocolo abierto.

![Controlar Claude Code desde un teléfono a través del Chat de IA de Spck Editor](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>Configuración

1. **Instala e inicia [Spck CLI](./cli-start)** en la carpeta de tu proyecto (versión 0.8.0 o posterior).
2. **Inicia sesión en el agente** en el mismo ordenador y con la misma cuenta de usuario que ejecuta la CLI:

   | Agente | Instalación | Inicio de sesión |
   | --- | --- | --- |
   | Claude Code | Incluido con Spck CLI | `claude` |
   | OpenAI Codex | Incluido con Spck CLI | `codex login` |
   | Gemini CLI | [Instala `gemini`](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. **Conecta Spck Editor** a la CLI, abre el **Chat de IA** y elige el agente en el selector.

El panel muestra los agentes que ha encontrado. Pulsa `l` para ver los detalles si falta alguno.

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

Cada agente guarda su propio inicio de sesión en tu ordenador. Spck Editor nunca ve esas credenciales. Si cambias de máquina, vuelve a iniciar sesión allí.

## <a name="acp-billing"></a>Facturación y límites

El uso del agente lo factura tu proveedor de IA (Anthropic, OpenAI o Google), no Spck. Spck no cobra nada extra y no usa tu asignación de IA de Spck en los chats de ACP.

> **Claude Code:** cuando Claude Code se controla desde una herramienta de terceros como Spck Editor, Anthropic lo cuenta en un **límite de uso separado** del de tus sesiones interactivas de `claude`. Puedes agotar uno mientras al otro aún le queda margen. Consulta `/usage` en `claude`, la [Anthropic Console](https://platform.claude.com/usage) y [los costes de Claude Code](https://code.claude.com/docs/en/costs).

- **Codex:** usa tu inicio de sesión de ChatGPT o tu clave de API de OpenAI, con los mismos límites que si ejecutaras `codex` tú mismo.
- **Gemini CLI:** usa tu cuenta de Google o tu clave de API de Gemini. Consulta [los límites de uso de Gemini](https://ai.google.dev/gemini-api/docs/rate-limits).

**Plan de Spck:** basta con una cuenta gratuita (30 minutos al día de CLI), tanto en la app completa como en Lite. Consulta [Planes](./plans#feature-access).

## <a name="acp-vs-server-routed"></a>Agente local frente a Chat de IA en la nube

| | Chat de IA en la nube (sin CLI) | Agente local (ACP) |
| --- | --- | --- |
| Se ejecuta en | Los servidores de Spck | Tu ordenador |
| Archivos | El proyecto del editor | Los archivos reales bajo la raíz de la CLI |
| Se paga con | La asignación de IA de tu plan de Spck | Tu cuenta del proveedor de IA |
| Necesita la CLI en marcha | No | Sí |
| Solicitudes de permiso en el teléfono | Cuando hace falta | Sí |

Los dos leen un archivo `AGENTS.md` en la raíz del proyecto, así que puedes darle al chat instrucciones permanentes. Los agentes locales lo leen por sí mismos; el chat en la nube lo añade a cada prompt (hasta 20.000 caracteres).

Puedes cambiar de uno a otro en cualquier momento en el Chat de IA.

## <a name="acp-configuration"></a>Desactivar ACP

ACP está activado por defecto. Para impedir que Spck Editor ejecute agentes en un ordenador, pulsa `a` en el panel o establece:

```json
{ "acp": { "enabled": false } }
```

Los agentes se detectan cada vez que se inicia la CLI. Gemini CLI solo aparece si `gemini` está instalado.

## <a name="acp-tmux"></a>Sesiones de larga duración

Si se cae la conexión, el agente sigue en marcha y el chat se pone al día cuando te vuelves a conectar. Pero si cierras el terminal de la CLI, todo se detiene. Para tareas largas, inicia la CLI en [tmux](./tmux) o ejecútala como [servicio de Linux](./claude-skill).

## <a name="acp-faq"></a>Preguntas frecuentes

**¿Puedo usar Claude Code en el teléfono?** Sí. Inicia sesión con `claude` en tu ordenador, ejecuta `spck`, conéctate desde Spck Editor y elige Claude Code en el Chat de IA.

**¿Puedo ejecutar el agente en un servidor en lugar de en mi portátil?** Sí. Sirve cualquier máquina Linux o macOS que ejecute Spck CLI.

**¿Funciona con Lite?** Sí. En Lite, el Chat de IA solo usa agentes locales. Mantén desactivada la [verificación de usuario](./cli-config#user-authentication); con ella activada, Lite no puede conectarse.

## <a name="acp-troubleshooting"></a>Solución de problemas

| Problema | Solución |
| --- | --- |
| El agente no aparece en el Chat de IA | Instálalo (solo Gemini), inicia sesión en él y comprueba que ACP está activado (`a` en el panel). Reinicia la CLI. |
| «ACP agent requires authentication» | Ejecuta el inicio de sesión del agente en el ordenador de la CLI: `claude`, `codex login` o `gemini`. |
| La sesión no se inicia | Igual que arriba. Después revisa los registros en `.spck-editor/logs/`. |
| Errores de límite de uso | El mensaje viene de tu proveedor de IA. Consulta su página de uso. En Claude Code, recuerda el [límite separado](#acp-billing). |
| La CLI se bloquea durante un chat | Ejecuta `tail -f .spck-editor/logs/spck-*.log` mientras reproduces el fallo y envía la salida a [support@spck.io](mailto:support@spck.io). |
| El agente edita archivos fuera del proyecto | Los agentes están limitados a la carpeta raíz de la CLI. Infórmanos, y restringe el acceso con `spck --root`. |
