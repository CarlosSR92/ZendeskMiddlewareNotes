# ZendeskMiddlewareNotes
Notes from my work with microservices and their API interaction


## Caso de Estudio: Middleware de Tickets Multi-País

**Problema:** AB InBev necesitaba unificar tickets de Zendesk y BEES Platform en 8 países, con procesamiento asíncrono y sincronización en tiempo real.

**Solución:** Middleware con arquitectura de extracción dual, normalización de datos, deduplicación y colas en Azure Service Bus.

**Resultados:**
- 8 países integrados
- Procesamiento asíncrono sin pérdida de tickets
- Tiempo de respuesta reducido (detalles en el README)

**Tecnologías:** Node.js, Express, MongoDB, Azure Service Bus, DataDog, Docker
