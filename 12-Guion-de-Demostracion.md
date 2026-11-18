# 12. Guion de demostración en clase

## Preparación de la pantalla

| Posición | Ventana |
|---|---|
| Izquierda | Panel del subastador (`/admin.html`) |
| Derecha | Dos salas de compradores, con nombres distintos |
| Abajo | Consola de Kafka con los eventos |
| Otra pestaña | Panel de Supabase (SQL Editor) |

## Recorrido (~10 minutos)

| # | Acción | Qué explicar | Requerimiento |
|---|---|---|---|
| 1 | Abrir dos o tres salas con nombres distintos | Son **clientes** independientes; el contador **Conectados** sube en todas | Cliente-servidor + Broadcast |
| 2 | Panel → **Cargar 8 ejemplares de ejemplo** | Cada tarjeta aparece en **todas** las ventanas a la vez; en Kafka sale `GANADO_REGISTRADO` | CQRS + Kafka + Broadcast |
| 3 | Pujar desde la sala 1 | La sala 2 ve el cambio **sin recargar**; en la consola de Command aparece `Puja aceptada` y `Evento publicado` | Flujo completo |
| 4 | Pujar desde la sala 2 por el mismo animal | La sala 1 recibe **"⚠️ ¡Te superaron!"** | Broadcast |
| 5 | Intentar una puja baja | Command la **rechaza**: las reglas viven en el lado de escritura | CQRS |
| 6 | Abrir **"Ver historial de pujas"** | Es una **query** contra el esquema `subasta_query` | CQRS (lectura) |
| 7 | Pedir a los compañeros que entren desde el celular | Muchos clientes simultáneos | Cliente-servidor |
| 8 | Activar el **bot pujador** | Actividad continua: marcador, animaciones y bitácora | Broadcast |
| 9 | Pulsar **🔨 Cerrar** en un ejemplar | Sello **VENDIDO** en todas las pantallas; 🏆 para el ganador | Broadcast |
| 10 | En Supabase, ejecutar `03-consultas-utiles.sql` | Los datos están **en la nube**; comparar `subasta_command.ganado` con `subasta_query.vista_subasta` | PostgreSQL + CQRS |
| 11 | **Tolerancia a fallos:** cerrar Query, pujar desde una sala abierta y volver a arrancar Query | Kafka guardó el evento; Query se pone al día solo | Pila de mensajería |
| 12 | Consulta 9 del script (sincronización) | Todos los ejemplares dicen **SI**: escritura y lectura quedaron iguales vía Kafka | CQRS + Kafka |

## Frase de cierre

> "Cada puja entra por el lado de escritura, que es el único que decide. Viaja como evento por Kafka, el lado de lectura la proyecta en su propio esquema en Supabase, y desde ahí se difunde en un solo mensaje a todos los compradores conectados."

➡️ Siguiente: [API y endpoints](13-API-y-Endpoints)
