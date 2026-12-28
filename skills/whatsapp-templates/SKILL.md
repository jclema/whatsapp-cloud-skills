---
name: whatsapp-templates
description: Diseña, para un agente de WhatsApp (Cloud API de Meta), el set de plantillas en categoría Utilidad y el motor de envíos que aprovecha la ventana de 24 h (cron determinístico + heartbeat). Lee la especificación del agente, propone las plantillas y el motor en un borrador, escribe el paso a paso para crearlas en WhatsApp Manager y deja listas dos tareas (crear las plantillas en Meta; implementar el cron y el heartbeat). Úsalo después de `whatsapp-cloud-api`, cuando el agente necesita escribir primero (recordatorios, citas, avisos a supervisores) o cuando se pierden usuarios porque la ventana de 24 h se cierra. Uso: /whatsapp-templates <negocio o agente>.
---

# whatsapp-templates

WhatsApp solo deja escribir libremente dentro de las **24 h** siguientes al último mensaje de la persona. Fuera de esa ventana hacen falta **plantillas aprobadas por Meta**. Si Meta las clasifica como Marketing en vez de Utilidad, cuestan más y se limitan; y si una cuenta mezcla categorías seguido, Meta puede restringir todas sus plantillas de Utilidad.

Este skill produce dos cosas: el **set de plantillas** y la **especificación del motor de envíos** que decide cuándo usar mensaje libre y cuándo plantilla.

## Relación con los otros skills
- `whatsapp-cloud-api` da de alta el número en Meta (app, WABA, usuario del sistema, webhook, prueba de envío) y `whatsapp-chatwoot` lo conecta a Chatwoot. **Este skill empieza donde terminan esos:** el canal ya entrega mensajes y el agente está conectado o por conectarse. No depende de Chatwoot: sirve con cualquier bandeja o servidor.
- No repitas aquí pasos del alta. Los IDs (portfolio, cuenta de WhatsApp, Phone number ID) se leen del registro del alta.
- Requisito que viene del alta: **método de pago** en la cuenta de WhatsApp (sin él, Meta no entrega plantillas). Si falta, es un pendiente del negocio; no se resuelve aquí.

## Reglas
- **Pide OK antes de crear plantillas o activar envíos:** terminan en mensajes a personas reales.
- **Credenciales:** ninguna. Los IDs de Meta no son secretos; los tokens y las claves nunca se copian.
- **MCP de WhatsApp (`whatsapp_biz`)**, si está instalado: lectura libre (`whatsapp_biz_list_templates`, `whatsapp_biz_get_template`); escritura (`create`, `update`, `delete` de plantillas) solo con el OK de la persona para esa acción.
- **El sistema decide cuándo; el agente decide cómo.** El envío proactivo lo decide un cron determinístico, nunca el LLM.
- **Lo que la especificación no defina no se inventa:** va a «Preguntas abiertas».

## Paso 1 — Leer la especificación y el contexto
1. Lee la especificación del agente (documento de diseño, propuesta o lo que haya) y el registro del alta de WhatsApp. Si no hay especificación escrita, hazle estas preguntas a la persona.
2. Extrae y anota en el borrador, con la sección de la especificación de cada dato:
   - **Objetivo** del agente (qué tiene que lograr cada usuario; p. ej. «terminar las 8 etapas»).
   - **Roles** que reciben mensajes: usuario final, supervisor o jefe, responsable del negocio; y qué ve cada uno (p. ej. solo su gente).
   - **Secuencia de pasos** del usuario (etapas, citas, pedidos) y qué cuenta como «acción pendiente».
   - **Reglas de horario y de contacto:** franja que elige el usuario, días, permiso de contacto, «luego», «pausar», «solo a demanda».
   - **Límites de recordatorios** (p. ej. máximo 2 por acción) y qué pasa después (seguimiento operativo, no un tercer mensaje).
   - **Derivación a humano:** cómo se marca y la regla de no escribir mientras una persona atiende.
   - **Eventos que disparan avisos** a otros roles (fin de etapa, fallo crítico, pedido listo, cita agendada).
   - Estado disponible por persona (p. ej. `last_inbound_at`, acción pendiente, recordatorios enviados) y si el motor actual ya tiene horario o recordatorios.
3. Revisa si ya hay tareas abiertas sobre plantillas o recordatorios, para no duplicarlas.

## Paso 2 — Proponer el set de plantillas
**Principios** (van al borrador, adaptados al caso):
1. **La plantilla solo abre la puerta.** Texto corto y concreto, con un botón de respuesta rápida («Seguir»). Al tocarlo se abre la ventana de 24 h y el agente sigue con mensajes libres; la motivación y el contenido van ahí, no en la plantilla.
2. **Categoría Utilidad.** Meta la acepta si el contenido es **no promocional** y **específico del usuario** (su servicio, su cuenta, su proceso) o esencial para él (seguridad). Nada de «¡no te lo pierdas!», «aprovecha», exclamaciones en serie ni retargeting. Guía: developers.facebook.com, «Template categorization».
3. **Progreso visible y pasos chicos** («Etapa 3 de 8»): es el motivador honesto que permite Utilidad.
4. **La presión social la pone el supervisor, no el agente.** El agente no pasa del tope; el supervisor recibe un resumen de su gente.

**Reglas de formato de Meta** (se validan al guardar; confirma las vigentes en la documentación de Meta):
- un idioma (p. ej. `es`), una sola versión;
- variables **con nombre** (`{{nombre}}`, minúsculas y guion bajo; `parameter_format: NAMED`), con un ejemplo ficticio por variable, nunca datos reales;
- **ninguna variable al inicio ni al final del cuerpo, ni dos juntas** (con solo espacios o puntuación en medio); como máximo una variable por cada ~3 palabras;
- **sin saltos de línea dentro de las variables** y como máximo una línea en blanco entre párrafos;
- sin encabezado salvo que haga falta; cuerpo ≤ 1024 caracteres; ≤ 6 emoji (mejor ninguno);
- **pie** fijo, sin variables, ≤ 60 caracteres. En las del usuario y el supervisor, con la opción de pausa usando **la misma palabra que el agente reconoce** (si el agente no tiene «PAUSAR», se le agrega o se usa la suya). Los avisos críticos al responsable llevan otro pie, sin pausa;
- **botones de respuesta rápida** con etiquetas cortas (≤ 25 caracteres) y distintas. Evita los botones URL si el agente puede mandar el enlace al abrirse la ventana: así la plantilla no depende de la URL;
- **período de validez** (`message_send_ttl_seconds`; en Utilidad, de 30 s a 12 h): para citas y recordatorios, no más que la duración de la franja (máximo 12 h), para que no llegue fuera de ella; 1 h para avisos urgentes;
- los números que pueden cambiar («de 8 etapas») van como variable o se confirman como fijos, para no tener que rehacer plantillas;
- ningún punto ni signo pegado justo después de la última variable: termina la frase con texto;
- nombre: `<negocio>_<proposito>` en minúsculas (`acme_pendiente_1`).

**Catálogo base** (adáptalo a la especificación y quita lo que no aplique):

| # | Rol | Plantilla | Cuándo |
|---|---|---|---|
| P1 | Usuario | `_inscripcion` (primer contacto) | una vez, al cargar la lista de usuarios, a quien nunca escribió; requiere permiso de contacto. Si cada usuario escribe primero, puede no hacer falta: pregúntalo |
| P2 | Usuario | `_sesion_programada` (cita) | al inicio de su franja, si la ventana está cerrada y no hay acción pendiente |
| P3 | Usuario | `_pendiente_1` | 1.er recordatorio de una acción a medias |
| P4 | Usuario | `_pendiente_2` | 2.º y último; lo dice en el texto y ofrece ayuda humana |
| P5 | Usuario | `_avance_semanal` | semanal, solo a quien tiene pendientes |
| P6 | Usuario | `_repaso` u otras de refuerzo | la más expuesta a Marketing: va al final y se retira si la reclasifican |
| P7 | Supervisor | `_resumen_equipo` | semanal, solo su gente; confirmar que no se use para sancionar |
| P8 / P8b | Supervisor | `_supervisor_accion` y `_supervisor_accion_recordatorio` | evento que le pide algo (p. ej. evaluar al terminar una etapa); un solo recordatorio |
| P9 | Responsable del negocio | `_aviso_critico` | evento crítico (seguridad, fallo repetido); Utilidad por ser esencial |

Mantén esta numeración (P1–P9) aunque quites alguna, para poder comparar entre proyectos. Para cada plantilla, el borrador lleva: nombre, rol, cuándo, precondición, **cuerpo**, ejemplos por variable, pie, botones, validez y riesgo de reclasificación.

**Bloques:**
- **Bloque mínimo:** las que necesita la salida a producción (normalmente: primer contacto, cita, pendiente 1 y 2, la acción del supervisor y el aviso crítico).
- **Bloque opcional:** las que pueden entrar después (avance semanal, repaso, resumen del supervisor).

Agrega un **calendario de una persona típica** (día 0, cada día con franja, si se detiene, lo semanal, los eventos) y el **tope**: máximo 1 plantilla por persona al día y ninguna fuera de su franja, con la cuenta del peor caso semanal.

## Paso 3 — Especificar el motor de envíos (ventana de 24 h)
La ventana se reabre cada vez que la persona escribe. Con la ventana abierta, el agente manda mensajes libres (sin plantilla); la plantilla queda para cuando la ventana ya cerró.

**Cron** (lo que decide y envía):
- Un tick **cada 15 minutos**, determinístico, en el servicio que envía los mensajes. El LLM no decide si se envía.
- Por persona revisa: atención humana, pausa o «solo a demanda», franja, `last_inbound_at` (cuándo cierra su ventana), acción pendiente, recordatorios enviados por acción y si ya hubo un mensaje proactivo en esta franja.
- **Orden de decisión por persona** (se detiene en el primero que aplica):
  1. En atención humana, en pausa o «solo a demanda» → nada.
  2. Fuera de su franja → nada (aunque la ventana esté abierta). Quien aún no eligió franja usa una **franja operativa por defecto** que se define con el negocio (p. ej. horario laboral).
  3. Ya recibió un mensaje proactivo en esta franja → nada.
  4. Acción a medias y **en silencio desde antes del inicio de esta franja** (o el umbral que diga la especificación; nunca a quien escribió hace minutos): ventana abierta → mensaje libre de retome; ventana cerrada → `_pendiente_1` o `_pendiente_2`. El retome libre **cuenta** como recordatorio. Ya lleva 2 → nada, queda para el supervisor y el reporte.
  5. Sin pendiente y le toca el siguiente paso: ventana abierta → el agente sigue directo; ventana cerrada → `_sesion_programada`.
  6. **Rescate antes del cierre** (excepción al umbral de silencio del punto 4, se evalúa antes que él): si la ventana cierra antes de su próxima franja, tiene algo pendiente y lleva al menos 1 h sin escribir, mensaje libre corto ahora, dentro de la franja («Te quedan 2 preguntas de la etapa 4, ¿las hacemos ahora?»). Cuenta como uno de los 2 recordatorios.
- **Topes:** 1 mensaje proactivo por franja; máximo 2 recordatorios por acción; nada fuera de la franja; nada en atención humana; **una plantilla solo sale si a la franja le queda al menos su período de validez**, para que no se entregue fuera de la franja.
- Los avisos a supervisores y al responsable los **dispara el evento**, no el tick: mensaje libre si la ventana de esa persona está abierta, plantilla si no. Agrupa los del día cuando se pueda.
- **Idempotente:** cada envío lleva una clave (persona, acción, n.º de recordatorio) para no duplicar si el tick se repite o el servicio se reinicia.
- Justo antes de enviar, vuelve a comprobar la atención humana (puede haber cambiado durante el tick).
- Registra eventos (`template_sent`, `free_message_sent`, `send_failed`, con la plantilla y el motivo).
- Si el motor actual no guarda franja, `last_inbound_at` ni recordatorios por acción, dilo en el borrador: es trabajo nuevo y el principal riesgo de fecha. Propón qué entra para la salida a producción y qué después.

**Heartbeat** (lo que vigila):
- Cada tick escribe un latido: hora, personas revisadas, mensajes enviados (libres o con plantilla) y fallidos.
- Alerta al equipo técnico si:
  - no hay latido en 30 min;
  - fallan más del 10 % de los envíos de un tick (plantilla rechazada, pausada o reclasificada a Marketing);
  - hay conversaciones en atención humana sin asignar por más de 4 h (o lo que diga la especificación).
- Si el framework del agente tiene su propio heartbeat, que sea solo para vigilar o redactar el *cómo*; nunca para decidir si se envía.

**Métricas** (desde los eventos):
- % de sesiones que terminan el paso dentro de la misma ventana;
- % de retomes con mensaje libre y % con plantilla;
- % de respuesta a `_pendiente_1` y a `_pendiente_2`;
- personas detenidas después de 2 recordatorios;
- plantillas enviadas por semana y calidad de cada una (verde, amarilla, roja).

## Paso 4 — Entregables
1. **Borrador** (un archivo Markdown) con estas secciones:
   1. El problema que resuelven (con el objetivo del agente).
   2. Principios del diseño.
   3. Plantillas (bloque mínimo y opcional, por rol).
   4. Calendario de una persona típica y topes.
   5. Motor de envíos: cron, heartbeat y métricas.
   6. Qué hace falta para usarlas: permiso de contacto, método de pago, implementación y costo (revisa la tarifa vigente de Utilidad del país en la página de precios de Meta; no la inventes).
   7. Tareas propuestas (abajo).
   8. Preguntas abiertas, incluidas las contradicciones entre fuentes: se citan las dos y se pregunta; no se elige en silencio.
2. **Documento con el paso a paso en WhatsApp Manager**, para quien va a crear las plantillas a mano:
   - Cuenta (portfolio, cuenta de WhatsApp, número), fecha y resumen (cuántas del bloque mínimo, categoría Utilidad, idioma, tiempo estimado).
   - Reglas para que Meta las apruebe como Utilidad: copiar el texto tal cual, no mover variables, sin saltos de línea en las variables, botones de respuesta rápida.
   - Paso a paso: business.facebook.com → portfolio → WhatsApp Manager → cuenta → Administrar plantillas → Crear plantilla → categoría **Utilidad**, tipo Predeterminada/Personalizada → nombre e idioma → tipo de variable **Nombre** → sin encabezado → cuerpo con **Agregar variable** → ejemplos ficticios → pie → botones de **Respuesta rápida personalizada** → **Período de validez** → vista previa y Enviar → revisar que queden Activas y en Utilidad.
   - Si la rechazan o la pasan a Marketing: no usarla y anotar el motivo; revisa en la documentación de Meta cómo y hasta cuándo se puede apelar la categoría.
   - Bloque mínimo y bloque opcional: cada plantilla con cuerpo, ejemplos, pie, botones y validez.
   - Resumen del motor y lo que hace falta antes de activarlas (permiso de contacto, tarifa, prueba con una persona de prueba).
   - Sin credenciales ni datos reales de usuarios.
3. **Dos tareas propuestas**, para el gestor de tareas que use el equipo:
   ```
   1. Crear y aprobar en Meta las plantillas de WhatsApp de <agente> (bloque mínimo)
      - Fecha: al menos 2 días hábiles antes de la salida a producción.
      - Hecho cuando: las N plantillas del bloque mínimo están aprobadas como Utilidad
        en la cuenta «<cuenta>», con nombres y variables como en el documento; si alguna
        sale como Marketing, se ajusta el texto o se apela.
   2. Enviar recordatorios y avisos con plantillas cuando la ventana de 24 h está cerrada
      - Depende de la tarea 1.
      - Hecho cuando: cron cada 15 min con el orden de decisión y el rescate; topes
        (1 proactivo por franja, solo en la franja, máximo 2 por acción, nada en atención
        humana); envíos idempotentes; avisos por evento al supervisor y al responsable;
        heartbeat con alertas (sin latido 30 min, fallos > 10 %, atención humana sin
        asignar > 4 h); eventos registrados; probado con personas de prueba.
   ```
4. Muestra un resumen corto (n.º de plantillas por bloque, fechas de las tareas, preguntas abiertas) y espera el OK.

## Paso 5 — Al recibir el OK
- Crea las tareas aprobadas.
- **Meta (opcional, con OK explícito para crearlas por API con el MCP):**
  1. `whatsapp_biz_list_templates` con la cuenta, para no duplicar nombres.
  2. Por cada plantilla, `whatsapp_biz_create_template` con `category: UTILITY`, el idioma, `parameter_format: NAMED`, `body_named_example`, `footer_text`, `buttons` (QUICK_REPLY) y `message_send_ttl_seconds`. La primera llamada devuelve una vista previa: muéstrala y repite con `confirm: true` solo tras el OK.
  3. Revisa la respuesta: si la categoría devuelta no es UTILITY o la rechazan, no la uses y avisa con el motivo.
  4. Más tarde, `whatsapp_biz_get_template` o `whatsapp_biz_list_templates` filtrando por `status`: confirma que todas quedan **APPROVED** y **UTILITY**. Anota el resultado en el borrador.
