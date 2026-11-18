# 1. Problemática

## Contexto

En Colombia las **subastas ganaderas** son el mecanismo tradicional para comprar y vender toros, vacas, novillos y lotes de ganado. Normalmente funcionan así:

* Los animales pasan por una **pista** dentro de un recinto.
* Un **subastador** anuncia el ejemplar y su precio base.
* Los compradores **pujan a viva voz** o levantando la mano.
* El subastador **baja el martillo** y adjudica el animal a la oferta más alta.

## Problemas del modelo tradicional

| Problema | Consecuencia |
|---|---|
| **Presencialidad obligatoria** | El comprador tiene que viajar hasta el recinto; quien está lejos no puede participar |
| **Información que no llega a todos a la vez** | Un comprador que no escuchó la última puja puede ofrecer menos de lo que ya se ofreció |
| **Pujas simultáneas** | Si dos personas ofrecen al mismo tiempo, no hay un árbitro objetivo que decida quién fue primero |
| **Poca trazabilidad** | No queda un registro ordenado de quién pujó, cuánto y a qué hora |
| **Escala limitada** | El número de compradores está limitado por el espacio físico |

## ¿Qué necesitamos construir?

Una plataforma digital de subasta **en tiempo real** que:

1. Permita que **muchos compradores**, cada uno desde su dispositivo, participen **simultáneamente**.
2. **Difunda al instante** cada novedad (nuevo ejemplar, nueva puja, subasta cerrada) a **todos** los conectados.
3. Tenga **un único árbitro** (el servidor) que valide cada puja y garantice que **nunca haya dos ganadores**.
4. **Registre de forma permanente** toda la actividad (ejemplares, pujas, ganadores).
5. Soporte **muchas consultas** (todos mirando el tablero) sin afectar las **escrituras** (las pujas).

## Retos técnicos que esto implica

* **Tiempo real:** las pantallas deben actualizarse sin que el usuario recargue → **Broadcast**.
* **Muchas lecturas vs. pocas escrituras:** N compradores consultan y solo algunos pujan → **CQRS**.
* **Desacoplamiento y tolerancia a fallos:** si una parte del sistema se cae, no se deben perder pujas → **Pila de mensajería (Kafka)**.
* **Consistencia del dinero:** dos pujas simultáneas no pueden ganar ambas → **PostgreSQL con transacciones y bloqueos**.
* **Varios usuarios contra un mismo sistema central** → **Arquitectura cliente-servidor**.

➡️ Siguiente: [Requerimientos](02-Requerimientos)
