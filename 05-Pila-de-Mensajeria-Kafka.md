# 5. Pila de mensajería: Apache Kafka

## ¿Qué es?

**Apache Kafka** es una plataforma de mensajería distribuida basada en **publicación/suscripción**. Los **productores** publican mensajes en un **topic**, y los **consumidores** los leen. Kafka **guarda** los mensajes en disco, en orden, aunque nadie los esté leyendo en ese momento.

Usamos **Kafka 4.4 en modo KRaft**, que ya no necesita Zookeeper.

## ¿Dónde se coloca?

**En medio** del lado de escritura y el de lectura:

```mermaid
flowchart LR
    C["subasta-command<br/>(PRODUCTOR)<br/>KafkaEventPublisher"] -- publica --> T{{"topic: subasta-eventos<br/>3 particiones"}}
    T -- consume --> Q["subasta-query<br/>(CONSUMIDOR)<br/>SubastaEventListener"]
```

| Elemento | Valor |
|---|---|
| Broker | `localhost:9092` |
| Topic | `subasta-eventos`, creado automáticamente por la aplicación |
| Particiones | 3 |
| Clave del mensaje | id del ejemplar |
| Formato | JSON |
| Grupo consumidor | `subasta-query-group` |

## Eventos que viajan

| Evento | Cuándo se publica | Qué contiene |
|---|---|---|
| `GANADO_REGISTRADO` | Se publica un nuevo ejemplar | Fotografía completa del ejemplar |
| `PUJA_REALIZADA` | Se acepta una puja | Ejemplar actualizado + datos de la puja |
| `SUBASTA_CERRADA` | El subastador baja el martillo | Ejemplar con estado `CERRADA` y ganador |

Ejemplo real de un mensaje:

```json
{
  "eventoId": "8f2c…",
  "tipo": "PUJA_REALIZADA",
  "fecha": "2026-11-18T22:30:15Z",
  "ganado": {
    "id": 1, "codigo": "T-101", "nombre": "El Patrón", "tipo": "TORO",
    "precioBase": 9500000, "pujaActual": 9700000, "pujaMinima": 9800000,
    "compradorLider": "Carlos Ruiz", "totalPujas": 2, "estado": "EN_SUBASTA"
  },
  "puja": { "id": 2, "ganadoId": 1, "comprador": "Carlos Ruiz", "monto": 9700000 }
}
```

## ¿Por qué Kafka?

1. **Desacoplamiento:** Command no conoce a Query, solo publica eventos. Si mañana se agrega un servicio nuevo (por ejemplo, notificaciones por correo), basta con suscribirlo al topic.
2. **Comunicación asíncrona:** la puja se confirma al comprador sin esperar a que Query termine de procesarla.
3. **Tolerancia a fallos:** si Query se cae, los eventos **quedan guardados** en Kafka. Al volver, Query continúa desde el último mensaje que leyó (su *offset*) y no se pierde ninguna puja.
4. **Orden garantizado:** la clave del mensaje es el **id del ejemplar**. Kafka garantiza el orden dentro de una partición, así que las pujas de un mismo animal siempre se procesan en el orden en que ocurrieron.
5. **Registro histórico:** el topic es un historial inmutable de todo lo que pasó en el remate.

## ¿Por qué no llamar de Command a Query directamente por REST?

| REST directo | Kafka |
|---|---|
| Si Query está caído, **la puja falla** | Command sigue funcionando; el evento espera en Kafka |
| Command tiene que conocer a todos los interesados | Command solo publica; los interesados se suscriben |
| Se acoplan los tiempos de respuesta | Comunicación asíncrona |

## Detalles de implementación

* El evento se envía **después del commit** en la base de datos (`@TransactionalEventListener(phase = AFTER_COMMIT)`), así nunca se anuncia una puja que no quedó guardada.
* El consumidor es **idempotente**: si un evento llega repetido, el resultado es el mismo (ver [Decisiones de diseño](10-Decisiones-de-Diseno)).

➡️ Siguiente: [Broadcast](06-Broadcast-WebSocket)
