# <a name="editor-lite"></a>Spck Editor Lite

<a name="overview"></a>

Spck Editor Lite es una app independiente para [Android](https://play.google.com/store/apps/details?id=io.spck.lite) e [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286). Una sola compra desbloquea para siempre las herramientas premium de edición y Git, sin cuenta ni suscripción.

Incluye todo lo de la app gratuita, y además:

- [Teclado Predictivo](#predictive-keyboard): símbolos de un solo toque, ordenados según dónde está el cursor
- [Fragmentos personalizados](#custom-snippets): tus propias plantillas de código en el autocompletado
- **Paleta de comandos** (⌘ K): busca y ejecuta cualquier acción del editor
- [Pull requests y diferencias de commits](#enhanced-git-integration)
- [Tema Neon](#neon-theme) y el fondo animado Flow, solo en Lite
- [Compatibilidad con iPhone Duo](./iphone-duo) en iOS

## <a name="comparison"></a>Lite frente a la app completa

| | Lite | App completa |
| --- | --- | --- |
| Precio | Compra única | Gratis, o un plan mensual |
| Teclado Predictivo, Paleta de comandos | ✓ | Seguidor u Oro |
| Fragmentos personalizados | ✓ | Oro |
| Pull requests y diferencias de commits | ✓ | Seguidor, Oro o Node |
| Tema Neon, fondo Flow | ✓ | — |
| Chat de IA | Solo [agentes locales](./cli-acp) | IA en la nube con créditos, y agentes locales |
| Labs (proyectos de la comunidad) y monedas de Oro | — | ✓ |
| [Proyectos remotos](#remote-projects) | Gratis 30 min/día, o ilimitado con un plan en la cuenta de la CLI | Gratis 30 min/día, o ilimitado con un plan |

Consulta [Planes y Oro](./plans) para ver los planes de la app completa.

## <a name="remote-projects"></a>Proyectos remotos

Lite puede editar proyectos de tu ordenador o de un servidor mediante [Spck CLI](./cli-start). Lite no tiene inicio de sesión, así que los límites dependen de la cuenta de Spck **con la que ha iniciado sesión la CLI**. Una cuenta gratuita tiene 30 minutos al día. Para tener tiempo ilimitado y Carril rápido, esa cuenta necesita Seguidor u Oro, comprado en la app completa Spck Editor. Consulta [Planes: proyectos remotos en Lite](./plans#remote-projects).

## <a name="predictive-keyboard"></a>Teclado Predictivo

En lugar de mantener pulsadas las teclas del Teclado Extra, el Teclado Predictivo muestra los símbolos que es más probable que necesites en ese momento, según dónde esté el cursor. Aprende de la frecuencia con la que aparece cada símbolo en esa posición en código real.

Lenguajes compatibles: JavaScript, TypeScript, Python, HTML, CSS, JSON, Java, C++, Go, Markdown y texto sin formato.

Está activado por defecto en Lite. Desactívalo en **Opciones → Toque → Teclado Predictivo** para recuperar el Teclado Extra estándar. Solo aparece con el teclado en pantalla, no con un teclado físico.

## <a name="custom-snippets"></a>Fragmentos personalizados

Los fragmentos son plantillas que aparecen en el autocompletado cuando escribes su nombre. Cada uno pertenece a un lenguaje, así que los fragmentos de JavaScript no aparecen en los archivos de Python.

**Añadir uno:**

1. Abre **Opciones → Editor → Fragmentos personalizados**.
2. Elige el lenguaje y toca **+**.
3. Escribe el **disparador** que vas a teclear y el **cuerpo** que se insertará.

Los **marcadores de posición** te permiten recorrer el fragmento con Tab:

| Sintaxis | Significado |
| --- | --- |
| `$1`, `$2`, … | Paradas de tabulación, en orden |
| `${1:text}` | Parada de tabulación con un texto predeterminado seleccionado |
| `$0` | Donde termina el cursor |

Por ejemplo, el disparador `forloop` con este cuerpo:

```
for (let ${1:i} = 0; ${1:i} < ${2:array}.length; ${1:i}++) {
  $0
}
```

Puedes exportar tus fragmentos a un archivo e importarlos en otro dispositivo. Para paquetes listos para usar de React, Vue, Django y más, consulta [Fragmentos personalizados](./custom-snippets).

## <a name="neon-theme"></a>Tema Neon y fondo Flow

Neon es un tema oscuro con acentos brillantes, y el predeterminado en Lite. Cámbialo en **Opciones → Apariencia → Tema**. Elige el fondo animado Flow en **Opciones → Apariencia → Fondo**.

## <a name="enhanced-git-integration"></a>Pull requests y diferencias de commits

Lite incluye Git mejorado para los proyectos locales:

- Crea, revisa, fusiona y cierra pull requests en GitHub, GitLab, Bitbucket Cloud y Azure DevOps.
- Consulta los archivos que cambiaron en cualquier commit y sus diferencias.

Sigues necesitando un token de tu proveedor de Git. Consulta [Compatibilidad con Git](./git-support#git-credentials) para configurarlo. En Lite, los borradores de **Generar con IA** usan un [agente local](./cli-acp) a través de Spck CLI.

## <a name="iphone-duo"></a>iPhone Duo

En iPhone Duo, Lite se adapta al plegado, a la rotación y al teclado, y añade una barra de acciones. Consulta [Compatibilidad con iPhone Duo](./iphone-duo).
