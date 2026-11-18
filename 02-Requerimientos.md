# 2. Requerimientos

## 2.1 Requerimientos académicos (obligatorios de la materia)

| # | Requerimiento | Cómo se cumple |
|---|---|---|
| RA1 | **Arquitectura cliente-servidor** | Dos servidores Spring Boot (`subasta-command` :8081 y `subasta-query` :8082) atienden a muchos clientes web simultáneos (sala de compradores y panel del subastador) |
| RA2 | **Patrón CQRS** | Escritura y lectura están separadas en **dos microservicios**, con **dos modelos de datos** (esquemas `subasta_command` y `subasta_query`). Command solo tiene endpoints POST; Query solo tiene GET |
| RA3 | **Pila de mensajería** | Apache Kafka comunica de forma asíncrona el lado de escritura con el de lectura mediante eventos en el topic `subasta-eventos` |
| RA4 | **Broadcast** | WebSocket + STOMP: el servidor envía un solo mensaje a `/topic/subasta` y llega a **todos** los clientes suscritos |
| RA5 | **PostgreSQL** | Base PostgreSQL alojada en la nube (Supabase) |
| RA6 | **Justificación técnica** | Ver [Justificación técnica](09-Justificacion-Tecnica) |
| RA7 | **GitHub + ejecución en clase** | Repositorio con README, scripts de arranque numerados y esta wiki |

## 2.2 Requerimientos funcionales

| # | Requerimiento | Tipo de operación |
|---|---|---|
| RF1 | El subastador puede **registrar un ejemplar**: código, nombre, tipo (toro, vaca, novillo, ternero, lote), raza, peso, cantidad de cabezas, precio base y foto opcional | Command |
| RF2 | Un comprador puede **realizar una puja** sobre un ejemplar en subasta | Command |
| RF3 | El subastador puede **cerrar la subasta** de un ejemplar (martillazo) | Command |
| RF4 | Cualquier cliente puede **listar el ganado** (todo, solo disponible o solo cerrado) | Query |
| RF5 | Cualquier cliente puede **consultar el historial de pujas** de un ejemplar | Query |
| RF6 | Cualquier cliente puede **ver el ganador actual o definitivo** de un ejemplar | Query |
| RF7 | Se muestra un **marcador en vivo** con las últimas pujas de toda la subasta | Query |
| RF8 | Se muestran **estadísticas**: ejemplares en pista, total de pujas, monto vendido y compradores conectados | Query |
| RF9 | **Todos los clientes** se enteran **al instante** de nuevos ejemplares, nuevas pujas y cierres | Broadcast |
| RF10 | El comprador recibe **avisos personales**: *"Vas ganando"*, *"¡Te superaron!"*, *"¡Ganaste!"* | Broadcast + cliente |

### Reglas de negocio

| # | Regla |
|---|---|
| RN1 | La primera puja debe ser **mayor o igual al precio base** |
| RN2 | Cada puja siguiente debe superar la actual en al menos **$100.000** (configurable) |
| RN3 | **No se puede pujar** sobre una subasta cerrada |
| RN4 | Quien va ganando **no puede pujar contra sí mismo** |
| RN5 | El **código** de cada ejemplar es único |
| RN6 | Si dos compradores pujan al mismo tiempo, **solo una** puja puede quedar como ganadora |

## 2.3 Requerimientos no funcionales

| # | Requerimiento | Cómo se resolvió |
|---|---|---|
| RNF1 | **Tiempo real**: las actualizaciones llegan en menos de un segundo | Broadcast por WebSocket (push), sin *polling* |
| RNF2 | **Consistencia en pujas simultáneas** | `SELECT … FOR UPDATE` (bloqueo de fila) + `@Version` en PostgreSQL |
| RNF3 | **Desacoplamiento y tolerancia a fallos** | Kafka guarda los eventos; si Query se cae, se pone al día al volver |
| RNF4 | **Escalabilidad de lecturas** | CQRS: el lado de lectura usa un modelo desnormalizado y escala por separado |
| RNF5 | **Seguridad de credenciales** | La contraseña de la base va en un archivo `.env` que no se sube a GitHub; la conexión usa SSL |
| RNF6 | **Usabilidad** | Interfaz con temática ganadera, botones rápidos (+100 mil, +500 mil, +1 millón), diseño adaptable a celular |
| RNF7 | **Fácil de ejecutar en clase** | Scripts numerados, Maven Wrapper (no hay que instalar Maven) y topic de Kafka creado automáticamente |

➡️ Siguiente: [Arquitectura](03-Arquitectura)
