# <a name="git-support"></a>Compatibilidad con Git

Spck trae Git integrado para los proyectos locales en Android, iOS y el navegador, y para los proyectos remotos mediante [Spck CLI](./cli-start).

| Función | Gratis | Git mejorado |
| --- | :---: | :---: |
| Clonar, commit, push, pull, ramas, historial | ✓ | ✓ |
| [Resolver conflictos de fusión](#merge-conflict-resolution) | ✓ | ✓ |
| [Pull requests](#pull-request-management): crear, revisar, fusionar, cerrar | — | ✓ |
| [Diferencias de commits](#enhanced-git-integration): archivos que cambiaron en cualquier commit | — | ✓ |

<a name="enhanced-git-integration"></a>**Git mejorado** se incluye con Lite y con Seguidor, Oro o Node. Consulta [Planes](./plans#feature-access).

## <a name="git-credentials"></a>Añade el token de tu proveedor

Necesitas un token de acceso personal para hacer push y para usar pull requests. Créalo con el enlace de abajo y pégalo en **menú Git → Git Credenciales**.

| Proveedor | Crear un token | Permisos que debes darle |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">Crear token</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">Guía</a> | Elige el repositorio. El enlace preselecciona **Contents** y **Pull requests** (lectura y escritura) y **Metadata** (lectura). |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">Crear token</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">Guía</a> | El enlace preselecciona `api`. |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">Crear token</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">Guía</a> | Elige **Create API token with scopes → Bitbucket** y selecciona `read:repository:bitbucket`, `write:repository:bitbucket`, `read:pullrequest:bitbucket` y `write:pullrequest:bitbucket`. Inicia sesión con tu correo de Atlassian. |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">Guía</a> | En **User settings → Personal access tokens → New Token**, elige la organización y selecciona **Code (Read & write)**. |

## <a name="pull-request-management"></a>Pull requests

Funciona con GitHub.com, GitLab.com (merge requests), Bitbucket Cloud y Azure DevOps. Requiere [Git mejorado](#enhanced-git-integration).

**Crear uno:**

1. Haz commit de tu trabajo en una rama. Haz fetch de la rama de destino.
2. Abre **menú Git → Crear solicitud de extracción** y elige el remoto, las credenciales y la rama de destino. Si la rama aún no se ha subido, toca **Impulsar (Push)**.
3. Escribe un título y una descripción, o toca **Generar con IA** para redactarlos a partir de tus commits.
4. Toca **Crear solicitud de extracción**.

**Revisar y fusionar:**

1. Abre **menú Ramas → Solicitudes de incorporación** y elige el remoto y las credenciales.
2. Selecciona una solicitud para ver sus detalles. Toca un archivo modificado para ver sus diferencias.
3. Toca **Fusionar** o **Cerrar**. Las reglas de tu proveedor siguen aplicándose: revisiones obligatorias, comprobaciones y protección de ramas. Los borradores y las solicitudes con conflictos no se pueden fusionar desde aquí.

Toca **Actualizar** para recargar. Para las revisiones y las comprobaciones, sigue el enlace al proveedor.

Si algo falla por falta de permisos, actualiza tu token (consulta [más arriba](#git-credentials)) y vuelve a intentarlo. Tu borrador se conserva.

> **Generar con IA** usa tus [créditos de IA](./plans#ai), u Oro si te has quedado sin créditos. En Lite, usa un [agente local](./cli-acp).

## <a name="commit-diffs"></a>Diferencias de commits

Abre **Git → Histórico** y selecciona un commit (o mantenlo pulsado y elige **Ver Consigna**). Verás sus archivos añadidos, modificados y eliminados. Toca un archivo para compararlo con el commit padre. Esto no cambia tus archivos de trabajo. Los archivos binarios no se pueden mostrar como diferencias.

## <a name="merge-conflict-resolution"></a>Resolver conflictos de fusión

1. Abre un archivo con conflictos desde la lista de cambios de Git.
2. En cada conflicto, toca **Actual**, **Entrante** o **Ambos** junto a **Aceptar**, o edita el archivo a mano.
3. Cuando no quede ningún marcador de conflicto, toca **Marcar como resuelto** para preparar el archivo (stage).
4. Haz commit de la fusión.

En pantallas táctiles, mantén pulsados los archivos y las entradas de Git para ver más acciones.

## <a name="git-limitations"></a>Limitaciones

<a name="git-limitations-overview"></a>

| Dónde está tu proyecto | Motor de Git | Límites |
| --- | --- | --- |
| App de Android o iOS (incluidas Lite y NodeJS) | libgit2 nativo | El proyecto debe estar en el almacenamiento del dispositivo. Los repositorios muy grandes pueden quedarse sin memoria o sin disco. |
| Navegador o editor integrado | [isomorphic-git](https://isomorphic-git.org/) | Limitado por la memoria y el almacenamiento del navegador. Puede que los repositorios grandes no se clonen. |
| Proyecto remoto (Spck CLI) | El Git instalado en ese ordenador | Ninguno por parte de Spck. Usa el Git, el disco y la configuración de ese ordenador. |

- <a name="git-limitations-memory"></a>**«Native Git requires a device folder»:** el proyecto está en el almacenamiento interno de la app. Muévelo al almacenamiento del dispositivo.
- **Repositorios grandes:** usa un clon superficial (shallow clone) o trabaja mediante Spck CLI.
- <a name="git-limitations-symlinks"></a>**Enlaces simbólicos:** los proyectos locales guardan los enlaces simbólicos de forma emulada, y algunas herramientas de compilación no los entienden. Usa un proyecto remoto si necesitas enlaces simbólicos reales.
- **Los pull requests** van directamente a la API de tu proveedor con el token que guardaste.

## <a name="git-limitations-cli"></a>Usa Spck CLI para repositorios grandes

Para repositorios grandes, enlaces simbólicos reales o comandos de Git que el editor no ofrece, abre el proyecto mediante [Spck CLI](./cli-start). Git se ejecuta entonces en ese ordenador, con su memoria, su disco y sus herramientas, y tú lo sigues usando desde el teléfono. Una cuenta gratuita de Spck tiene 30 minutos al día; consulta [Planes](./plans#feature-access).

<a name="git-related-guides"></a>
