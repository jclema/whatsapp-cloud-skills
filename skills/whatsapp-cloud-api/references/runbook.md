# Alta de un número en la WhatsApp Cloud API de Meta

Runbook para dar de alta el número de WhatsApp de un negocio en la Cloud API de Meta. Sale de varias altas reales hechas en noviembre de 2026. Termina cuando el número envía un mensaje real; conectar una bandeja o un agente es un paso aparte.

La interfaz de Meta corresponde a noviembre de 2026 y cambia seguido: ante una diferencia, confía en lo que muestra la pantalla y actualiza este documento.

**De dónde sale cada parte.** Los pasos 1 a 3 y 5 se hicieron varias veces tal como están aquí. En esas altas el webhook y las pruebas se hicieron con Chatwoot. Las partes para quien no usa Chatwoot (el webhook hacia un servidor propio, el registro manual del número y la prueba con `curl`) siguen la documentación de Meta y están marcadas con **(según documentación)**: confírmalas con la documentación vigente si algo no coincide.

## Principios
- **El negocio es dueño de todo.** La app de Meta, la cuenta de WhatsApp (WABA) y el número van en el **portfolio de Meta del negocio**, nunca en el de quien implementa. Quien implementa entra como administrador.
- **Ningún secreto en repos, tickets ni chats.** El token del usuario del sistema, el verify token del webhook, el App Secret, el PIN de dos pasos y los códigos SMS los copia la persona que hace el alta directamente en su destino. El token vive en un gestor de contraseñas o de secretos.
- **Los IDs no son secretos:** App ID, WABA ID, Phone number ID, ID del usuario del sistema y del portfolio. Se anotan en el registro del alta.
- **Verificado ≠ configurado.** El alta está hecha solo cuando un mensaje real llega a un celular.
- **Si otro proveedor (BSP) atiende hoy el número, no es un alta: es una migración.** Registrar el número o cambiar su webhook lo desconecta del proveedor actual mientras sigue en producción. No sigas por este runbook.

## Prerrequisitos
1. **Número:** chip sin cuenta de WhatsApp. Si tiene una y se puede borrar, se elimina desde el celular antes de empezar. Si debe seguir en la app WhatsApp Business, es **coexistencia** (otra ruta, no cubierta aquí). Si viene de otro proveedor, es una **migración** (otra ruta).
2. **Portfolio de Meta del negocio** con acceso total para quien hace el alta. Si no está verificado, se puede seguir, con límites más bajos de conversaciones iniciadas por el negocio y de números (revisa los vigentes en la documentación de Meta).
3. **Nombre visible** relacionado con la marca (Meta puede rechazar un nombre que sea solo el del agente), categoría, zona horaria y logo de 1024×1024.
4. **URL pública de política de privacidad**, que hace falta para publicar la app. Si el negocio no tiene, se arma con `politica-privacidad-plantilla.md`.

## Pasos
Antes del paso 1, si el MCP de Meta está instalado y la persona ya tiene acceso al portfolio, corre `whatsapp_biz_businesses` y `whatsapp_biz_phone_numbers` sobre el portfolio del negocio: puede que la app o el número ya existan, y en ese caso se empieza en el primer paso pendiente.

| # | Paso | Dónde |
|---|---|---|
| 1 | **Crear la app.** Mis apps → Crear app → caso de uso *Connect with customers through WhatsApp* → portfolio **del negocio** → aceptar términos. Integración: *Integrate with API* | developers.facebook.com |
| 2 | **Agregar el número.** Use cases → Connect on WhatsApp → *Step 2. Production setup* → *Register your WhatsApp phone number* → Add phone number: nombre visible, categoría, país, zona horaria y verificación por SMS. Anotar el **Messaging Account ID** (es la WABA) y el **Phone Number ID**. No usar el número de prueba +1 555 ni su cuenta. Al terminar, revisar el estado del número (ver «Estado del número») | App |
| 3 | **Usuario del sistema y token.** Business settings → Users → System users → Add. Asignarle con Full control **la app** y **la *Messaging account*** (Accounts → Messaging accounts → cuenta → Assign people). La primera vez que se agrega un usuario del sistema en el portfolio, Meta pide aceptar su política de no discriminación: es aceptar términos, así que lo aprueba quien hace el alta. Después, Generate token: la app, vencimiento *Never*, permisos `whatsapp_business_messaging` y `whatsapp_business_management`. Meta muestra el token una sola vez: guardarlo en el gestor de contraseñas antes de cerrar la ventana | business.facebook.com |
| 4 | **Webhook.** Depende del destino de los mensajes (ver «Webhook»). Con Chatwoot, este paso lo hace el skill `whatsapp-chatwoot`. Sin destino todavía, se salta | App |
| 5 | **Publicar la app.** App settings → Basic → Privacy Policy URL, categoría e ícono → guardar → interruptor *App Mode* a *Live*. La etiqueta puede seguir diciendo «Development» unos segundos: confirmar con `whatsapp_biz_onboarding_status` (*App published: done*). Sin publicar, Meta solo envía webhooks de prueba | App |
| 6 | **Prueba de envío.** Ver «Prueba de envío» | Canal real |
| 7 | **Cierre.** Token en el gestor de contraseñas, revocar los tokens que fallaron, registrar la operación y pedir la verificación del portfolio si falta | Registro |

## Estado del número
Después del paso 2, confirma que el número quedó conectado: en WhatsApp Manager debe aparecer como *Connected*, o `whatsapp_biz_phone_numbers` debe listarlo como `linked`.

- **Conectado:** sigue con el paso 3.
- **Verificado pero sin registrar** (aparece como pendiente) **(según documentación)**: falta registrarlo en la Cloud API con el PIN de 6 dígitos de la verificación en dos pasos. Si el número ya tiene uno, va ese; si no, la persona elige uno y lo guarda en el gestor de contraseñas. El PIN es un secreto: lo escribe la persona, no el agente. Si el número va a Chatwoot, no hace falta: Chatwoot lo registra al crear la bandeja. Si no, después del paso 3 y con el token en el portapapeles, la persona corre en macOS:
  ```bash
  printf 'PIN de 6 dígitos: '; read -s PIN; echo; curl -s -X POST "https://graph.facebook.com/v21.0/<PHONE_NUMBER_ID>/register" -H "Authorization: Bearer $(pbpaste)" -d messaging_product=whatsapp -d pin="$PIN"; unset PIN
  ```
  Debe responder `{"success":true}`.

## Webhook
El webhook es la URL a la que Meta manda los mensajes que recibe el número. Se configura en la app: *Production setup → Configure Webhooks* → URL de callback y verify token → *Verify and save*. En *Webhook fields*, revisar que `messages` esté suscrito: desde 2026-11 Meta lo suscribe solo al guardar el webhook; si no está, suscribirlo. Probar con *Test* en `messages` → *Send to server*: debe responder 200.

De dónde salen la URL y el verify token:
- **Chatwoot:** de la bandeja. Lo hace el skill `whatsapp-chatwoot`.
- **Otro CRM o plataforma:** de su pantalla de configuración de WhatsApp. Sigue su documentación.
- **Servidor propio (según documentación):** el endpoint debe ser HTTPS con un certificado válido y cumplir dos cosas:
  - responder al `GET` de verificación: Meta manda `hub.mode=subscribe`, `hub.verify_token` y `hub.challenge`; si el token coincide con el que eligió la persona, se responde 200 con el valor de `hub.challenge` como texto;
  - responder 200 rápido a cada `POST` con mensajes y procesarlos después. Conviene validar la firma `X-Hub-Signature-256` con el App Secret.

  El verify token lo inventa la persona (una cadena larga al azar) y lo pega ella en su servidor y en Meta.
- **Sin destino todavía:** se salta. El número puede enviar, pero lo que le escriban no se ve en ningún lado hasta configurarlo.

## Prueba de envío
La prueba es real: un mensaje que llega a un celular. Va solo al celular de la persona que hace el alta, y con su OK.

1. La persona le escribe «hola» al número nuevo desde su celular. Eso abre la ventana de 24 h, dentro de la cual se puede responder con texto libre sin plantilla. Si hay webhook, el mensaje debe llegar al destino.
2. Se envía la respuesta por una de estas vías:
   - **Con el MCP:** `whatsapp_biz_send_message`, con el OK de la persona para ese envío.
   - **Con `curl` (según documentación)**, en macOS y con el token en el portapapeles (no lo imprime). El destinatario va en formato internacional, sin `+` ni espacios:
     ```bash
     curl -s -X POST "https://graph.facebook.com/v21.0/<PHONE_NUMBER_ID>/messages" -H "Authorization: Bearer $(pbpaste)" -H "Content-Type: application/json" -d '{"messaging_product":"whatsapp","to":"<CELULAR_DE_PRUEBA>","type":"text","text":{"body":"Prueba de la Cloud API"}}'
     ```
   - **Con Chatwoot u otra plataforma:** respondiendo desde ahí.
3. El alta está comprobada cuando el mensaje **llega al celular**. Una respuesta con un `id` de mensaje solo dice que Meta lo aceptó, no que se entregó.

Para escribirle a alguien que no escribió primero, o después de 24 h, hacen falta una plantilla aprobada y un método de pago en la cuenta de WhatsApp (ver el skill `whatsapp-templates`).

## Problemas conocidos
| Síntoma | Causa | Solución |
|---|---|---|
| `This number is already registered on WhatsApp` (#3441069) con un chip nuevo | Número reciclado por el operador que conserva la cuenta del dueño anterior | Instalar WhatsApp normal en el celular, verificar el número, *Ajustes → Cuenta → Eliminar cuenta*, desinstalar, esperar de 5 a 10 min y reintentar. No pasarlo a WhatsApp Business: eso activa la coexistencia |
| Un token «no ve» la cuenta: `Unsupported get request. Object with ID '<waba>' does not exist` | El usuario del sistema tiene la *WhatsApp account* pero no la *Messaging account* | Asignar la *Messaging account* con Full control y **generar un token nuevo**: el anterior no ve la cuenta |
| Dos IDs para la misma cuenta | En la interfaz de 2026-11, *WhatsApp accounts* es un activo por número y *Messaging accounts* es la WABA que usa la API | Usar el *Messaging Account ID* |
| *Test* del webhook responde 200 pero los mensajes reales no llegan | App sin publicar: Meta solo envía webhooks de prueba | Publicar la app (paso 5) |
| Cuentas de WhatsApp duplicadas en el portfolio | Restos de intentos anteriores | Usar la que tiene el número *Connected*; no borrar las otras durante el alta |
| No deja crear otro usuario del sistema Admin | Límite de Meta: uno cada 7 días | Un usuario Employee con Full control sobre la app y la WABA alcanza |
| El MCP dice *This business has a system user* y en Business settings no hay ninguno | El paso *System User token* de `onboarding_status` es solo informativo | Confiar en la pantalla de *System users* y crearlo |
| No se guardó el token del usuario del sistema | Meta lo muestra una sola vez | *Revoke tokens* y *Generate token* de nuevo; pegar el nuevo donde se use y repetir la prueba de envío |
| *Generate token*: «Someone else needs to approve request to generate an access token» | El portfolio exige que otro admin apruebe los tokens de usuario del sistema | Pedir a otro admin con Full control que apruebe en *Settings → Requests → Needs review*. Luego generar el token. El intento pendiente no emite un token, así que no hay nada que revocar |
| El número aparece *registered* en la Cloud API antes del alta, y el negocio dice que es nuevo | Alguien del negocio ya hizo el registro | Revisar en Business settings que el número tenga 0 partners y que *Connected apps* esté vacío, confirmar con el negocio y saltar el paso 2. Si hay un partner o una app de un BSP, es una migración: no seguir |
| Con servidor propio, el webhook se verificó y la app está publicada, pero los mensajes reales no llegan **(según documentación)** | La app no está suscrita a la cuenta de WhatsApp (con Chatwoot, la bandeja hace esa suscripción) | Revisar `GET /{waba_id}/subscribed_apps` con el token; si la app no aparece, suscribirla con `POST /{waba_id}/subscribed_apps` o con `whatsapp_biz_subscribe_webhook` (con OK) |
| Hay que cambiar un token que ya está en uso | Se expuso o se perdió | Antes de revocar, revisar qué servicios lo usan: revocarlo los deja sin enviar. Generar el nuevo, pegarlo en cada servicio, probar un envío real y recién entonces revocar el anterior |
| El token de *Try it out* deja de funcionar | Es temporal (24 h) y es del número de prueba | Usar solo el token del usuario del sistema |

## Verificación del token sin interfaz
En macOS, con el token en el portapapeles, este comando muestra la app, los permisos y los activos a los que tiene acceso, sin imprimir el token:
```bash
curl -s -G "https://graph.facebook.com/v21.0/debug_token" --data-urlencode "input_token=$(pbpaste)" --data-urlencode "access_token=$(pbpaste)" | python3 -m json.tool
```
En `granular_scopes`, los `target_ids` de `whatsapp_business_management` deben incluir el WABA ID.

## MCP de Meta: WhatsApp Business Tools (beta)
Servidor remoto `https://mcp.facebook.com/whatsapp_business_tools`. Usa OAuth con la cuenta de Meta de quien lo instala y actúa como esa persona. Requiere rol MANAGE en el portfolio y Admin en la app, así que sirve después del paso 1. Es opcional: el modo guiado no lo necesita.
- **Útil para leer:** `whatsapp_biz_businesses`, `whatsapp_biz_accounts`, `whatsapp_biz_phone_numbers`, `whatsapp_biz_onboarding_status`, `whatsapp_biz_list_templates` y `whatsapp_biz_get_template`. Confirman IDs y estados sin capturas.
- **Útil para escribir, con aprobación caso por caso:** plantillas (`whatsapp_biz_create_template` y `whatsapp_biz_update_template`), `whatsapp_biz_subscribe_webhook`, `whatsapp_biz_verify_business`, `whatsapp_biz_configure_payments` y `whatsapp_biz_send_message`.
- **No recomendado:**
  - el registro del número (`whatsapp_biz_add_phone_number`, `whatsapp_biz_send_verification_code`, `whatsapp_biz_verify_phone_number` y `whatsapp_biz_register_phone_number`), porque requiere pasarle al agente el código SMS o el PIN;
  - `whatsapp_biz_configure_webhooks`, porque requiere pasarle el verify token.
- **No cubre:** crear apps o usuarios del sistema, publicar la app ni consultar el estado de entrega.
- **Ojo:** el paso *System User token* de `whatsapp_biz_onboarding_status` es genérico y no prueba que exista un usuario del sistema.

Fuente: https://developers.facebook.com/documentation/mcp/whatsapp-business-tools-mcp (leída el 2026-11-23). Es una beta: revisa la documentación vigente.

## Modos de alta
Hay dos maneras de repartir el trabajo entre la persona que hace el alta (dueña de la sesión de Meta) y un agente (Claude Code, Codex u otro). Al empezar se elige uno; si no hay preferencia, se usa el guiado.

- **Guiado.** La persona hace los clics en Meta y manda capturas. El agente le da un paso a la vez, con los valores exactos a pegar, revisa cada captura y anota los IDs.
- **Semiautomático.** El agente lee con el MCP de Meta y hace en el navegador los clics que no involucran secretos. La persona interviene solo en las pausas de la tabla.

**Requisitos del semiautomático** (si falta uno, se pasa a guiado):
- MCP de Meta instalado y autenticado por la persona (OAuth con su cuenta y rol MANAGE en el portfolio). Sirve a partir del paso 2, cuando la persona ya es Admin de la app.
- Navegador con la sesión de Meta iniciada por la persona, que el agente pueda manejar.

**Reparto por paso:**
| Paso | Agente | Pausa de la persona |
|---|---|---|
| 1 Crear la app | Llena el formulario en el navegador | **OK en el chat** para crear la app y aceptar los términos de Meta |
| 2 Agregar el número | Llena nombre visible, categoría, país y zona horaria | **Escribe el código SMS** en la pantalla. Luego el agente confirma con `whatsapp_biz_phone_numbers` y anota los IDs |
| 3 Usuario del sistema | Crea el usuario y asigna la app y la *Messaging account* (con OK) | **Genera el token** y lo copia ella. El agente no mira ni lee la pantalla del token |
| 4 Webhook | Pega la URL de callback y suscribe `messages` | **Pega el verify token** y hace clic en *Verify and save* |
| 5 Publicar la app | Pone la URL de la política, la categoría y el ícono | **OK en el chat** para publicar |
| 6 Prueba de envío | Envía la respuesta con el MCP (con OK) | **Escribe desde su celular** y confirma que le llegó la respuesta. Si se usa `curl`, lo corre ella |

**Reglas del semiautomático:**
- Cada acción de escritura (crear, asignar, publicar, suscribir, enviar) se anuncia antes y espera el OK de la persona en el chat, una por una. El OK de un paso no cubre el siguiente.
- Para leer estados e IDs, el agente usa el MCP o el árbol de la página antes que capturas.
- El agente **nunca** escribe en un campo un token, un PIN, un código SMS ni una contraseña. Si una pantalla los pide, para y le pasa el control a la persona. Por eso no usa las herramientas del MCP marcadas como «No recomendado» arriba.
- Si Meta muestra una pantalla distinta de este runbook, un CAPTCHA o una verificación de identidad, el agente para y le pasa el control a la persona.
- El agente lleva un registro de qué hizo cada uno en cada paso.
