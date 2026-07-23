# cluster-pizzeros

Capa física de la cocina de pizzeros: un **cluster local por sucursal** que orquesta los nodos por estación (confección → cocción → finales + almacenado), **hostea el front** (`front-pizzeros-web` self-hosted) y sincroniza con Supabase a través de `bff-pizzeros`. Decisión en [ADR-0007](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0007-cluster-local-de-cocina-pizzeros.md).

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-0005](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0005-nomenclatura-de-repositorios.md) (capa nueva `cluster`); todavía sin código.

## Contexto

Parte del sistema [BoRR Pizzería](https://github.com/BoRR-Pizzeria). La arquitectura, los flujos de negocio y las decisiones viven en la [documentación de la organización](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/README.md).

- **Local-first**: el cluster es la **fuente de verdad operativa** en cocina, sobre una **LAN local no visible**. Si se cae internet, la cocina sigue operando y reconcilia al reconectar.
- **Nodos** por estación (Raspberry Pi / ESP32 / server): usan el front que sirve el cluster y le envían actualizaciones. El celular del repartidor **no es un nodo** (es la [app de repartidores](https://github.com/BoRR-Pizzeria/front-repartidores-web)).
- **Sincroniza con el cloud vía `bff-pizzeros`** (puente cloud ↔ cluster), no directo con Supabase.
- Mantiene un **buffer por estación** y coordina los traspasos (ver [flujo de cocina en cluster](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/flujos/cocina-cluster.md)).

## Responsabilidades del repo

- Red wifi entre nodos sobre la LAN local.
- Self-hosting y visualización del front (`front-pizzeros-web`).
- Sincronización con `bff-pizzeros` (pull de pedidos, push de estados) y reconciliación.
- Buffers por estación y su máquina de estados.

## Pendiente (I+D en [docs-organizacion](https://github.com/BoRR-Pizzeria/docs-organizacion))

- Hardware por nodo (Raspberry Pi / ESP32 / server).
- Cómo el cluster hostea el front (un nodo, todos, réplica).
- Protocolo de sync cluster ↔ `bff-pizzeros` ↔ Supabase (idempotencia, conflictos).

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
