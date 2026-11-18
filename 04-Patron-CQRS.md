# 4. Patrón CQRS

## ¿Qué es?

**CQRS** (*Command Query Responsibility Segregation*) separa el sistema en dos partes:

* **Commands (escritura):** operaciones que **cambian** el estado. Validan reglas y guardan datos. No devuelven vistas.
* **Queries (lectura):** operaciones que **solo consultan**. Nunca modifican nada.

Cada lado tiene **su propio modelo de datos**, optimizado para lo que hace.

## ¿Dónde se aplica en el proyecto?

| | Lado Command (escritura) | Lado Query (lectura) |
|---|---|---|
| Microservicio | `subasta-command` · puerto **8081** | `subasta-query` · puerto **8082** |
| Endpoints | Solo **POST** | Solo **GET** |
| Esquema en Supabase | `subasta_command` | `subasta_query` |
| Tablas | `ganado`, `puja` (**normalizadas**) | `vista_subasta`, `historial_puja` (**desnormalizadas**) |
| Clases clave | `SubastaCommandController`, `SubastaCommandService` | `SubastaQueryController`, `SubastaQueryService`, `ProyeccionService` |
| Responsabilidad | Reglas de negocio y concurrencia | Responder rápido a muchos clientes |

## Commands implementados

| Command | Endpoint | Qué valida |
|---|---|---|
| **RegistrarGanado** | `POST /api/command/ganado` | Campos obligatorios y código único |
| **RealizarPuja** | `POST /api/command/ganado/{id}/pujas` | Subasta abierta, monto ≥ mínimo, que no sea el mismo líder |
| **CerrarSubasta** | `POST /api/command/ganado/{id}/cerrar` | Que siga abierta |

La respuesta de un command **solo confirma** que fue aceptado (por ejemplo `202 Accepted`). **No devuelve la vista actualizada**: esa llega por el lado Query y el broadcast.

## Queries implementadas

| Query | Endpoint |
|---|---|
| Listar ganado (todo / por estado) | `GET /api/query/ganado?estado=EN_SUBASTA` |
| Ganado disponible | `GET /api/query/ganado/disponibles` |
| Detalle de un ejemplar | `GET /api/query/ganado/{id}` |
| Historial de pujas | `GET /api/query/ganado/{id}/pujas` |
| Ganador actual o definitivo | `GET /api/query/ganado/{id}/ganador` |
| Marcador en vivo | `GET /api/query/pujas/recientes?limite=20` |
| Estadísticas | `GET /api/query/estadisticas` |

## Modelo de escritura vs. modelo de lectura

**Escritura (normalizado):** cada dato vive en un solo lugar. Para saber el nombre del animal de una puja hay que hacer un JOIN.

```
ganado (id, codigo, nombre, tipo, raza, peso_kg, precio_base, puja_actual, comprador_lider, estado, version…)
puja   (id, ganado_id → ganado.id, comprador, monto, fecha)
```

**Lectura (desnormalizado):** los datos ya vienen listos para pintar la pantalla, sin JOINs.

```
vista_subasta  (ganado_id, codigo, nombre, puja_actual, puja_minima, comprador_lider, total_pujas, ganador…)
historial_puja (puja_id, ganado_id, codigo_ganado, nombre_ganado, comprador, monto, fecha)
```

`puja_minima` y `ganador` ya están calculados, y el historial ya trae el nombre del animal.

## ¿Por qué CQRS en una subasta?

1. **Hay muchas más lecturas que escrituras.** Con 30 compradores mirando, cada puja provoca 30 actualizaciones de pantalla. Separar la lectura evita que esas consultas compitan con las pujas.
2. **Las reglas viven en un solo lugar.** Solo el lado Command decide si una puja es válida, y el lado Query nunca escribe.
3. **Cada lado escala por separado.** Se podrían levantar varias instancias de Query sin tocar Command.
4. **Cada modelo está optimizado:** el de escritura para la integridad y el de lectura para la velocidad.

## ¿Cómo se mantienen sincronizados?

Mediante **eventos** que viajan por Kafka. Cada vez que Command cambia algo, publica un evento. Query lo consume y actualiza su modelo. A esto se le llama **consistencia eventual**: la vista se actualiza unos milisegundos después de la escritura.

➡️ Siguiente: [Pila de mensajería (Kafka)](05-Pila-de-Mensajeria-Kafka)
