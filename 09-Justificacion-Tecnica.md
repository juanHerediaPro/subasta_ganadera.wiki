# 9. Justificación técnica

> Para cada tecnología o patrón: **qué es**, **dónde se coloca** en la arquitectura y **por qué se usa**.

| Requerimiento | Tecnología / patrón | ¿Qué es? | ¿Dónde se coloca? | ¿Por qué se usa? |
|---|---|---|---|---|
| **Cliente-servidor** | Spring Boot (servidor) + HTML/CSS/JS (clientes) | Un servidor central atiende las peticiones de muchos clientes | **Servidor:** `subasta-command` (:8081) y `subasta-query` (:8082). **Clientes:** sala de compradores y panel del subastador en el navegador | La subasta necesita **un árbitro único** que decida qué puja es válida. Los clientes solo muestran datos y envían intenciones |
| **CQRS** | Dos microservicios con modelos de datos separados | Separar **escritura** (Commands) de **lectura** (Queries) | **Command:** `RegistrarGanado`, `RealizarPuja`, `CerrarSubasta` (solo POST). **Query:** listar, historial, ganador, estadísticas (solo GET) | Muchas más lecturas que escrituras. Las reglas y la concurrencia quedan en un solo lugar; la lectura usa una vista desnormalizada sin JOINs. Cada lado escala por separado |
| **Pila de mensajería** | Apache Kafka 4.4 (KRaft), topic `subasta-eventos`, 3 particiones | Broker de eventos asíncrono y persistente (publicación/suscripción) | **Entre** Command (productor) y Query (consumidor) | **Desacopla** escritura y lectura, **tolera fallos** (los eventos esperan si Query se cae), **mantiene el orden** de las pujas por ejemplar y deja un **registro histórico** |
| **Broadcast** | WebSocket + STOMP (Spring *simple broker*) | Canal persistente servidor ↔ cliente; un mensaje en un topic llega a **todos** los suscriptores (1 → N) | **En Query**: `SubastaBroadcaster` publica en `/topic/subasta` después de actualizar `subasta_query` | Sin push, los clientes tendrían que recargar o hacer *polling*. Así la puja aparece al instante en todas las pantallas. Se difunde desde Query para enviar solo datos ya consultables |
| **Base de datos** | PostgreSQL en la nube (Supabase): esquemas `subasta_command` y `subasta_query` | Motor relacional ACID con bloqueo de filas, administrado en la nube | **Servidor remoto.** Command usa solo `subasta_command`; Query usa solo `subasta_query`. Conexión SSL por el session pooler | Las pujas manejan **dinero**: transacciones y `SELECT … FOR UPDATE` garantizan que **nunca haya dos ganadores**. En la nube, los datos persisten aunque se apague el PC y se pueden auditar desde el panel |

## Alternativas consideradas

| Decisión | Alternativa | ¿Por qué no? |
|---|---|---|
| Kafka | Llamada REST directa Command → Query | Acopla los servicios: si Query cae, la puja falla |
| Kafka | RabbitMQ | También sería válido. Se eligió Kafka por la persistencia del log, el orden por partición y porque el proyecto guía de la materia lo usaba |
| WebSocket/STOMP | *Polling* HTTP cada segundo | Carga innecesaria y retraso |
| WebSocket/STOMP | Server-Sent Events | Solo es unidireccional; STOMP aporta topics y suscripciones de forma nativa en Spring |
| Dos esquemas | Una sola tabla compartida por ambos lados | No habría separación real de modelos (no sería CQRS) |
| PostgreSQL | MongoDB u otra NoSQL | Las pujas necesitan transacciones y bloqueo de filas; PostgreSQL además es requisito |

## Preguntas frecuentes del profesor

| Pregunta | Respuesta |
|---|---|
| ¿Dónde se ve el "uno a muchos"? | En `SubastaBroadcaster.difundir()`: un solo `convertAndSend("/topic/subasta", …)` llega a todas las sesiones. El contador **Conectados** lo muestra |
| ¿Qué pasa si se cae Query? | Command sigue aceptando pujas y Kafka guarda los eventos. Al volver, Query se pone al día desde su *offset* |
| ¿Qué pasa con dos pujas simultáneas? | `SELECT … FOR UPDATE` las serializa: solo una gana |
| ¿Es consistente la lectura? | Es **consistencia eventual** (milisegundos). Es aceptable porque el árbitro (Command) siempre valida contra el dato real |
| ¿Por qué dos esquemas y no dos bases? | Se cumple el requisito de una base PostgreSQL y se mantiene la separación física de los modelos |
| ¿Cómo se protege la contraseña? | Archivo `.env` fuera de Git, conexión SSL, y esquemas no expuestos en la API pública |

➡️ Siguiente: [Decisiones de diseño](10-Decisiones-de-Diseno)
