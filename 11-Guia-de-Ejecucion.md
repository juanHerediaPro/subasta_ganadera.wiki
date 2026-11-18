# 11. Guía de ejecución

## Requisitos

| Herramienta | Versión |
|---|---|
| Java (JDK) | 17 o superior, con `JAVA_HOME` configurado |
| Apache Kafka | 4.4.0, en `localhost:9092` |
| Cuenta de Supabase | Proyecto creado (plan gratuito) |
| Internet | Para conectarse a Supabase |
| Maven | **No hace falta**: el proyecto trae `mvnw` |

## Configuración inicial (una sola vez)

1. **Crear las tablas:** en Supabase, abre **SQL Editor**, ejecuta `infra/supabase/01-crear-tablas.sql` y pulsa **Run**.
2. **Configurar la conexión:** copia `.env.example` como `.env` y completa los datos del **Session pooler** (botón **Connect** en Supabase):
   ```properties
   DB_HOST=aws-0-<region>.pooler.supabase.com
   DB_PORT=5432
   DB_NAME=postgres
   DB_USER=postgres.<id-del-proyecto>
   DB_PASSWORD=********
   DB_SSLMODE=require
   ```
3. **Compilar:**
   ```powershell
   .\scripts\windows\3-compilar.bat
   ```

## Arranque (cada vez)

Cada componente va en su propia terminal, que debe quedar abierta.

| # | Terminal | Comando | Esperar a ver |
|---|---|---|---|
| 1 | Kafka | `cd C:\kafka\kafka_2.13-4.4.0` y luego `.\bin\windows\kafka-server-start.bat .\config\server.properties` | `Kafka Server started` |
| 2 | Command | `.\scripts\windows\4-iniciar-command.bat` | `Started CommandApplication` |
| 3 | Query | `.\scripts\windows\5-iniciar-query.bat` | `Started QueryApplication` |
| 4 | Eventos (opcional) | `.\bin\windows\kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic subasta-eventos --from-beginning` | Los JSON de cada evento |

## Abrir la aplicación

| Cliente | Dirección |
|---|---|
| Panel del subastador | `http://localhost:8082/admin.html` |
| Sala de compradores | `http://localhost:8082` (abre varias ventanas) |
| Desde otro dispositivo | `http://IP-DEL-PC:8082` |

## Reiniciar la demo desde cero

1. Detén Command y Query.
2. En Supabase ejecuta `infra/supabase/02-reiniciar-datos.sql`.
3. Borra el topic: `.\bin\windows\kafka-topics.bat --bootstrap-server localhost:9092 --delete --topic subasta-eventos`.
4. Vuelve a arrancar Command y Query.

## Solución de problemas

| Síntoma | Solución |
|---|---|
| `Timed out waiting for a node assignment` | Kafka está apagado |
| `Falta el archivo .env` | Crear `.env` en la raíz del proyecto |
| `password authentication failed` | Revisar la contraseña o el usuario `postgres.<id>` |
| `UnknownHostException` | Usar el host del **Session pooler**, no la conexión directa |
| La puja se acepta pero no llega a otras ventanas | Kafka o Query caídos |
| Supabase no responde | El proyecto puede estar **pausado**: reactivarlo desde el panel |

➡️ Siguiente: [Guion de demostración](12-Guion-de-Demostracion)
