# <a name="getting-started"></a>Primeros pasos

<a name="getting-started-overview"></a>

Spck Editor es un editor de código pensado para teléfonos y tabletas, con Git, vista previa de proyectos e IA integrados.

## <a name="versions"></a>Descarga la app

| App | Plataformas | Qué es |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [Navegador](https://spck.io/editor) | Gratis, con suscripciones opcionales Seguidor y Oro |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | Compra única que desbloquea herramientas premium de edición y Git |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | Añade un terminal con Node.js y npm |

Para poner el editor en tu propio sitio web, consulta [Integrar el editor](./editor-embed). Para comparar los planes y saber cómo funcionan el Oro y los créditos de IA, consulta [Planes y Oro](./plans).

## <a name="getting-started-terminology"></a>Términos de esta documentación

| Término | Significado |
| --- | --- |
| Teclado Extra | Fila de símbolos de programación sobre el teclado del teléfono. Mantén pulsada una tecla para ver más símbolos. |
| Teclado Táctil | Fila con las teclas de flecha, Tab y otras teclas de edición. |
| Barra de Acciones | Barra de Copiar / Cortar / Pegar que aparece sobre el texto seleccionado. |
| Cursores Táctiles | Controles en pantalla para mover el cursor y la selección. |
| Teclas ⌘ / ⌥ | Ctrl (Command en Mac) y Alt (Option en Mac) en el Teclado Táctil. Actívalas en **Opciones → Toque**. |
| Menú Archivos | La pestaña **Archivos** del menú lateral. |
| Modo Tableta | Diseño de escritorio para pantallas grandes, en **Opciones → Toque**. |

## <a name="keyboard-shortcuts"></a>Atajos de teclado

<a name="keyboard-shortcuts-overview"></a>

Funcionan con un teclado físico o con las teclas ⌘ y ⌥ del Teclado Táctil. Puedes verlos todos en **Opciones → Editor → Atajos de Teclado**.

### <a name="keyboard-shortcuts-editor"></a>Edición

| Atajo | Acción |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | Deshacer / Rehacer |
| ⌘ D | Duplicar la línea |
| ⌘ / | Comentar o descomentar la línea |
| ⌥ F | Formatear el código |
| ⌘ F | Buscar |
| ⌘ G / ⌘ ⇧ G | Buscar siguiente / anterior (usa el texto seleccionado) |
| ⌘ L | Ir a una línea |

### <a name="keyboard-shortcuts-quick-actions"></a>App

| Atajo | Acción |
| --- | --- |
| ⌘ O | Archivos recientes |
| ⌘ M | Mostrar u ocultar el menú |
| ⌘ ⇧ C | Commit de Git |
| ⌘ ⇧ P | Ejecutar la vista previa del proyecto |
| ⌘ ⌥ P | Mostrar u ocultar la vista previa del proyecto |
| ⌘ P | Vista previa del archivo actual (Markdown, SVG) |
| ⌘ ⇧ B | Abrir la vista previa del navegador (proyectos remotos) |
| ⌘ K | Paleta de comandos (Seguidor, Oro o Lite) |

<a name="screen-reader-support"></a>Para usar la app solo con el teclado o con un lector de pantalla, consulta [Compatibilidad con lectores de pantalla](./screen-reader-support).

## <a name="touch-settings"></a>Opciones táctiles

Todas están en **Opciones → Toque**:

| Opción | Qué hace |
| --- | --- |
| <a name="touch-settings-extra"></a>Teclado Extra | Símbolos de programación sobre el teclado. |
| <a name="touch-settings-predictive"></a>Teclado Predictivo | Sustituye el Teclado Extra por símbolos de un solo toque, ordenados según lo que probablemente escribirás a continuación. Activado por defecto en Lite. Requiere Seguidor, Oro o Lite. [Más información](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>Teclado Táctil | Teclas de flecha, Tab y más. Las teclas se pueden personalizar. |
| Mostrar tecla ⌘ / Mostrar tecla ⌥ | Añade Ctrl y Alt al Teclado Táctil para usar atajos y cursores múltiples. |
| <a name="touch-settings-action-bar"></a>Barra de Acciones | Barra de Copiar / Cortar / Pegar al seleccionar texto. |
| <a name="touch-settings-cursors"></a>Cursores Táctiles | Controles de selección. Desactívalos solo si usas un ratón o un trackpad. |
| Modo Tableta | Diseño de escritorio para pantallas grandes. |

## <a name="file-navigation"></a>Moverse entre archivos

<a name="file-navigation-overview"></a>

- **Menú Archivos:** recorre el proyecto. Toca el icono de localizar para saltar al archivo abierto.
- **Ruta de navegación:** recorre las carpetas desde la del archivo actual.
- **Archivos recientes (⌘ O):** busca archivos por su nombre.
- Menús **Buscar** y **Control de Versiones**: abre archivos desde los resultados de búsqueda o desde los cambios de Git.

### <a name="file-navigation-tabs"></a>Pestañas de archivo

La pestaña de un archivo recién abierto es temporal hasta que lo editas (**Opciones → Apariencia → Modo de Fichas de Archivo**: *Pin en Editar*). Elige *Fijar siempre* para conservar todas las pestañas. Las pestañas se pueden ordenar por nombre, extensión o ruta. Para ocultarlas, desactiva **Opciones → Apariencia → Fichas de Archivo**.

## <a name="advanced-editing"></a>Trucos de edición

- **Seleccionar una palabra:** tócala dos veces.
- **Envolver una selección** en `()`, `[]`, `{}`, `''` o `""`: selecciona el texto y escribe el carácter de apertura.
- **Sangrar un bloque:** selecciónalo y pulsa Tab.
- <a name="multiple-cursors"></a>**Cursores múltiples:** activa la tecla ⌥, mantén pulsadas ⌥ y ⌘ y toca donde quieras poner cada cursor. También puedes usar **Add Cursor Above** / **Add Cursor Below** en la Paleta de comandos.

## <a name="zen-mode"></a>Modo Zen: más espacio en pantallas pequeñas

Desactiva estas opciones para dejar más espacio al código:

1. **Opciones → Editor → Números de Línea**
2. **Opciones → Apariencia → Fichas de Archivo** (usa ⌘ O para cambiar de archivo)
3. **Opciones → Toque → Barra de Acciones** (usa el Teclado Extra o ⌘ C / ⌘ V)

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

Consulta [Compatibilidad con Git](./git-support) para los [tokens](./git-support#git-credentials), los [pull requests](./git-support#pull-request-management), los [conflictos de fusión](./git-support#merge-conflict-resolution) y las [limitaciones](./git-support#git-limitations).
