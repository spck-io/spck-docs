# <a name="screen-reader-support"></a>Compatibilidad con lectores de pantalla (experimental)

La compatibilidad con lectores de pantalla es **experimental**. Cubre los flujos de edición principales, y los resultados varían según el dispositivo, el sistema operativo y el lector de pantalla.

## <a name="screen-reader-activation"></a>Activarla

Activa el lector de pantalla de tu dispositivo (TalkBack o VoiceOver). En las apps de Android e iOS, Spck lo detecta y cambia el archivo abierto a un campo de texto accesible. No hay ninguna opción que cambiar en Spck.

En ese modo puedes leer, seleccionar y editar el texto como siempre. El guardado automático, deshacer y rehacer siguen funcionando, y los archivos de solo lectura siguen siendo de solo lectura. Desactiva el lector de pantalla para volver al editor normal.

## <a name="screen-reader-navigation"></a>Qué funciona

- Los botones, las pestañas, las pestañas de archivo, la búsqueda y las acciones de Git tienen etiquetas en el idioma de tu app.
- Las filas de archivos y de proyectos se pueden abrir con el lector de pantalla o con un teclado. Las carpetas anuncian si están expandidas.
- Las letras de estado de Git se leen junto con los nombres de archivo, así que no necesitas los colores.
- Las opciones anuncian sus etiquetas y sus estados. Los formularios anuncian los errores.
- Los cuadros de diálogo mantienen el foco dentro mientras están abiertos y lo devuelven al cerrarse.

**Con un teclado físico:** **Tab** pasa de un control a otro, **Intro** o **Espacio** lo activan, **Escape** cierra los menús, y **←** / **→** contraen y expanden las carpetas.

## <a name="screen-reader-limitations"></a>Limitaciones

- El campo de texto accesible solo se activa en las apps de Android e iOS. El navegador y el editor integrado no cambian automáticamente.
- Es posible que las funciones de edición avanzadas y algunas otras pantallas no funcionen bien con todos los lectores de pantalla.

## <a name="screen-reader-feedback"></a>Enviar comentarios

Si un control no tiene etiqueta, se pierde el foco o la lectura o la edición no funcionan, escribe a [support@spck.io](mailto:support@spck.io). Indica la versión de la app, el dispositivo, la versión del sistema operativo, el lector de pantalla y los pasos para reproducir el problema.
