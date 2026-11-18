# 10. Decisiones de diseño y cómo se resolvieron los problemas

## Problemas encontrados y su solución

| # | Problema | Solución | Dónde está en el código |
|---|---|---|---|
| 1 | **Dos compradores pujan al mismo tiempo** y ambos podrían quedar como ganadores | Bloqueo pesimista `SELECT … FOR UPDATE` + `@Version` (bloqueo optimista) como segunda barrera | `GanadoRepository.findByIdParaActualizar`, `Ganado.version` |
| 2 | **Anunciar una puja que al final no se guardó** (por ejemplo, si falla la base) | El evento se publica en Kafka **solo después del commit** | `KafkaEventPublisher` con `@TransactionalEventListener(AFTER_COMMIT)` |
| 3 | **Pujas procesadas en desorden** | La clave del mensaje en Kafka es el id del ejemplar → misma partición → orden garantizado | `KafkaEventPublisher.publicar` |
| 4 | **Eventos repetidos** (Kafka garantiza "al menos una vez") | Proyección **idempotente**: la llave primaria del historial es el id de la puja original | `ProyeccionService`, `HistorialPuja.pujaId` |
| 5 | **Query necesitaría pedirle datos a Command** | Cada evento lleva la **fotografía completa** del ejemplar (*Event-Carried State Transfer*) | `GanadoDatos` en `subasta-events` |
| 6 | **Un cliente ve la puja por broadcast, pero al consultar todavía no aparece** | Query difunde **después** de guardar en su base | `SubastaEventListener` |
| 7 | **Un comprador escribiendo un monto pierde lo escrito** cuando llega una actualización | Solo se reemplaza la tarjeta afectada y se conserva el valor escrito y el foco | `app.js` → `actualizarCard` |
| 8 | **El navegador pierde la conexión** | El cliente STOMP se reconecta solo y recarga los datos con queries | `stomp-lite.js`, `app.js` |
| 9 | **Sin Internet en el salón no cargarían librerías externas** | Cliente STOMP propio (~100 líneas), sin CDN | `js/stomp-lite.js` |
| 10 | **La contraseña de la base podría subirse a GitHub** | Credenciales en `.env` (en `.gitignore`), plantilla `.env.example` | `application.yml` → `spring.config.import` |
| 11 | **Conexión directa a Supabase solo funciona por IPv6** | Uso del **Session pooler** (IPv4, puerto 5432) | `.env` |
| 12 | **Pocas conexiones en el plan gratuito de Supabase** | Pool de máximo 4 conexiones por servicio | `hikari.maximum-pool-size` |
| 13 | **Errores técnicos poco entendibles para el usuario** | Manejador global que devuelve mensajes claros en español (`409`, `404`, `400`) | `ManejadorErrores` |
| 14 | **Demostrar en clase sin depender de cuántos compañeros pujen** | Botón para cargar 8 ejemplares de ejemplo y un **bot pujador** | `admin.js` |

## Patrones y principios aplicados

* **CQRS:** separación de escritura y lectura.
* **Event-Driven Architecture:** los servicios se comunican mediante eventos.
* **Event-Carried State Transfer:** los eventos llevan el estado completo.
* **Publish/Subscribe:** en Kafka (entre servicios) y en STOMP (hacia los navegadores).
* **Idempotent Consumer:** procesar dos veces el mismo evento no cambia el resultado.
* **Repository** (Spring Data JPA) y **DTO** para separar las entidades de lo que se expone.

## Limitación conocida

Guardar en `subasta_command` y publicar en Kafka son **dos operaciones distintas**. Si Kafka está caído justo en ese instante, la puja queda guardada pero el evento no se envía (queda registrado en el log de Command).

**Solución profesional:** el patrón **Transactional Outbox**. El evento se guarda en una tabla `outbox` dentro de la **misma transacción** que la puja, y un proceso aparte lo publica en Kafka con reintentos. Para el alcance académico queda documentado como mejora futura.

## Mejoras futuras

* Transactional Outbox.
* Autenticación de compradores (login).
* Cierre automático de la subasta por tiempo (cuenta regresiva).
* Despliegue de los servicios en la nube (por ejemplo, en contenedores).
* Varias instancias del servicio Query detrás de un balanceador.

➡️ Siguiente: [Guía de ejecución](11-Guia-de-Ejecucion)
