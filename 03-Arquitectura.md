# 3. Arquitectura general

## Vista de componentes

```mermaid
flowchart LR
    CL["🖥️ Apps clientes (navegadores)<br/>Compradores 1..N + Subastador"]

    subgraph CMD["subasta-command :8081 · ESCRITURA"]
        CC["REST Commands (POST)"] --> CS["Reglas de negocio<br/>+ bloqueo de fila"]
    end
    DBC[("☁️ Supabase PostgreSQL<br/>esquema subasta_command")]
    K{{"Apache Kafka<br/>topic subasta-eventos"}}
    subgraph QRY["subasta-query :8082 · LECTURA"]
        QL["Consumidor Kafka"] --> QP["Proyección"]
        QP --> BR["Broadcast STOMP<br/>/topic/subasta"]
        QC["REST Queries (GET)"]
    end
    DBQ[("☁️ Supabase PostgreSQL<br/>esquema subasta_query")]

    CL -- "1. POST pujar / registrar / cerrar" --> CC
    CS -- "2. guarda" --> DBC
    CS -- "3. evento tras el commit" --> K
    K -- "4. consume" --> QL
    QP -- "5. actualiza vista" --> DBQ
    BR -. "6. push 1 → N (WebSocket)" .-> CL
    CL -- "GET listar / historial / ganador" --> QC
    QC -- lee --> DBQ
```

## Cliente-servidor

| Rol | Componente | Responsabilidad |
|---|---|---|
| **Servidor** | `subasta-command` (puerto 8081) | Recibe las órdenes de escritura y decide si son válidas |
| **Servidor** | `subasta-query` (puerto 8082) | Responde consultas, difunde novedades y sirve la página web |
| **Cliente** | Sala de compradores (`index.html`) | Muestra las tarjetas, permite pujar y recibe avisos |
| **Cliente** | Panel del subastador (`admin.html`) | Publica ejemplares, cierra subastas y muestra la bitácora de eventos |

Los clientes son **livianos**: no deciden nada, solo muestran información y envían intenciones. El **servidor es el árbitro único**, y eso es lo que garantiza que la subasta sea justa.

## ¿Qué corre dónde?

| Componente | Ubicación |
|---|---|
| Servicios Command y Query | PC del expositor (localhost) |
| Apache Kafka | PC del expositor (`localhost:9092`) |
| Base de datos PostgreSQL | **Nube (Supabase)** |
| Clientes | Cualquier navegador, incluso celulares en la misma red |

## Estructura del repositorio

```
subasta-ganadera/
├── subasta-events/     → Contrato de eventos compartido (SubastaEvento, enums)
├── subasta-command/    → ESCRITURA: controller, service, domain, repository, messaging
├── subasta-query/      → LECTURA: messaging (consumer), readmodel, broadcast, controller
│   └── resources/static → Frontend: index.html, admin.html, css, js, img
├── infra/supabase/     → Scripts SQL (crear tablas, reiniciar, consultas)
├── scripts/windows|linux → Scripts numerados para arrancar todo
└── docs/               → Justificación, guion de demo, peticiones HTTP
```

## Módulo compartido `subasta-events`

Contiene el **contrato** de los mensajes que viajan por Kafka. Lo usan Command (para producir) y Query (para consumir), de modo que los dos hablan exactamente el mismo idioma:

* `SubastaEvento`: `eventoId`, `tipo`, `fecha`, `ganado` y `puja`.
* `TipoEvento`: `GANADO_REGISTRADO`, `PUJA_REALIZADA` y `SUBASTA_CERRADA`.
* `GanadoDatos` y `PujaDatos`: la "fotografía" de los datos en el momento del evento.

➡️ Siguiente: [Patrón CQRS](04-Patron-CQRS)
