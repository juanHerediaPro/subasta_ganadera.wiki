# 13. API y endpoints

## Commands: `subasta-command` (puerto 8081)

| Método | Ruta | Cuerpo | Respuestas |
|---|---|---|---|
| POST | `/api/command/ganado` | `{codigo, nombre, tipo, raza, pesoKg, cantidad, precioBase, imagenUrl?}` | `201` creado · `400` datos inválidos · `409` código repetido |
| POST | `/api/command/ganado/{id}/pujas` | `{comprador, monto}` | `202` aceptada · `409` puja inválida · `404` no existe |
| POST | `/api/command/ganado/{id}/cerrar` | — | `200` cerrada · `409` ya estaba cerrada |

Ejemplo:

```http
POST http://localhost:8081/api/command/ganado/1/pujas
Content-Type: application/json

{ "comprador": "Carlos Ruiz", "monto": 9700000 }
```

Respuesta:

```json
{ "mensaje": "Puja aceptada", "ganadoId": 1, "pujaId": 2 }
```

Error de regla de negocio:

```json
{ "error": "La puja mínima para El Patrón es $ 9.800.000." }
```

## Queries: `subasta-query` (puerto 8082)

| Método | Ruta | Devuelve |
|---|---|---|
| GET | `/api/query/ganado` (`?estado=EN_SUBASTA` o `CERRADA`) | Lista de ejemplares |
| GET | `/api/query/ganado/disponibles` | Ejemplares con subasta abierta |
| GET | `/api/query/ganado/{id}` | Detalle de un ejemplar |
| GET | `/api/query/ganado/{id}/pujas` | Historial de pujas |
| GET | `/api/query/ganado/{id}/ganador` | Ganador actual o definitivo |
| GET | `/api/query/pujas/recientes?limite=20` | Últimas pujas (marcador) |
| GET | `/api/query/estadisticas` | Totales y conectados |

## Broadcast: WebSocket STOMP `ws://localhost:8082/ws`

| Destino | Contenido |
|---|---|
| `/topic/subasta` | `{tipo, mensaje, ganado, puja, eventoId, fecha}` |
| `/topic/conectados` | `{conectados: N}` |

## Eventos de Kafka: topic `subasta-eventos`

| Tipo | Clave | Contenido |
|---|---|---|
| `GANADO_REGISTRADO` | id del ejemplar | `ganado` |
| `PUJA_REALIZADA` | id del ejemplar | `ganado` + `puja` |
| `SUBASTA_CERRADA` | id del ejemplar | `ganado` (con ganador) |

El archivo `docs/peticiones.http` del repositorio trae todas estas peticiones listas para IntelliJ o Postman.

⬅️ Volver al [Inicio](Home)
