# 7. Base de datos: PostgreSQL en Supabase

## ¿Qué es?

**PostgreSQL** es un motor de base de datos relacional con **transacciones ACID** y **bloqueo de filas**. **Supabase** es un servicio en la nube que nos da un PostgreSQL administrado, accesible desde cualquier lugar.

## ¿Dónde se coloca?

En un **servidor remoto** (Supabase). Usamos **una base de datos** con **dos esquemas**, uno por cada lado de CQRS:

```mermaid
flowchart TB
    subgraph SB["☁️ Supabase · base de datos postgres"]
        subgraph E1["esquema subasta_command (ESCRITURA)"]
            G[ganado]
            P[puja]
            P -->|ganado_id| G
        end
        subgraph E2["esquema subasta_query (LECTURA)"]
            V[vista_subasta]
            H[historial_puja]
        end
    end
    CMD["subasta-command"] --> E1
    QRY["subasta-query"] --> E2
```

| Esquema | Lo usa | Tablas |
|---|---|---|
| `subasta_command` | **Solo** el servicio Command | `ganado`, `puja` |
| `subasta_query` | **Solo** el servicio Query | `vista_subasta`, `historial_puja` |

Ningún servicio toca las tablas del otro: la única forma de pasar datos de un lado al otro es **Kafka**.

## Tablas

### `subasta_command.ganado`
| Columna | Tipo | Nota |
|---|---|---|
| id | BIGINT (identity) | PK |
| codigo | VARCHAR(30) | **Único** |
| nombre, raza | VARCHAR | |
| tipo | VARCHAR(20) | TORO, VACA, NOVILLO, TERNERO, LOTE |
| peso_kg, cantidad | número | |
| precio_base, puja_actual | NUMERIC(15,2) | Dinero exacto, sin decimales flotantes |
| comprador_lider | VARCHAR(60) | Quién va ganando |
| estado | VARCHAR(20) | EN_SUBASTA, CERRADA |
| version | BIGINT | Control de concurrencia (`@Version`) |

### `subasta_command.puja`
| Columna | Tipo | Nota |
|---|---|---|
| id | BIGINT (identity) | PK |
| ganado_id | BIGINT | FK → ganado.id |
| comprador, monto, fecha | | |

### `subasta_query.vista_subasta` y `subasta_query.historial_puja`
Versiones **desnormalizadas** con todo calculado: `puja_minima`, `total_pujas`, `ganador`, y el nombre y código del animal en cada puja del historial.

## ¿Por qué PostgreSQL?

1. **Transacciones ACID:** una puja se guarda completa o no se guarda.
2. **Bloqueo de filas (`SELECT … FOR UPDATE`):** si dos compradores pujan al mismo tiempo por el mismo toro, PostgreSQL los pone en fila. El segundo ve la puja nueva y es rechazado si no la supera, así que **nunca hay dos ganadores**.
3. **`NUMERIC` para dinero:** valores exactos, sin errores de redondeo.
4. Es libre, robusto y es el motor exigido por la materia.

## ¿Por qué en la nube (Supabase)?

1. **Persistencia independiente del PC:** los datos sobreviven aunque se apague el computador del expositor.
2. **Acceso desde cualquier lugar:** el profesor puede ver los datos en el panel de Supabase durante la clase.
3. **Administrado:** respaldos, seguridad y disponibilidad los gestiona el proveedor.
4. **Preparado para desplegar:** si mañana los servicios se suben a la nube, solo cambia el archivo `.env`.

## Conexión segura

* La conexión se hace por el **Session pooler** de Supabase (puerto 5432, compatible con IPv4) y con **SSL** (`sslmode=require`).
* Las credenciales están en un archivo **`.env`** que está en `.gitignore`, así que **nunca se suben a GitHub**.
* Los esquemas `subasta_command` y `subasta_query` **no están expuestos** en la API REST pública de Supabase.

## Scripts SQL incluidos (`infra/supabase/`)

| Script | Uso |
|---|---|
| `01-crear-tablas.sql` | Crea los esquemas y las 4 tablas |
| `02-reiniciar-datos.sql` | Vacía todo para empezar la demo de cero |
| `03-consultas-utiles.sql` | Resumen, pujas, ranking de compradores, vendidos y sincronización Command ↔ Query |

➡️ Siguiente: [Flujo de una puja](08-Flujo-de-una-Puja)
