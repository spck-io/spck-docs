# <a name="plans"></a>Planes y Oro

Spck Editor es gratis. Las suscripciones añaden funciones, créditos de IA y Oro diario. Se compran en la app Spck Editor para iOS o Android, se renuevan cada mes y se cancelan en tu tienda de aplicaciones. Consulta los precios en [spck.io/pricing](https://spck.io/pricing).

> **«Oro» significa dos cosas.** **Oro** es el plan de suscripción superior. **Oro** es también la moneda de la app de Spck (monedas), que tiene toda cuenta. Esta página trata los dos.

## <a name="feature-access"></a>Qué incluye cada plan

Cada plan incluye todo lo del plan que tiene a su izquierda.

| | Gratis | Seguidor | Oro |
| --- | :---: | :---: | :---: |
| Edición, autocompletado, Git, búsqueda, proyectos ilimitados | ✓ | ✓ | ✓ |
| [Pull requests y diferencias de commits](./git-support#enhanced-git-integration) | — | ✓ | ✓ |
| [Teclado Predictivo](./editor-lite#predictive-keyboard) y Paleta de comandos | — | ✓ | ✓ |
| [Fragmentos personalizados](./custom-snippets) | — | — | ✓ |
| [Créditos de IA](#ai) al mes | — | 500 | 1.250 |
| [Monedas de Oro](#gold) al día | — | +15 | +40 |
| Tiempo de [Spck CLI](./cli-start) | 30 min/día | Ilimitado | Ilimitado |
| CLI conectadas a la vez | 1 | 2 | 5 |
| [Carril rápido](./cli#fast-lane) | — | ✓ | ✓ |

Tu plan pertenece a tu cuenta de Spck, así que funciona en todos los dispositivos donde inicies sesión.

### <a name="other-apps"></a>Lite y Spck for NodeJS

Son apps independientes:

- **[Spck Editor Lite](./editor-lite)** (compra única): pull requests, diferencias de commits, Teclado Predictivo, Paleta de comandos y Fragmentos personalizados, además del tema Neon y el fondo Flow. No necesita cuenta ni suscripción para los proyectos locales. Lite no tiene créditos de IA ni Oro; su Chat de IA solo funciona con [agentes locales](./cli-acp).
- **Spck for NodeJS** (Android, mensual o de por vida): un terminal con Node.js y npm, además de pull requests y diferencias de commits. La suscripción Node también da tiempo ilimitado de CLI con 1 CLI a la vez.

### <a name="remote-projects"></a>Proyectos remotos en Lite

Lite puede abrir proyectos de tu ordenador o de un servidor mediante [Spck CLI](./cli-start). Lite no tiene inicio de sesión, así que los límites dependen de la cuenta de Spck **con la que ha iniciado sesión la CLI**:

- **Cuenta gratuita:** 30 minutos al día, 1 CLI a la vez.
- **Seguidor u Oro** (comprado en la app completa Spck Editor): tiempo ilimitado, más CLI y Carril rápido.

Los proyectos locales y Git en Lite siguen incluidos con la compra única.

## <a name="ai"></a>Créditos de IA

Las funciones de IA en la nube (Chat de IA, Crear con IA, borradores de PR) usan créditos. Hay dos tipos:

| | Créditos mensuales | Créditos adicionales |
| --- | --- | --- |
| Cómo se obtienen | Seguidor: 500, Oro: 1.250 cada mes | Se compran con [monedas de Oro](#gold): 1 Oro = 1 crédito |
| Créditos sin usar | Vuelven a tu asignación en cada renovación; no se acumulan | No caducan nunca |
| Sin suscripción | No se pueden usar | Siguen funcionando |

El panel de tu cuenta muestra los dos saldos y cuándo se renuevan los créditos mensuales. Los [agentes locales](./cli-acp) (Claude Code, Codex, Gemini CLI) no usan créditos; los factura tu proveedor de IA.

## <a name="gold"></a>Monedas de Oro

El Oro es la moneda de la app de Spck. Tienes un único saldo, vinculado a tu cuenta e igual en todos tus dispositivos. Aparece en el panel de la cuenta.

### <a name="earn-gold"></a>Conseguir Oro

| Cómo | Cantidad |
| --- | --- |
| Crear una cuenta | 30 Oro |
| Suscripción Seguidor | +15 Oro al día (unos 450 al mes) |
| Suscripción Oro | +40 Oro al día (unos 1.200 al mes) |
| Propinas de los comentarios en tus labs | La mitad de cada propina. Reclámala en la página de tu lab aceptando sus comentarios. |
| Clonaciones de pago de tus labs | 1 Oro por cada una, si activas **Exigir oro para clonar** |

El Oro diario se añade cuando abres Spck Editor con una suscripción activa. Los días que no la abras se suman la próxima vez, hasta 30 días atrás.

El Oro no se puede comprar con dinero.

### <a name="spend-gold"></a>Gastar Oro

| En | Coste |
| --- | --- |
| Un comentario con propina en el lab de otra persona | 2, 10, 30, 50 o 100 (tú eliges) |
| Promocionar un lab | 25 (1 día), 60 (3 días) o 120 (7 días) |
| Publicar una copia de otro lab o un proyecto importado | 40 |
| Clonar un lab que exige Oro | 2 |
| Cambiar tu nombre de usuario | 50 |
| Créditos de IA adicionales | 1 por crédito |
| Crear con IA o un borrador de PR cuando no te quedan créditos | Se cobra por solicitud, según el modelo. Se reembolsa si la solicitud falla. |

La mitad de cada propina y de cada tarifa de clonación va al autor; la otra mitad se retira para limitar el spam.

## <a name="subscription-ends"></a>Cuando termina una suscripción

| | Qué pasa |
| --- | --- |
| **Monedas de Oro** | **Conservas tu saldo** y puedes seguir gastándolo. El Oro diario se detiene. |
| Créditos de IA adicionales | Se conservan y siguen funcionando. |
| Créditos de IA mensuales | Dejan de funcionar. |
| Funciones del plan | Se desactivan: pull requests y diferencias de commits, Teclado Predictivo, Paleta de comandos, añadir o editar Fragmentos personalizados y Carril rápido. |
| Fragmentos personalizados | Los fragmentos que guardaste se quedan en tu dispositivo y siguen apareciendo en el autocompletado. |
| Spck CLI | Vuelve a los límites gratuitos: 30 minutos al día, 1 CLI a la vez. |
| Proyectos y archivos | No se ven afectados. |

Abre Spck Editor antes de que termine tu suscripción para recoger el Oro diario pendiente. Si vuelves a suscribirte más adelante, el Oro diario empieza a contar desde ese día; los días sin suscripción no se pagan.

Si eliminas tu cuenta de Spck, se elimina tu Oro.

## <a name="faq"></a>Preguntas frecuentes

**¿Conservo mis monedas de Oro cuando termina mi suscripción?** Sí. Las monedas de Oro no caducan nunca y puedes gastarlas sin suscripción. Solo se detiene el Oro diario.

**¿Se acumulan los créditos de IA mensuales?** No. Vuelven a la asignación de tu plan cada mes. Para conservar créditos, convierte Oro en créditos adicionales, que no caducan nunca.

**¿El Oro funciona en todos mis dispositivos?** Sí. Se guarda con tu cuenta. Inicia sesión con la misma cuenta.

**¿Puedo comprar Oro?** No. Lo consigues con una suscripción o con las propinas y clonaciones de tus labs.

**¿La compra de Lite incluye una suscripción?** No. Lite es una compra única. Los proyectos remotos usan el plan de la cuenta con la que ha iniciado sesión la CLI: las cuentas gratuitas tienen 30 minutos al día. Consulta [más arriba](#remote-projects).
