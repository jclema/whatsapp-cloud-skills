---
name: whatsapp-cloud-api
description: Da de alta un número de WhatsApp en la Cloud API de Meta (la API oficial), sin depender de ninguna bandeja ni CRM. Cubre crear la app de Meta, agregar y verificar el número, crear el usuario del sistema y su token permanente, configurar el webhook, publicar la app y probar un envío real. Funciona en modo guiado (la persona hace los clics y manda capturas) o semiautomático (el agente usa el MCP de Meta y el navegador, y la persona solo pone login, código SMS y tokens). Úsalo cuando alguien quiera su número en la API oficial de WhatsApp, sea para conectarlo después a Chatwoot, a otro CRM o a su propio servidor.
---

# whatsapp-cloud-api

Guía el alta del número de WhatsApp de un negocio en la Cloud API de Meta, de principio a fin. Al terminar, el negocio tiene una app publicada, un número conectado, un token permanente y un envío real comprobado. A dónde llegan los mensajes (Chatwoot, otro CRM, un servidor propio) es decisión de la persona y no cambia el alta.

**Los pasos técnicos y las trampas están en `references/runbook.md`.** Léelo completo antes de empezar. Si en el alta aparece algo nuevo (una pantalla distinta o un error que no está en «Problemas conocidos»), anótalo y propón agregarlo al runbook.

## Reglas
- **El negocio es dueño de todo:** la app, la cuenta de WhatsApp (WABA) y el número van en el **portfolio de Meta del negocio**. Quien hace el alta entra como administrador.
- **Credenciales:** el token del usuario del sistema, el verify token, el App Secret, el PIN y los códigos SMS **nunca pasan por ti**. La persona los pega directo donde van y guarda el token en su gestor de contraseñas. Pídele que los tape en las capturas.
- **Los IDs no son secretos** (App ID, WABA ID, Phone number ID): anótalos en el registro del alta.
- **MCP de Meta (`whatsapp_biz`)**, si está instalado: las herramientas de lectura se usan libremente; las de escritura necesitan el OK de la persona para cada acción. El runbook dice cuáles usar y cuáles no.
- **Ningún mensaje a personas reales sin OK:** la prueba de envío se anuncia antes y va solo al celular de la persona.

## Modos
Guiado o semiautomático. La descripción, los requisitos, el reparto por paso y las reglas están en la sección **«Modos de alta»** del runbook.

- Pregunta el modo al inicio; si la persona no dice, usa el guiado.
- En semiautomático, usa el navegador donde la persona ya inició sesión en Meta.
- Si falta un requisito del semiautomático, avísale y pasa a guiado.

## Paso 0 — Preguntas antes de abrir Meta
1. **Negocio:** qué negocio es y dónde se va a registrar el alta.
2. **Número:**
   - ¿chip nuevo?, ¿ya tiene una cuenta de WhatsApp?;
   - ¿debe seguir funcionando en la app WhatsApp Business (coexistencia)?;
   - ¿viene de otro proveedor (migración)?
   - Coexistencia y migración son otras rutas: este skill no las cubre. Dilo y no sigas por esta.
   - Pide que revisen que el chip no sea un número reciclado por el operador.
3. **Portfolio de Meta del negocio:** que la persona tenga acceso total y saber si está verificado.
4. **Destino de los mensajes** (define el paso del webhook):
   - **Chatwoot:** el webhook lo da la bandeja. Haz los pasos 1 a 3 aquí, sigue con el skill `whatsapp-chatwoot` y vuelve para publicar la app.
   - **Otro CRM o plataforma:** esa plataforma da la URL del webhook y su verify token; sigue su documentación para ese paso.
   - **Servidor propio:** la persona necesita un endpoint HTTPS que responda la verificación de Meta (ver «Webhook» en el runbook).
   - **Todavía no sabe:** el alta se puede completar sin webhook. Se puede enviar, pero los mensajes entrantes no se ven en ningún lado hasta configurarlo.
5. **Nombre visible** (relacionado con la marca), categoría y logo.
6. **Política de privacidad:** hace falta una URL pública para publicar la app. Si el negocio no tiene, usa `references/politica-privacidad-plantilla.md`: pide la razón social, el número de identificación tributaria, la dirección y un correo. El negocio la revisa (se publica a su nombre) y solo se publica cuando ya no quedan corchetes.

## Durante el alta
- Abre un registro del alta (un archivo Markdown) con la tabla de pasos del runbook, una columna «Hecho» y una sección de IDs. Actualízalo después de cada paso.
- En semiautomático, anota qué hizo cada uno en cada paso (tú o la persona).
- Sigue el orden del runbook: app → número → usuario del sistema (con la **Messaging account**) → webhook → publicar → prueba de envío.
- Ante un error, búscalo primero en «Problemas conocidos» del runbook.

## Cierre
1. Registro del alta con los IDs y el resultado de la prueba. Distingue lo verificado con un mensaje real de lo que solo se configuró.
2. Recuérdale a la persona: guardar el token en su gestor de contraseñas, revocar los tokens que fallaron y pedir la verificación del portfolio si aparece como *Unverified*.
3. **Siguiente paso, según el caso:**
   - conectar el número a Chatwoot → skill `whatsapp-chatwoot`;
   - escribirle primero a las personas (recordatorios, citas, avisos) → skill `whatsapp-templates`, que diseña las plantillas en categoría Utilidad y el motor de envíos para la ventana de 24 h.
