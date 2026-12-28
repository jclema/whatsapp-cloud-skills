# Skills de WhatsApp Cloud API para agentes

Dos skills para Claude Code (y otros agentes que leen `SKILL.md`) que acompañan el trabajo de poner un agente en WhatsApp con la Cloud API de Meta y Chatwoot. Salen de altas reales hechas por [JoeWork](https://joework.co) a fines de 2026.

| Skill | Qué hace | Cuándo usarlo |
|---|---|---|
| [`whatsapp-onboarding`](skills/whatsapp-onboarding/SKILL.md) | Guía el alta de un número en la Cloud API de Meta y lo conecta a una bandeja de Chatwoot: app, número, usuario del sistema y token, bandeja, webhook, publicar la app y prueba de punta a punta | Un negocio necesita su número de WhatsApp conectado a la API oficial |
| [`whatsapp-templates`](skills/whatsapp-templates/SKILL.md) | Diseña las plantillas de Meta en categoría Utilidad y el motor de envíos para la ventana de 24 h (cron + heartbeat) | El agente tiene que escribir primero: recordatorios, citas, avisos |

El primero incluye un [runbook](skills/whatsapp-onboarding/references/runbook.md) con los pasos, una tabla de problemas conocidos con su solución y una [plantilla de política de privacidad](skills/whatsapp-onboarding/references/politica-privacidad-plantilla.md).

## Instalación

Copia las carpetas de `skills/` a la carpeta de skills de tu agente. En Claude Code:

```bash
git clone https://github.com/jclema/whatsapp-cloud-skills.git
```

```bash
mkdir -p ~/.claude/skills && cp -R whatsapp-cloud-skills/skills/* ~/.claude/skills/
```

Para usarlos solo en un proyecto, cópialos a `.claude/skills/` dentro de ese proyecto. Abre una sesión nueva para que el agente los cargue.

## Uso

Pídelo con tus palabras o por nombre:

- «Quiero dar de alta el WhatsApp de mi negocio en la Cloud API y conectarlo a Chatwoot» o `/whatsapp-onboarding`
- «Diseña las plantillas de WhatsApp para los recordatorios de mi agente» o `/whatsapp-templates`

`whatsapp-onboarding` tiene dos modos:

- **Guiado** (el modo por defecto): tú haces los clics en Meta y en Chatwoot y mandas capturas; el agente te da un paso a la vez y revisa.
- **Semiautomático:** el agente hace los clics que no involucran secretos. Tú das el OK a cada acción, pones el login, el código SMS y los tokens, y haces la prueba desde tu celular. Necesita el [MCP de WhatsApp Business de Meta](https://developers.facebook.com/documentation/mcp/whatsapp-business-tools-mcp) y un navegador que el agente pueda manejar.

## Qué necesitas

- Acceso de administrador al portfolio de Meta del negocio.
- Un número sin cuenta de WhatsApp activa (un chip nuevo). La coexistencia con la app WhatsApp Business y la migración desde otro proveedor no están cubiertas.
- Chatwoot 4.18 o superior.
- Una URL pública con la política de privacidad del negocio (hay una plantilla).

## Antes de usarlos

- **Los secretos no pasan por el agente.** El token, el verify token, el PIN y los códigos SMS los pegas tú. Los skills están escritos para que el agente pare cuando una pantalla los pide.
- **La interfaz de Meta cambia seguido.** El runbook corresponde a noviembre de 2026. Si una pantalla es distinta, manda lo que ves.
- **Están pensados para Chatwoot.** Si usas otra bandeja, los pasos de Meta (1 a 3, 5 y 6) sirven igual y el resto hay que adaptarlo.
- **Límites, precios y reglas de plantillas** son de Meta y cambian: confírmalos en su documentación antes de comprometer fechas o costos.
- **La plantilla de política de privacidad no es asesoría legal.** Está escrita para Perú.

## Licencia

[MIT](LICENSE). Se comparten tal cual, sin garantía ni soporte. Las mejoras son bienvenidas por pull request.
