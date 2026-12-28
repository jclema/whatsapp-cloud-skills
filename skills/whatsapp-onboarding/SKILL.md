---
name: whatsapp-onboarding
description: Da de alta un número de WhatsApp en la Cloud API de Meta y lo conecta a una bandeja de Chatwoot, en modo guiado (la persona hace los clics y manda capturas) o semiautomático (el agente usa el MCP de Meta y el navegador, y la persona solo pone login, código SMS, tokens y la prueba desde el celular). Úsalo cuando un negocio necesite su agente o su atención en WhatsApp: número nuevo, app de Meta, usuario del sistema y token, bandeja WhatsApp Cloud, webhook, publicar la app y prueba de punta a punta.
---

# whatsapp-onboarding

Guía el alta del número de WhatsApp de un negocio en la Cloud API de Meta y su conexión a Chatwoot, de principio a fin.

**Los pasos técnicos y las trampas están en `references/runbook.md`.** Léelo completo antes de empezar. Si en el alta aparece algo nuevo (una pantalla distinta o un error que no está en «Problemas conocidos»), anótalo y propón agregarlo al runbook.

## Reglas
- **El negocio es dueño de todo:** la app, la cuenta de WhatsApp (WABA) y el número van en el **portfolio de Meta del negocio**. Quien hace el alta entra como administrador.
- **Modo:** guiado o semiautomático (ver «Modos»).
- **Credenciales:** el token del usuario del sistema, el verify token, el PIN y los códigos SMS **nunca pasan por ti**. La persona los pega directo donde van y guarda el token en su gestor de contraseñas. Pídele que tape el verify token en las capturas.
- **Los IDs no son secretos** (App ID, WABA ID, Phone number ID): anótalos en el registro del alta.
- **MCP de Meta (`whatsapp_biz`)**, si está instalado: las herramientas de lectura se usan libremente; las de escritura necesitan el OK de la persona para cada acción. El runbook dice cuáles usar y cuáles no.
- **Ningún mensaje a personas reales sin OK:** la prueba de salida se anuncia antes de enviarla.

## Modos
Guiado o semiautomático. La descripción, los requisitos, el reparto por paso y las reglas de cada uno están en la sección **«Modos de alta: guiado y semiautomático»** del runbook.

- Pregunta el modo al inicio; si la persona no dice, usa el guiado.
- En semiautomático, usa el navegador donde la persona ya inició sesión en Meta y en Chatwoot.
- Si falta un requisito del semiautomático, avísale y pasa a guiado.

## Paso 0 — Preguntas antes de abrir Meta
1. **Negocio y uso:** qué negocio es, quién va a atender el número (un agente, personas o ambos) y dónde se va a registrar el alta.
2. **Número:**
   - ¿chip nuevo?, ¿ya tiene una cuenta de WhatsApp?;
   - ¿debe seguir funcionando en la app WhatsApp Business (coexistencia)?;
   - ¿viene de otro proveedor (migración)?
   - Coexistencia y migración son otras rutas: este skill no las cubre. Dilo y no sigas por esta.
   - Pide que revisen que el chip no sea un número reciclado por el operador.
3. **Portfolio de Meta del negocio:** que la persona tenga acceso total y saber si está verificado.
4. **Chatwoot:** URL, versión ≥ 4.18 y quién crea la bandeja.
5. **Nombre visible** (relacionado con la marca), categoría y logo.
6. **Política de privacidad:** hace falta una URL pública para publicar la app. Si el negocio no tiene, usa `references/politica-privacidad-plantilla.md`: pide la razón social, el número de identificación tributaria, la dirección y un correo. El negocio la revisa (se publica a su nombre) y solo se publica cuando ya no quedan corchetes.

## Durante el alta
- Abre un registro del alta (un archivo Markdown) con la tabla de pasos del runbook, una columna «Hecho» y una sección de IDs. Actualízalo después de cada paso.
- En semiautomático, anota qué hizo cada uno en cada paso (tú o la persona).
- Sigue el orden del runbook: app → número → usuario del sistema (con la **Messaging account**) → bandeja → webhook → publicar → prueba de entrada → prueba de salida → agente.
- Ante un error, búscalo primero en «Problemas conocidos» del runbook.

## Cierre
1. Registro del alta con los IDs y el resultado de las pruebas de entrada y de salida. Distingue lo verificado en el canal real de lo que solo se configuró.
2. Lista de lo que falta para conectar un agente: bridge, ventana de 24 h, formato de WhatsApp, audios y contactos BSUID (sección «Conectar el agente» del runbook).
3. Recuérdale a la persona: guardar el token en su gestor de contraseñas, revocar los tokens que fallaron y pedir la verificación del portfolio si aparece como *Unverified*.
4. **Siguiente paso:** si el agente tiene que escribir primero (recordatorios, citas, avisos), sigue con el skill `whatsapp-templates`, que diseña las plantillas de Meta en categoría Utilidad y el motor de envíos para la ventana de 24 h.
