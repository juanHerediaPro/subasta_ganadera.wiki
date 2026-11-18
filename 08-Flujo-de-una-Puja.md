# 8. Flujo completo de una puja

Esta página junta todas las piezas. Escenario: **Carlos** puja **$9.700.000** por el toro **El Patrón (T-101)**, y **Hacienda La Esperanza** está mirando desde otro navegador.

```mermaid
sequenceDiagram
    autonumber
    participant C as 🤠 Carlos (navegador)
    participant CMD as subasta-command :8081
    participant DBC as Supabase<br/>subasta_command
    participant K as Kafka<br/>subasta-eventos
    participant QRY as subasta-query :8082
    participant DBQ as Supabase<br/>subasta_query
    participant H as 🤠 Hacienda (navegador)

    C->>CMD: POST /api/command/ganado/1/pujas {comprador, monto}
    CMD->>DBC: SELECT … FOR UPDATE (bloquea la fila del toro)
    CMD->>CMD: Valida: ¿abierta? ¿monto ≥ mínimo? ¿no es el líder?
    CMD->>DBC: UPDATE ganado + INSERT puja
    CMD->>DBC: COMMIT (libera el bloqueo)
    CMD->>K: evento PUJA_REALIZADA (clave = 1, envío asíncrono)
    CMD-->>C: 202 Accepted "Puja aceptada"
    K->>QRY: entrega el evento
    QRY->>DBQ: actualiza vista_subasta + inserta historial_puja
    QRY-->>C: broadcast /topic/subasta
    QRY-->>H: broadcast /topic/subasta
    Note over C: Tarjeta: "⭐ ¡Vas ganando!"
    Note over H: Tarjeta actualizada + marcador en vivo
```

## Paso a paso

| # | Dónde | Qué pasa | Patrón / tecnología |
|---|---|---|---|
| 1 | Navegador | Carlos pulsa **🔨 Pujar**; se envía un **command** | Cliente-servidor |
| 2-3 | Command | Bloquea la fila del toro y valida las reglas de negocio | CQRS (escritura) + PostgreSQL |
| 4-5 | Supabase | Guarda la puja y confirma la transacción | PostgreSQL (ACID) |
| 6 | Command → Kafka | Publica `PUJA_REALIZADA` **después del commit**, de forma asíncrona | Pila de mensajería |
| 7 | Command → Navegador | Responde `202 Accepted`. **No** devuelve la vista | CQRS |
| 8 | Kafka → Query | Entrega el evento en orden (misma partición por toro) | Pila de mensajería |
| 9 | Query → Supabase | Actualiza el modelo de lectura | CQRS (lectura) |
| 10-11 | Query → Navegadores | **Un** mensaje a `/topic/subasta` → llega a **todos** | Broadcast |

## ¿Qué pasa si…?

| Situación | Resultado |
|---|---|
| **Dos compradores pujan en el mismo milisegundo** | El bloqueo de fila los pone en fila: el primero gana y el segundo recibe *"La puja mínima es $…"* |
| **La puja es muy baja** | Command responde `409` con el mínimo; nada se guarda ni se publica |
| **El servicio Query está apagado** | Command acepta la puja y Kafka guarda el evento; cuando Query vuelve, lo procesa y actualiza las pantallas |
| **Kafka está apagado** | La puja queda guardada en `subasta_command`, pero no se difunde (ver [limitaciones](10-Decisiones-de-Diseno#limitación-conocida)) |
| **Un evento llega dos veces** | La proyección es idempotente: no se duplican pujas |
| **El navegador pierde la conexión** | El cliente STOMP se reconecta solo y recarga los datos con una query |

## Flujos de los otros commands

* **RegistrarGanado:** igual, pero el evento es `GANADO_REGISTRADO` y en todos los navegadores **aparece una tarjeta nueva**.
* **CerrarSubasta:** el evento es `SUBASTA_CERRADA`; en todas las pantallas aparece el sello **VENDIDO** (o **DESIERTA**) y el ganador recibe *"🏆 ¡Felicitaciones!"*.

➡️ Siguiente: [Justificación técnica](09-Justificacion-Tecnica)
