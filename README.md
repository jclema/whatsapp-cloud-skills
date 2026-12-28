# Skills de WhatsApp Cloud API para agentes

Tres skills para Claude Code (y otros agentes que leen `SKILL.md`) que acompañan el trabajo de poner un negocio o un agente en la API oficial de WhatsApp. Salen de altas reales hechas por [JoeWork](https://joework.co) a fines de 2026.

Cada uno funciona solo. Instala y usa únicamente los que necesites.

| Skill | Qué hace | Úsalo si |
|---|---|---|
| [`whatsapp-cloud-api`](skills/whatsapp-cloud-api/SKILL.md) | Da de alta un número en la Cloud API de Meta: app, número, usuario del sistema y token permanente, webhook, publicar la app y una prueba de envío real | Quieres tu número en la API oficial, lo conectes después a lo que sea: Chatwoot, otro CRM o tu propio servidor |
| [`whatsapp-chatwoot`](skills/whatsapp-chatwoot/SKILL.md) | Conecta a una bandeja de Chatwoot un número que ya está en la Cloud API: bandeja, webhook, pruebas de entrada y de salida, y qué cuidar al sumar un agente | Atiendes (o vas a atender) el número desde Chatwoot |
| [`whatsapp-templates`](skills/whatsapp-templates/SKILL.md) | Diseña las plantillas de Meta en categoría Utilidad y el motor de envíos para la ventana de 24 h (cron + heartbeat) | Tu agente tiene que escribir primero: recordatorios, citas, avisos |

Los dos primeros traen un runbook con los pasos y una tabla de problemas conocidos con su solución ([alta en Meta](skills/whatsapp-cloud-api/references/runbook.md), [conexión con Chatwoot](skills/whatsapp-chatwoot/references/runbook.md)). El de alta incluye además una [plantilla de política de privacidad](skills/whatsapp-cloud-api/references/politica-privacidad-plantilla.md).

## Qué camino seguir

- **Solo quiero mi número en la API oficial:** `whatsapp-cloud-api`.
- **Lo quiero en Chatwoot:** `whatsapp-cloud-api` y después `whatsapp-chatwoot`. El primero te avisa en qué paso pasar al segundo.
- **Ya tengo el número en la Cloud API y quiero Chatwoot:** `whatsapp-chatwoot`.
- **Mi agente ya conversa y ahora tiene que escribir primero:** `whatsapp-templates`.

## Instalación

En Claude Code, clona el repo y copia los skills a tu carpeta de skills:

```bash
git clone https://github.com/jclema/whatsapp-cloud-skills.git
```

```bash
mkdir -p ~/.claude/skills && cp -R whatsapp-cloud-skills/skills/* ~/.claude/skills/
```

Para instalar solo uno, copia solo su carpeta (por ejemplo, `whatsapp-cloud-skills/skills/whatsapp-cloud-api`). Para usarlos en un solo proyecto, cópialos a `.claude/skills/` dentro de ese proyecto. Abre una sesión nueva para que el agente los cargue.

## Uso

Pídelo con tus palabras o por nombre:

- «Quiero dar de alta el WhatsApp de mi negocio en la Cloud API» o `/whatsapp-cloud-api`
- «Conecta mi número de WhatsApp Cloud a Chatwoot» o `/whatsapp-chatwoot`
- «Diseña las plantillas de WhatsApp para los recordatorios de mi agente» o `/whatsapp-templates`

Los skills de alta y de Chatwoot tienen dos modos:

- **Guiado** (el modo por defecto): tú haces los clics y mandas capturas; el agente te da un paso a la vez y revisa.
- **Semiautomático:** el agente hace los clics que no involucran secretos. Tú das el OK a cada acción, pones el login, el código SMS y los tokens, y haces la prueba desde tu celular. Necesita un navegador que el agente pueda manejar y, para el alta, el [MCP de WhatsApp Business de Meta](https://developers.facebook.com/documentation/mcp/whatsapp-business-tools-mcp).

## Qué necesitas

Para el alta en Meta:
- Acceso de administrador al portfolio de Meta del negocio.
- Un número sin cuenta de WhatsApp activa (un chip nuevo). La coexistencia con la app WhatsApp Business y la migración desde otro proveedor no están cubiertas.
- Una URL pública con la política de privacidad del negocio (hay una plantilla).

Para Chatwoot, además:
- Chatwoot 4.18 o superior y permiso de administrador para crear bandejas.

## Antes de usarlos

- **Los secretos no pasan por el agente.** El token, el verify token, el PIN y los códigos SMS los pegas tú. Los skills están escritos para que el agente pare cuando una pantalla los pide.
- **La interfaz de Meta cambia seguido.** Los runbooks corresponden a noviembre de 2026. Si una pantalla es distinta, manda lo que ves.
- **Qué está probado y qué no.** Crear la app, agregar el número, el usuario del sistema, publicar la app y todo lo de Chatwoot se hizo varias veces tal como está escrito. Lo que es solo para quien no usa Chatwoot (webhook hacia un servidor propio, registro manual del número y prueba con `curl`) sigue la documentación de Meta y está marcado en el runbook como «según documentación».
- **Los comandos de terminal de los runbooks** usan `pbpaste` y son para macOS. En otro sistema, adáptalos.
- **Límites, precios y reglas de plantillas** son de Meta y cambian: confírmalos en su documentación antes de comprometer fechas o costos.
- **La plantilla de política de privacidad no es asesoría legal.** Está escrita para Perú.

## Licencia

[MIT](LICENSE). Se comparten tal cual, sin garantía ni soporte. Las mejoras son bienvenidas por pull request.
