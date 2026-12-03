---
type: study-guide
project: Copiloto WhatsApp Samuel
status: active
maintenance: human-maintained
baseCommit: 2ed689ca7efc26c821d3f50a17edd3f6db7e55d0
updated: 2026-12-02
tags:
  - backend
  - entrevistas
---

# Guía de estudio Backend Developer y entrevistas

Esta nota es una ruta de estudio; las notas técnicas y diagramas enlazados conservan el detalle. Úsala para leer el código, explicar decisiones y practicar entrevistas sin duplicar esas explicaciones.

**Commit base:** `2ed689ca7efc26c821d3f50a17edd3f6db7e55d0`. Los enlaces al código apuntan a ese commit.

## Cómo leer la evidencia

- **Confirmado en código:** el flujo normal procesa mensajes no shadow, verifica negocio y autorización, persiste y calcula scoring; después intenta generar y guardar un borrador. `AiProvider` genera texto candidato. La revisión administrativa registra una decisión, pero no envía el mensaje al lead.
- **Documentado e histórico:** las notas de hitos describen alcance y evidencia de su etapa. El hito 4.6 documenta persistencia y preview en un runtime shadow. En el código de este commit, el webhook normal corta los eventos shadow con `persisted: false`, y el handler shadow-only también devuelve `persisted: false`. La discrepancia queda **pendiente de validación humana**; esta guía no confirma el runtime ni cambia el estado del hito.
- **Propuesto:** inventario, reportes y flujos futuros de arquitectura, roadmap o ADR son intenciones hasta que el código los demuestre.

Empieza con [[Arquitectura y Flujo Principal]], [[Mapa del Codigo - agent-core]] y [[Diagrama - Modelo Mental del Sistema]]. Contrasta el registro histórico en [[Hito 04.6 - Piloto real controlado de Edgar]] y las intenciones en [[Vision y Roadmap del Producto]].

## Ruta de estudio

### 1. Arquitectura NestJS

Lee [[Diagrama - Arquitectura Codigo agent-core]]. Sigue el arranque y la selección de módulos; identifica qué dependencias inyecta cada servicio.

Archivos: [main.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/main.ts), [app.module.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/app.module.ts), [evolution-webhook.module.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/webhooks/evolution/evolution-webhook.module.ts).

**Preguntas:** ¿qué responsabilidad tiene el módulo raíz? ¿Qué aporta separar webhook, persistencia y revisión? ¿Qué cambiaría al añadir otro provider?

### 2. Webhook, autorización y scoring

Traza el recorrido descrito en [[Flujo Interno - Evolution Webhook Service]] y [[Flujo WhatsApp a Supabase]]. Apóyate en [[Diagrama - Flujo Interno Webhook Scoring]], [[Diagrama - Flujo Principal WhatsApp a IA]] y [[Lead Scoring - Reglas y Contexto IA]]. Identifica filtro de evento, normalización, negocio por instancia, autorización, duplicados, persistencia y scoring.

Archivos: [evolution-webhook.controller.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/webhooks/evolution/evolution-webhook.controller.ts), [evolution-webhook.service.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/webhooks/evolution/evolution-webhook.service.ts), [authorized-leads.service.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/leads/authorized-leads.service.ts), [lead-scoring.service.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/leads/lead-scoring.service.ts) y [su prueba unitaria](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/leads/lead-scoring.service.spec.ts).

Lee [[ADR 002 - Identificar negocio por Evolution Instance]], [[Hito 02 - Primer Flujo Programable DONE]], [[Hito 03 - Score y Clasificacion Basica DONE]] y [[Hito 03.2 - Score y Clasificacion Avanzada DONE]].

**Ejercicios:** dibuja el flujo feliz y marca cada escritura. Después explica qué ocurre con un duplicado, un negocio inactivo y un lead no autorizado. ¿Dónde se corta cada ruta?

### 3. Persistencia y borradores de IA

Lee [[Modelo de Datos SaaS]], [[Hito 04.2 - Contexto y borradores seguros de respuesta DONE]] y [[Hito 04.3 - Persistencia e integracion de borradores sin envio DONE]]. Separa el acceso a datos, construcción del contexto, provider y servicio que produce el borrador.

Archivos: [supabase.service.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/supabase/supabase.service.ts), [ai-provider.interface.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/ai/ai-provider.interface.ts), [gemini.provider.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/ai/gemini.provider.ts), [conversation-context.builder.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/ai/response-drafts/conversation-context.builder.ts), [response-draft.service.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/ai/response-drafts/response-draft.service.ts) y [response-draft.repository.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/ai/response-drafts/response-draft.repository.ts).

[[ADR 004 - AiProvider intercambiable, Gemini principal y Groq complementario]] y [[Hito 04.1 - Abstraccion IA y Gemini DONE]] explican la decisión y su etapa. La mención de Groq en el ADR no demuestra que haya un adapter implementado.

**Preguntas:** ¿por qué la IA produce un candidato y no ejecuta reglas de negocio? ¿Qué datos confiables recibe? ¿Cómo probarías un timeout del provider sin llamar a un modelo real?

### 4. Revisión humana y efectos

Lee [[Hito 04.4 - Revision y aprobacion humana DONE]], [[Contrato administrativo de lectura y autenticacion del panel interno]] y vuelve al diagrama del modelo mental. Sigue autenticación, autorización, lectura y persistencia de decisiones `APPROVE`, `EDIT_AND_APPROVE` y `REJECT`.

Archivos: [response-draft-review.controller.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/admin/response-drafts/response-draft-review.controller.ts), [admin-response-draft-review.guard.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/admin/response-drafts/admin-response-draft-review.guard.ts), [response-draft-review.service.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/ai/response-drafts/response-draft-review.service.ts), [response-draft-decision.repository.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/ai/response-drafts/response-draft-decision.repository.ts) y [admin-panel.page.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/admin/response-drafts/admin-panel.page.ts).

**Ejercicio:** explica por qué aprobar un borrador no equivale a enviarlo. Señala qué componente guarda la decisión y qué integración tendría que existir para un efecto externo.

### 5. Shadow y aislamiento

Compara [[Hito 04.5 - Piloto UX en sombra WhatsApp-first DONE]] con [[Hito 04.6 - Piloto real controlado de Edgar]]. Lee [shadow-receive-only.guard.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/shadow-pilot/shadow-receive-only.guard.ts), [shadow-only-webhook.service.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/shadow-pilot/shadow-only-webhook.service.ts) y [shadow-operator-channel.service.ts](https://github.com/AnderG0D/copiloto-whatsapp-samuel/blob/2ed689ca7efc26c821d3f50a17edd3f6db7e55d0/agent-core/src/pilot/shadow-operator-channel.service.ts).

**Pendiente humano:** el texto del hito 4.6 registra persistencia y preview; los handlers shadow inspeccionados en el commit base responden `persisted: false`. Mantén separadas evidencia documental, conducta visible en código y validación operativa pendiente.

**Trade-offs:** ¿qué limita una allowlist por piloto? ¿Qué riesgo aparece si se cruzan identidades? ¿Qué evidencia pedirías antes de afirmar que el mensaje se persistió en runtime?

## Práctica de entrevista

1. Explica el flujo del mensaje en cinco minutos con módulos, validaciones y efectos de persistencia.
2. Compara el costo y beneficio de un contrato neutral `AiProvider` frente a acoplarse directamente a Gemini.
3. Propón una prueba unitaria para un mensaje duplicado y una e2e para una ruta administrativa no autenticada. ¿Qué dependencias simularías?
4. Explica cómo investigarías un fallo de base de datos sin registrar secretos ni payloads sensibles.
5. Cuenta qué cambiaría para añadir un provider y qué debería permanecer igual en el webhook.

Practica con [[Checklist de Pruebas del Webhook]]. Consulta [[Hito 04.1 - Abstraccion IA y Gemini DONE]], [[Hito 04.2 - Contexto y borradores seguros de respuesta DONE]], [[Hito 04.3 - Persistencia e integracion de borradores sin envio DONE]] y [[Hito 04.4 - Revision y aprobacion humana DONE]]. Para diseños aún no implementados, contrasta [[ADR 005 - Administracion segura del inventario por WhatsApp]], [[ADR 006 - Reportes deterministas y resumen con IA]] y [[Vision y Roadmap del Producto]].

## Presentación breve en inglés

> I worked on a NestJS backend for a WhatsApp lead workflow. The webhook validates and stores eligible incoming messages, applies deterministic lead scoring, and can request an AI-generated response draft through a provider-neutral interface. A separate administrative flow records a human review decision. I describe shadow-pilot behavior separately because the documented runtime evidence still needs to be reconciled with the handlers in the code.

Practica también: **How do you prevent the AI provider from performing business side effects?** y **How would you test this flow without calling external services?** Limita tus respuestas a comportamientos demostrables.

## Mantenimiento

Esta guía es **human-maintained**. Revísala si cambian sus notas, flujos, pruebas, ADR o hitos fuente; comprueba que los wikilinks y rutas de código sigan existiendo y actualiza el commit base cuando cambie el estado estudiado. No copies aquí las explicaciones completas de las notas técnicas. La automatización documental no debe reescribirla.