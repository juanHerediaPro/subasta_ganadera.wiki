# 6. Broadcast: WebSocket + STOMP

## ¿Qué es?

* **WebSocket:** una conexión **permanente y bidireccional** entre el navegador y el servidor. A diferencia de HTTP, el **servidor puede enviar datos sin que el cliente los pida**.
* **STOMP:** un protocolo sencillo sobre WebSocket que agrega **topics**: los clientes se **suscriben** a un destino, y todo lo que se publique ahí les llega.
* **Broadcast:** un mensaje enviado **una vez** que llega a **todos** los suscriptores (**1 → N**).

## ¿Dónde se coloca?

**En el lado Query**, después de actualizar el modelo de lectura:

```mermaid
sequenceDiagram
    participant K as Kafka
    participant Q as subasta-query
    participant DB as Supabase (subasta_query)
    participant C1 as Comprador 1
    participant C2 as Comprador 2
    participant CN as Comprador N
    K->>Q: evento PUJA_REALIZADA
    Q->>DB: actualiza vista_subasta + historial_puja
    Q-->>C1: /topic/subasta
    Q-->>C2: /topic/subasta
    Q-->>CN: /topic/subasta
```

| Elemento | Valor |
|---|---|
| Endpoint WebSocket | `ws://localhost:8082/ws` |
| Topic de la subasta | `/topic/subasta` |
| Topic de conectados | `/topic/conectados` |
| Clases | `WebSocketConfig`, `SubastaBroadcaster`, `ConexionesWebSocket` |
| Cliente JS | `js/stomp-lite.js`, un cliente STOMP propio de ~100 líneas |

## Mensajes difundidos

```json
{
  "tipo": "PUJA_REALIZADA",
  "mensaje": "Carlos Ruiz puja $ 9.700.000 por El Patrón (T-101)",
  "ganado": { "...estado actualizado del ejemplar..." },
  "puja": { "...datos de la puja..." },
  "eventoId": "8f2c…",
  "fecha": "2026-11-18T22:30:15Z"
}
```

Con ese mensaje cada navegador:

* actualiza la tarjeta del animal, con una animación;
* agrega la puja al **marcador en vivo**;
* muestra avisos personales: *"Vas ganando"*, *"¡Te superaron!"*, *"¡Ganaste!"*;
* refresca las estadísticas.

Además, `/topic/conectados` informa a todos cuántos compradores hay en línea.

## ¿Por qué broadcast y no que cada cliente pregunte?

| *Polling* (preguntar cada segundo) | Broadcast (push) |
|---|---|
| N clientes × 1 petición por segundo, **aunque nada cambie** | Un mensaje **solo cuando hay novedad** |
| Retraso de hasta 1 segundo | Llega al instante |
| Mucha carga innecesaria en el servidor | Carga mínima |

## ¿Por qué en Query y no en Command?

Porque Query difunde **solo después de guardar** en su base. Si un cliente recibe el broadcast y enseguida consulta por REST (por ejemplo, el historial), **el dato ya está**. Si difundiera Command, un cliente podría ver una puja que todavía no aparece en las consultas.

## Detalle importante: el que puja tampoco se actualiza solo

Cuando un comprador puja, su navegador **no cambia la pantalla** con la respuesta del POST. Espera el broadcast, **igual que todos los demás**. Así se ve en vivo el ciclo completo de CQRS: Command → Kafka → Query → Broadcast.

➡️ Siguiente: [Base de datos](07-Base-de-Datos-Supabase)
