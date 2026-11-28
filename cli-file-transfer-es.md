# <a name="cli-file-transfer"></a>Transferencia de archivos entre el móvil y el ordenador

<a name="overview"></a><a name="how-it-works"></a>

Con [Spck CLI](./cli-start) en marcha, la carpeta de tu ordenador aparece en Spck Editor junto a los proyectos de tu teléfono. Copia y pega archivos o carpetas enteras entre ellos, en cualquier dirección. Sin cables, AirDrop ni almacenamiento en la nube.

Las carpetas se copian con todo su contenido.

## <a name="desktop-to-mobile"></a>Ordenador → teléfono

1. En tu ordenador, inicia la CLI en la carpeta de origen: `spck --root ~/projects`
2. Conecta Spck Editor a ella.
3. En el proyecto remoto, mantén pulsado un archivo o una carpeta y toca **Copiar**.
4. Abre un proyecto en tu teléfono (o crea uno), mantén pulsada la carpeta de destino y toca **Pegar**.

## <a name="mobile-to-desktop"></a>Teléfono → ordenador

1. En tu ordenador, inicia la CLI en la carpeta de destino: `spck --root ~/Desktop/from-phone`
2. Conecta Spck Editor a ella.
3. En un proyecto de tu teléfono, mantén pulsado un archivo o una carpeta y toca **Copiar**.
4. Abre el proyecto remoto, mantén pulsada la carpeta de destino y toca **Pegar**.

<a name="transferring-projects"></a>Para copiar un proyecto entero, copia su carpeta raíz.

## <a name="tips"></a>Consejos

- **Archivos grandes:** por defecto, la CLI acepta archivos de hasta 10 MB. Aumenta el límite con `filesystem.maxFileSize`, por ejemplo `"200MB"`. Consulta [Configuración](./cli-config#options).
- **Velocidad:** los archivos se copian de uno en uno, así que muchos archivos pequeños tardan más que unos pocos grandes. Unos cientos de archivos de código suelen tardar segundos en una red Wi-Fi doméstica.
- **Varias carpetas:** la CLI sirve una sola carpeta. Ejecuta una segunda CLI con otro `--root` para tener las dos disponibles a la vez.
- **Seguridad:** las transferencias se cifran y se firman como todo el tráfico de la CLI. Consulta [Seguridad](./cli-config#security).
