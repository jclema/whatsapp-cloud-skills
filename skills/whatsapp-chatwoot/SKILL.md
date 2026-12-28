---
name: whatsapp-chatwoot
description: Conecta a una bandeja de Chatwoot un número de WhatsApp que ya está dado de alta en la Cloud API de Meta. Cubre crear la bandeja «Nube de WhatsApp», configurar el webhook de la app de Meta con la URL de la bandeja, las pruebas reales de entrada y de salida, y lo que hay que tener en cuenta para sumar un agente (ventana de 24 h, contactos BSUID, lista de bandejas). Funciona en modo guiado o semiautomático. Úsalo después de `whatsapp-cloud-api`, o cuando alguien ya tiene su número en la API oficial y quiere atenderlo desde Chatwoot.
---

# whatsapp-chatwoot

Conecta a Chatwoot un número que ya está en la Cloud API de Meta. Al terminar, un mensaje real entra a la bandeja y una respuesta real sale desde ella y llega como `delivered`.

**Los pasos técnicos y las trampas están en `references/runbook.md`.** Léelo completo antes de empezar. Si aparece algo nuevo (una pantalla distinta o un error que no está en «Problemas conocidos»), anótalo y propón agregarlo al runbook.

## Qué tiene que existir antes
Viene del alta en Meta (skill `whatsapp-cloud-api`, pasos 1 a 3):
- la app de Meta, en el portfolio del negocio;
- el número agregado y verificado, con su **Phone number ID** y el **WABA ID** (el *Messaging Account ID*);
- un **usuario del sistema** con Full control sobre la app y la *Messaging account*, y su token permanente, que tiene la persona en su gestor de contraseñas.

Si falta algo de esto, primero va `whatsapp-cloud-api`. El orden completo cuando se hacen los dos juntos: alta en Meta, pasos 1 a 3 → este skill, pasos 1 y 2 → publicar la app (paso 5 del alta) → este skill, pasos 3 en adelante.

## Reglas
- **Credenciales:** el token y el verify token **nunca pasan por ti**. La persona los pega directo donde van. La pantalla final del asistente de Chatwoot muestra el verify token en claro: no la captures ni leas su texto.
- **Si otro proveedor (BSP) atiende hoy el número, para.** Crear la bandeja redirige el webhook del número y puede registrarlo: eso es una migración y se hace el día del cambio, por decisión del negocio. Está explicado en el runbook.
- **Ningún mensaje a personas reales sin OK:** la respuesta de prueba se anuncia antes y va solo al celular de la persona.
- **Modo:** guiado o semiautomático (sección «Modos» del runbook). Si la persona no dice, guiado.

## Paso 0 — Preguntas
1. **Chatwoot:** URL, versión (debe ser ≥ 4.18) y quién tiene permiso de administrador para crear bandejas.
2. **Cuenta de Chatwoot:** si la instancia tiene varias cuentas, en cuál va la bandeja. Si ya hay un agente conectado, confirmar en qué cuenta escucha.
3. **Número:** confirmar que ningún otro proveedor lo atiende hoy.
4. **IDs:** Phone number ID y WABA ID, del registro del alta.
5. **Agente:** si después se va a conectar un agente a la bandeja, o si la atienden personas.

## Durante la conexión
- Sigue anotando en el registro del alta: la tabla de pasos del runbook con una columna «Hecho», el nombre y el ID de la bandeja.
- Orden: bandeja → webhook de la app → app publicada → prueba de entrada → prueba de salida → agente.
- Ante un error, búscalo primero en «Problemas conocidos» del runbook.

## Cierre
1. Registro con el resultado de las pruebas de entrada y de salida. Distingue lo verificado con mensajes reales de lo que solo se configuró.
2. Si va un agente: lista de lo que falta para conectarlo (sección «Conectar un agente» del runbook).
3. Recuérdale a la persona revocar los tokens que fallaron.
4. **Siguiente paso:** si hay que escribirle primero a las personas (recordatorios, citas, avisos), sigue con el skill `whatsapp-templates`.
