# 🐂 Subasta Ganadera en Tiempo Real

> **Plataforma de remate de ganado en vivo** donde varios compradores, desde distintos navegadores, pujan por toros, vacas y lotes y **todos ven cada puja al instante**, sin recargar la página.

## ¿Qué es este proyecto?

Es una aplicación **cliente-servidor** que simula una subasta ganadera real:

* El **subastador** publica ejemplares (código, nombre, raza, peso, precio base) y baja el martillo para cerrar cada subasta.
* Los **compradores** (cada ventana del navegador es un comprador distinto) ven las tarjetas de los animales, pujan y reciben avisos en vivo, por ejemplo: *"¡Te superaron!"*, *"¡Ganaste!"*.
* Todo cambio se **difunde en tiempo real** a todos los clientes conectados.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Java 17 + Spring Boot 3.5, dividido en dos microservicios (**Command** y **Query**) |
| Pila de mensajería | Apache Kafka 4.4 (modo KRaft) |
| Broadcast | WebSocket + STOMP |
| Base de datos | PostgreSQL en la nube (**Supabase**) |
| Clientes | HTML5, CSS3 y JavaScript, sin frameworks |

## Requerimientos de la materia y dónde se cumplen

| # | Requerimiento | ¿Cumplido? | Página |
|---|---|---|---|
| 1 | Arquitectura cliente-servidor | ✅ | [Arquitectura](03-Arquitectura) |
| 2 | Patrón CQRS | ✅ | [Patrón CQRS](04-Patron-CQRS) |
| 3 | Pila de mensajería | ✅ | [Kafka](05-Pila-de-Mensajeria-Kafka) |
| 4 | Broadcast | ✅ | [Broadcast](06-Broadcast-WebSocket) |
| 5 | Base de datos PostgreSQL | ✅ | [Base de datos](07-Base-de-Datos-Supabase) |
| 6 | Justificación técnica | ✅ | [Justificación](09-Justificacion-Tecnica) |
| 7 | Entrega en GitHub y ejecución en clase | ✅ | [Guía de ejecución](11-Guia-de-Ejecucion) |

## Ruta de lectura sugerida

1. [Problemática](01-Problematica): ¿qué problema resolvemos?
2. [Requerimientos](02-Requerimientos): ¿qué debía hacer el sistema?
3. [Arquitectura](03-Arquitectura): la vista general.
4. [Patrón CQRS](04-Patron-CQRS), [Kafka](05-Pila-de-Mensajeria-Kafka), [Broadcast](06-Broadcast-WebSocket) y [Base de datos](07-Base-de-Datos-Supabase): cada pieza en detalle.
5. [Flujo de una puja](08-Flujo-de-una-Puja): todo junto, paso a paso.
6. [Justificación técnica](09-Justificacion-Tecnica) y [Decisiones de diseño](10-Decisiones-de-Diseno).
7. [Guía de ejecución](11-Guia-de-Ejecucion) y [Demostración](12-Guion-de-Demostracion).
