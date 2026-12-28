# Alta de WhatsApp Cloud API + bandeja de Chatwoot

Runbook para conectar el número de WhatsApp de un negocio a la Cloud API de Meta y a una bandeja de su Chatwoot. Sale de varias altas reales hechas en noviembre de 2026. Cubre el canal hasta Chatwoot; conectar un agente es un paso aparte (ver «Conectar el agente»).

La interfaz de Meta corresponde a noviembre de 2026 y cambia seguido: ante una diferencia, confía en lo que muestra la pantalla y actualiza este documento.

## Principios
- **El negocio es dueño de todo.** La app de Meta, la cuenta de WhatsApp (WABA) y el número van en el **portfolio de Meta del negocio**, nunca en el de quien implementa. Quien implementa entra como administrador.
- **Ningún secreto en repos, tickets ni chats.** El token del usuario del sistema, el verify token del webhook, el PIN de dos pasos y los códigos SMS los copia la persona que hace el alta directamente en su destino. El token vive en un gestor de contraseñas o de secretos.
- **Los IDs no son secretos:** App ID, WABA ID, Phone number ID, ID del usuario del sistema y del portfolio. Se anotan en el registro del alta.
- **Verificado ≠ configurado.** El canal funciona solo cuando un mensaje real entra a Chatwoot y una respuesta real llega como `delivered`.
- **Bandeja el día del corte, nunca antes si otro proveedor (BSP) atiende el número.** Crear la bandeja en Chatwoot no es inocuo: en 4.19.1 dispara `POST /{waba_id}/subscribed_apps`, el override del callback del número (`POST /{phone_number_id}`) y, si el número no está conectado, `POST /register`. Si el número lo atiende otro BSP, eso redirige su webhook mientras ese proveedor sigue en producción. La bandeja se crea como primer paso del día del cambio, nunca en pruebas previas: revertir `register` exige `deregister` y volver a registrar en el BSP anterior, y esa decisión es del negocio.

## Prerrequisitos
1. **Número:** chip sin cuenta de WhatsApp. Si tiene una y se puede borrar, se elimina desde el celular antes de empezar. Si debe seguir en la app WhatsApp Business, es **coexistencia** (otra ruta, no cubierta aquí). Si viene de otro proveedor, es una **migración** (otra ruta).
2. **Portfolio de Meta del negocio** con acceso total para quien hace el alta. Si no está verificado, se puede seguir, con límites más bajos de conversaciones iniciadas por el negocio y de números (revisa los vigentes en la documentación de Meta).
3. **Chatwoot ≥ 4.18.** Con versiones anteriores, las respuestas a contactos que solo tienen BSUID no se entregan.
4. **Nombre visible** relacionado con la marca (Meta puede rechazar un nombre que sea solo el del agente), categoría, zona horaria y logo de 1024×1024.
5. **URL pública de política de privacidad**, que hace falta para publicar la app. Si el negocio no tiene, se arma con `politica-privacidad-plantilla.md`.

## Pasos
Antes del paso 1, si el MCP de Meta está instalado, corre `whatsapp_biz_businesses` y `whatsapp_biz_phone_numbers` sobre el portfolio del negocio: puede que la app o el número ya existan, y en ese caso se empieza en el primer paso pendiente.

| # | Paso | Dónde |
|---|---|---|
| 1 | **Crear la app.** Mis apps → Crear app → caso de uso *Connect with customers through WhatsApp* → portfolio **del negocio** → aceptar términos. Integración: *Integrate with API* | developers.facebook.com |
| 2 | **Agregar el número.** Use cases → Connect on WhatsApp → *Step 2. Production setup* → *Register your WhatsApp phone number* → Add phone number: nombre visible, categoría, país, zona horaria y verificación por SMS. Anotar el **Messaging Account ID** (es la WABA) y el **Phone Number ID**. No usar el número de prueba +1 555 ni su cuenta | App |
| 3 | **Usuario del sistema.** Business settings → Users → System users → Add. Asignarle con Full control **la app** y **la *Messaging account*** (Accounts → Messaging accounts → cuenta → Assign people). La primera vez que se agrega un usuario del sistema en el portfolio, Meta pide aceptar su política de no discriminación: es aceptar términos, así que lo aprueba quien hace el alta. Después, Generate token: la app, vencimiento *Never*, permisos `whatsapp_business_messaging` y `whatsapp_business_management` | business.facebook.com |
| 4 | **Bandeja en Chatwoot.** Ajustes → Entradas → Añadir → WhatsApp → *Nube de WhatsApp* (asistente manual) → Phone number ID, WABA ID y token → *Verificar detalles* → nombre de la bandeja. Copiar la URL del webhook con el botón *Copiar*. El verify token está en la configuración de la bandeja | Chatwoot |
| 5 | **Webhook de la app.** Production setup → *Configure Webhooks* → URL de callback y verify token de la bandeja → *Verify and save*. En *Webhook fields*, revisar que `messages` esté suscrito: desde 2026-11 Meta lo suscribe solo al guardar el webhook, junto con los campos de plantillas y cuenta; si no está, suscribirlo. Probar con *Test* en `messages` → *Send to server*: debe responder 200 | App |
| 6 | **Publicar la app.** App settings → Basic → Privacy Policy URL, categoría e ícono → guardar → interruptor *App Mode* a *Live*. La etiqueta puede seguir diciendo «Development» unos segundos: confirmar con `whatsapp_biz_onboarding_status` (*App published: done*) | App |
| 7 | **Prueba de entrada.** Escribir al número desde un celular y ver el mensaje en la bandeja | Canal real |
| 8 | **Prueba de salida.** Responder a mano desde Chatwoot y comprobar `delivered`, incluido un contacto que solo tenga BSUID | Canal real |
| 9 | **Conectar el agente.** Ver cómo se conecta en las otras bandejas de la instancia (bot de agente o *Integraciones → Webhook* hacia el bridge) y sumar la bandeja nueva. Adaptar el agente a la ventana de 24 h, al formato de WhatsApp, a los audios y a los contactos BSUID (ver «Conectar el agente») | Instancia |
| 10 | **Cierre.** Token en el gestor de contraseñas, revocar los tokens que fallaron, registrar la operación y pedir la verificación del portfolio si falta | Registro |

## Conectar el agente
Cómo se suma el canal de WhatsApp a un agente que ya atiende por Chatwoot.

- **Un webhook de cuenta para todas las bandejas, y una lista de bandejas permitidas.** El webhook de Chatwoot (o el agent bot) entrega a un solo bridge. En cuanto la cuenta tiene más de una bandeja, hay que habilitar explícitamente cuáles atiende el agente; sin la nueva en esa lista, el envío se rechaza y la conversación queda sin respuesta. Al sumar una bandeja, se agrega a la lista; no se crea un segundo webhook.
- **Guard de ventana de 24 h contra el último mensaje ENTRANTE.** WhatsApp solo admite texto libre dentro de las 24 h siguientes al último mensaje del usuario; fuera, solo plantilla aprobada. El guard se mide contra el último `incoming` de la conversación, no contra `last_activity_at` (que también avanza con los salientes) ni contra el turno del agente. Si no hay un entrante con fecha, falla cerrado; y fuera de ventana rechaza el envío en lugar de «enviar» algo que Meta no va a entregar.
- **Identidad por `contact_inbox.source_id` (BSUID).** Meta está migrando la identidad de WhatsApp de teléfono a BSUID (por ejemplo, `PE.<id>`): un contacto que solo tiene BSUID trae `user_id` sin `wa_id`, y Chatwoot lo guarda como `ContactInbox.source_id`, con `phone_number=null`. Si el agente tiene una lista de remitentes permitidos, va sobre ese `source_id` (BSUID o teléfono E.164), no sobre el teléfono. Responder a un contacto que solo tiene BSUID exige Chatwoot ≥ 4.18.

## Problemas conocidos
| Síntoma | Causa | Solución |
|---|---|---|
| `This number is already registered on WhatsApp` (#3441069) con un chip nuevo | Número reciclado por el operador que conserva la cuenta del dueño anterior | Instalar WhatsApp normal en el celular, verificar el número, *Ajustes → Cuenta → Eliminar cuenta*, desinstalar, esperar de 5 a 10 min y reintentar. No pasarlo a WhatsApp Business: eso activa la coexistencia |
| Chatwoot: `WABA phone numbers fetch failed … Unsupported get request. Object with ID '<waba>' does not exist` | El usuario del sistema tiene la *WhatsApp account* pero no la *Messaging account* | Asignar la *Messaging account* con Full control y **generar un token nuevo**: el anterior no ve la cuenta |
| Dos IDs para la misma cuenta | En la interfaz de 2026-11, *WhatsApp accounts* es un activo por número y *Messaging accounts* es la WABA que usa la API | Usar el *Messaging Account ID* |
| Chatwoot: `Webhook setup failed: Phone number webhook callback override failed … (#100) Before override the current callback uri, your app must be subscribed to receive messages` | Chatwoot intenta el override de callback a nivel de número antes de que la app tenga webhook con `messages` | La bandeja se crea igual. Configurar el webhook de la app (paso 5); el override deja de hacer falta |
| *Test* responde 200 pero los mensajes reales no llegan | App sin publicar: Meta solo envía webhooks de prueba | Publicar la app (paso 6) |
| Chatwoot pide los tres datos aunque se pegó el token | El campo quedó vacío al volver atrás en el asistente | Pegar de nuevo y comprobar que se vean caracteres ocultos |
| URL del webhook con dominio distinto del público | Chatwoot usa su URL interna de despliegue | Usar la URL tal como la copia Chatwoot |
| Respuestas que no llegan a contactos que solo tienen BSUID | Chatwoot < 4.18 | Subir de versión antes del alta |
| Cuentas de WhatsApp duplicadas en el portfolio | Restos de intentos anteriores | Usar la que tiene el número *Connected*; no borrar las otras durante el alta |
| No deja crear otro usuario del sistema Admin | Límite de Meta: uno cada 7 días | Un usuario Employee con Full control sobre la app y la WABA alcanza |
| El MCP dice *This business has a system user* y en Business settings no hay ninguno | El paso *System User token* de `onboarding_status` es solo informativo | Confiar en la pantalla de *System users* y crearlo |
| La pantalla final del asistente de Chatwoot muestra el verify token en claro | Diseño de Chatwoot | No capturarla ni copiarla fuera del campo de Meta; si se expuso, regenerarlo en la bandeja y pegarlo de nuevo en la app |
| No se guardó el token del usuario del sistema | Meta lo muestra una sola vez | *Revoke tokens* y *Generate token* de nuevo; pegar el nuevo en la bandeja (*Configuración → Actualizar Clave API*) y repetir la prueba de salida. Guardarlo en el gestor de contraseñas antes de cerrar la ventana |
| *Generate token*: «Someone else needs to approve request to generate an access token» | El portfolio exige que otro admin apruebe los tokens de usuario del sistema | Pedir a otro admin con Full control que apruebe en *Settings → Requests → Needs review*. Luego generar el token. El intento pendiente no emite un token, así que no hay nada que revocar |
| El número aparece *registered* en la Cloud API antes del alta, y el negocio dice que es nuevo | Alguien del negocio ya hizo el registro | Revisar en Business settings que el número tenga 0 partners y que *Connected apps* esté vacío, confirmar con el negocio y saltar el paso 2. Si hay un partner o una app de un BSP, es una migración: no seguir |
| La instancia de Chatwoot tiene varias cuentas | Por ejemplo, una cuenta de pruebas previa y otra nueva para el canal | Antes de crear la bandeja, confirmar con quien mantiene el bridge en qué cuenta escucha. Crear la bandeja ahí o pedirle que cambie la cuenta |
| En modo semiautomático, el agente ve el verify token | La pantalla final del asistente de Chatwoot lo muestra, y una captura o una lectura de la página lo arrastra | Antes de la pantalla final, el agente no hace capturas ni lee el texto de la página; la persona copia el token. Si el agente ya lo vio, anotarlo y regenerarlo si se copió a algún lugar |
| El token de *Try it out* deja de funcionar | Es temporal (24 h) y es del número de prueba | Usar solo el token del usuario del sistema |

## Verificación sin interfaz
En macOS, con el token en el portapapeles, este comando muestra la app, los permisos y los activos a los que tiene acceso, sin imprimir el token:
```bash
curl -s -G "https://graph.facebook.com/v21.0/debug_token" --data-urlencode "input_token=$(pbpaste)" --data-urlencode "access_token=$(pbpaste)" | python3 -m json.tool
```
En `granular_scopes`, los `target_ids` de `whatsapp_business_management` deben incluir el WABA ID.

## MCP de Meta: WhatsApp Business Tools (beta)
Servidor remoto `https://mcp.facebook.com/whatsapp_business_tools`. Usa OAuth con la cuenta de Meta de quien lo instala y actúa como esa persona. Requiere rol MANAGE en el portfolio y Admin en la app, así que sirve después del paso 1.
- **Útil para leer:** `whatsapp_biz_businesses`, `whatsapp_biz_accounts`, `whatsapp_biz_phone_numbers`, `whatsapp_biz_list_templates` y `whatsapp_biz_get_template`. Confirman IDs y estados sin capturas.
- **Útil para escribir, con aprobación caso por caso:** plantillas (`whatsapp_biz_create_template` y `whatsapp_biz_update_template`), `whatsapp_biz_subscribe_webhook`, `whatsapp_biz_verify_business`, `whatsapp_biz_configure_payments` y `whatsapp_biz_send_message`.
- **No recomendado:**
  - el registro del número (`whatsapp_biz_add_phone_number`, `whatsapp_biz_send_verification_code`, `whatsapp_biz_verify_phone_number` y `whatsapp_biz_register_phone_number`), porque requiere pasarle al agente el código SMS o el PIN;
  - `whatsapp_biz_configure_webhooks`, porque requiere pasarle el verify token.
- **No cubre:** crear apps o usuarios del sistema, publicar la app ni consultar el estado de entrega.
- **Ojo:** el paso *System User token* de `whatsapp_biz_onboarding_status` es genérico y no prueba que exista un usuario del sistema.

Fuente: https://developers.facebook.com/documentation/mcp/whatsapp-business-tools-mcp (leída el 2026-11-23). Es una beta: revisa la documentación vigente.

## Modos de alta: guiado y semiautomático
Hay dos maneras de repartir el trabajo entre la persona que hace el alta (dueña de las sesiones de Meta y Chatwoot) y un agente (Claude Code, Codex u otro). Al empezar se elige uno; si no hay preferencia, se usa el guiado.

- **Guiado.** La persona hace los clics en Meta y en Chatwoot y manda capturas. El agente le da un paso a la vez, con los valores exactos a pegar, revisa cada captura y anota los IDs.
- **Semiautomático.** El agente lee con el MCP de Meta y hace en el navegador los clics que no involucran secretos. La persona interviene solo en las pausas de la tabla.

**Requisitos del semiautomático** (si falta uno, se pasa a guiado):
- MCP de Meta instalado y autenticado por la persona (OAuth con su cuenta y rol MANAGE en el portfolio). Sirve a partir del paso 2, cuando la persona ya es Admin de la app.
- Navegador con las sesiones de Meta y de Chatwoot iniciadas por la persona.

**Reparto por paso:**
| Paso | Agente | Pausa de la persona |
|---|---|---|
| 1 Crear la app | Llena el formulario en el navegador | **OK en el chat** para crear la app y aceptar los términos de Meta |
| 2 Agregar el número | Llena nombre visible, categoría, país y zona horaria | **Escribe el código SMS** en la pantalla. Luego el agente confirma con `whatsapp_biz_phone_numbers` y anota los IDs |
| 3 Usuario del sistema | Crea el usuario y asigna la app y la *Messaging account* (con OK) | **Genera el token** y lo copia ella. El agente no mira ni lee la pantalla del token |
| 4 Bandeja en Chatwoot | Llena Phone number ID y WABA ID | **Pega el token** y hace clic en *Verificar detalles*. El agente sigue con el nombre de la bandeja y copia la URL del webhook |
| 5 Webhook de la app | Pega la URL de callback y suscribe `messages` | **Pega el verify token** y hace clic en *Verify and save* |
| 6 Publicar la app | Pone la URL de la política, la categoría y el ícono | **OK en el chat** para publicar |
| 7 Prueba de entrada | Revisa en Chatwoot que entró la conversación | **Escribe desde su celular** |
| 8 Prueba de salida | Responde desde Chatwoot (con OK, porque es un mensaje en nombre del negocio) y revisa `delivered` en Chatwoot; el MCP no muestra el estado de entrega | — |

**Reglas del semiautomático:**
- Cada acción de escritura (crear, asignar, publicar, suscribir, enviar) se anuncia antes y espera el OK de la persona en el chat, una por una. El OK de un paso no cubre el siguiente.
- Para leer estados e IDs, el agente usa el MCP o el árbol de la página antes que capturas.
- El agente **nunca** escribe en un campo un token, un PIN, un código SMS ni una contraseña. Si una pantalla los pide, para y le pasa el control a la persona. Por eso no usa las herramientas del MCP marcadas como «No recomendado» arriba.
- Si Meta muestra una pantalla distinta de este runbook, un CAPTCHA o una verificación de identidad, el agente para y le pasa el control a la persona.
- El agente lleva un registro de qué hizo cada uno en cada paso.
