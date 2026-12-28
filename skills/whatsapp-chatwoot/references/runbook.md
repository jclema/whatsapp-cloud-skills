# Conectar a Chatwoot un número de la WhatsApp Cloud API

Runbook para conectar a una bandeja de Chatwoot un número que ya está dado de alta en la Cloud API de Meta. Sale de varias conexiones reales hechas en noviembre de 2026, con Chatwoot 4.18 y 4.19.

Las interfaces de Meta y de Chatwoot cambian: ante una diferencia, confía en lo que muestra la pantalla y actualiza este documento.

## Principios
- **Verificado ≠ configurado.** El canal funciona solo cuando un mensaje real entra a Chatwoot y una respuesta real llega como `delivered`.
- **Ningún secreto en repos, tickets ni chats.** El token del usuario del sistema y el verify token los copia la persona directamente en su destino.
- **Bandeja el día del corte, nunca antes si otro proveedor (BSP) atiende el número.** Crear la bandeja en Chatwoot no es inocuo: en 4.19.1 dispara `POST /{waba_id}/subscribed_apps`, el override del callback del número (`POST /{phone_number_id}`) y, si el número no está conectado, `POST /register`. Si el número lo atiende otro BSP, eso redirige su webhook mientras ese proveedor sigue en producción. En ese caso la bandeja se crea como primer paso del día del cambio, nunca en pruebas previas: revertir `register` exige `deregister` y volver a registrar en el BSP anterior, y esa decisión es del negocio.

## Prerrequisitos
1. **Alta en Meta hecha hasta el usuario del sistema:** app, número verificado, Phone number ID, WABA ID (*Messaging Account ID*) y token permanente del usuario del sistema con los permisos `whatsapp_business_messaging` y `whatsapp_business_management`.
2. **Chatwoot ≥ 4.18.** Con versiones anteriores, las respuestas a contactos que solo tienen BSUID no se entregan.
3. **Permiso de administrador** en la cuenta de Chatwoot donde va la bandeja.
4. **Para publicar la app de Meta**, si todavía no está en modo *Live*: una URL pública con la política de privacidad del negocio, la categoría y un ícono.

## Pasos
| # | Paso | Dónde |
|---|---|---|
| 1 | **Bandeja en Chatwoot.** Ajustes → Entradas → Añadir → WhatsApp → *Nube de WhatsApp* (asistente manual) → Phone number ID, WABA ID y token → *Verificar detalles* → nombre de la bandeja. Copiar la URL del webhook con el botón *Copiar*. El verify token está en la configuración de la bandeja | Chatwoot |
| 2 | **Webhook de la app de Meta.** Production setup → *Configure Webhooks* → URL de callback y verify token de la bandeja → *Verify and save*. En *Webhook fields*, revisar que `messages` esté suscrito: desde 2026-11 Meta lo suscribe solo al guardar el webhook; si no está, suscribirlo. Probar con *Test* en `messages` → *Send to server*: debe responder 200 | developers.facebook.com |
| 3 | **App publicada.** Confirmar que la app está en modo *Live*. Si no: App settings → Basic → Privacy Policy URL, categoría e ícono → guardar → interruptor *App Mode* a *Live*. Sin publicar, Meta solo envía webhooks de prueba | App de Meta |
| 4 | **Prueba de entrada.** Escribir al número desde un celular y ver el mensaje en la bandeja | Canal real |
| 5 | **Prueba de salida.** Responder a mano desde Chatwoot y comprobar `delivered`, si se puede también con un contacto que solo tenga BSUID | Canal real |
| 6 | **Conectar un agente** (si aplica). Ver «Conectar un agente» | Instancia |
| 7 | **Cierre.** Revocar los tokens que fallaron y registrar la operación | Registro |

## Conectar un agente
Lo que hay que tener en cuenta para que un agente (un bot que responde por Chatwoot) atienda la bandeja nueva.

- **Un webhook de cuenta para todas las bandejas, y una lista de bandejas permitidas.** El webhook de Chatwoot (o el agent bot) entrega a un solo servicio. En cuanto la cuenta tiene más de una bandeja, hay que habilitar explícitamente cuáles atiende el agente; sin la nueva en esa lista, el envío se rechaza y la conversación queda sin respuesta. Al sumar una bandeja, se agrega a la lista; no se crea un segundo webhook.
- **Guard de ventana de 24 h contra el último mensaje ENTRANTE.** WhatsApp solo admite texto libre dentro de las 24 h siguientes al último mensaje del usuario; fuera, solo plantilla aprobada. El guard se mide contra el último `incoming` de la conversación, no contra `last_activity_at` (que también avanza con los salientes) ni contra el turno del agente. Si no hay un entrante con fecha, falla cerrado; y fuera de ventana rechaza el envío en lugar de «enviar» algo que Meta no va a entregar.
- **Identidad por `contact_inbox.source_id` (BSUID).** Meta está migrando la identidad de WhatsApp de teléfono a BSUID (por ejemplo, `PE.<id>`): un contacto que solo tiene BSUID trae `user_id` sin `wa_id`, y Chatwoot lo guarda como `ContactInbox.source_id`, con `phone_number=null`. Si el agente tiene una lista de remitentes permitidos, va sobre ese `source_id` (BSUID o teléfono E.164), no sobre el teléfono. Responder a un contacto que solo tiene BSUID exige Chatwoot ≥ 4.18.
- **Formato y audios.** WhatsApp no muestra Markdown como un chat web (sin tablas ni encabezados) y los usuarios mandan audios: el agente tiene que saber qué hacer con ambos.

## Problemas conocidos
| Síntoma | Causa | Solución |
|---|---|---|
| Chatwoot: `WABA phone numbers fetch failed … Unsupported get request. Object with ID '<waba>' does not exist` | El usuario del sistema tiene la *WhatsApp account* pero no la *Messaging account* | En Meta, asignar la *Messaging account* con Full control y **generar un token nuevo**: el anterior no ve la cuenta |
| Chatwoot rechaza el WABA ID | En la interfaz de Meta de 2026-11 hay dos IDs: *WhatsApp accounts* es un activo por número y *Messaging accounts* es la WABA que usa la API | Usar el *Messaging Account ID* |
| Chatwoot: `Webhook setup failed: Phone number webhook callback override failed … (#100) Before override the current callback uri, your app must be subscribed to receive messages` | Chatwoot intenta el override de callback a nivel de número antes de que la app tenga webhook con `messages` | La bandeja se crea igual. Configurar el webhook de la app (paso 2); el override deja de hacer falta |
| *Test* responde 200 pero los mensajes reales no llegan | App sin publicar: Meta solo envía webhooks de prueba | Publicar la app (paso 3) |
| Chatwoot pide los tres datos aunque se pegó el token | El campo quedó vacío al volver atrás en el asistente | Pegar de nuevo y comprobar que se vean caracteres ocultos |
| URL del webhook con dominio distinto del público | Chatwoot usa su URL interna de despliegue | Usar la URL tal como la copia Chatwoot |
| Respuestas que no llegan a contactos que solo tienen BSUID | Chatwoot < 4.18 | Subir de versión antes de conectar |
| La pantalla final del asistente de Chatwoot muestra el verify token en claro | Diseño de Chatwoot | No capturarla ni copiarla fuera del campo de Meta; si se expuso, regenerarlo en la bandeja y pegarlo de nuevo en la app |
| Hay que cambiar el token (se perdió o se revocó) | Meta lo muestra una sola vez | En Meta, *Revoke tokens* y *Generate token*; pegar el nuevo en la bandeja (*Configuración → Actualizar Clave API*) y repetir la prueba de salida. Si otro servicio usa el mismo token, revocarlo lo deja sin enviar: actualizarlo ahí también |
| La instancia de Chatwoot tiene varias cuentas | Por ejemplo, una cuenta de pruebas previa y otra nueva para el canal | Antes de crear la bandeja, confirmar con quien mantiene el agente en qué cuenta escucha. Crear la bandeja ahí o pedirle que cambie la cuenta |
| En modo semiautomático, el agente ve el verify token | La pantalla final del asistente de Chatwoot lo muestra, y una captura o una lectura de la página lo arrastra | Antes de la pantalla final, el agente no hace capturas ni lee el texto de la página; la persona copia el token. Si el agente ya lo vio, anotarlo y regenerarlo si se copió a algún lugar |

## Modos
Hay dos maneras de repartir el trabajo entre la persona (dueña de las sesiones de Meta y Chatwoot) y un agente (Claude Code, Codex u otro). Si no hay preferencia, se usa el guiado.

- **Guiado.** La persona hace los clics y manda capturas. El agente le da un paso a la vez, con los valores exactos a pegar, y revisa cada captura.
- **Semiautomático.** El agente hace en el navegador los clics que no involucran secretos. Requiere un navegador con las sesiones de Meta y de Chatwoot iniciadas por la persona, que el agente pueda manejar. Si falta, se pasa a guiado.

**Reparto por paso en semiautomático:**
| Paso | Agente | Pausa de la persona |
|---|---|---|
| 1 Bandeja en Chatwoot | Llena Phone number ID y WABA ID | **Pega el token** y hace clic en *Verificar detalles*. El agente sigue con el nombre de la bandeja y copia la URL del webhook |
| 2 Webhook de la app | Pega la URL de callback y suscribe `messages` | **Pega el verify token** y hace clic en *Verify and save* |
| 3 App publicada | Revisa el modo de la app | **OK en el chat** si hay que publicarla |
| 4 Prueba de entrada | Revisa en Chatwoot que entró la conversación | **Escribe desde su celular** |
| 5 Prueba de salida | Responde desde Chatwoot (con OK, porque es un mensaje en nombre del negocio) y revisa `delivered` | Confirma que le llegó |

**Reglas del semiautomático:**
- Cada acción de escritura (crear, guardar, publicar, suscribir, enviar) se anuncia antes y espera el OK de la persona en el chat, una por una. El OK de un paso no cubre el siguiente.
- El agente **nunca** escribe en un campo un token ni una contraseña. Si una pantalla los pide, para y le pasa el control a la persona.
- Si aparece una pantalla distinta de este runbook, un CAPTCHA o una verificación de identidad, el agente para y le pasa el control a la persona.
- El agente lleva un registro de qué hizo cada uno en cada paso.
