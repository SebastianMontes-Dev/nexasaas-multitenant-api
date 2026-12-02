# NexaSaaS

**API de comercio electrónico multi-inquilino (SaaS B2B/B2C).** Varias tiendas comparten la misma aplicación y la misma base de datos, y cada una ve solo sus propios datos: catálogo, carrito, pedidos, pagos, envíos y reportes.

![Java 21](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![Spring Boot 3.4](https://img.shields.io/badge/Spring_Boot-3.4-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Elasticsearch 8](https://img.shields.io/badge/Elasticsearch-8-005571?logo=elasticsearch&logoColor=white)
![Redis 7](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
[![CI](https://github.com/SebastianMontes-Dev/nexasaas-multitenant-api/actions/workflows/ci.yml/badge.svg)](https://github.com/SebastianMontes-Dev/nexasaas-multitenant-api/actions/workflows/ci.yml)

> Proyecto personal de aprendizaje, construido con criterios de producción.
>
> **Página del proyecto:** [sebastianmontes-dev.github.io/nexasaas-multitenant-api](https://sebastianmontes-dev.github.io/nexasaas-multitenant-api/) (GitHub Pages, carpeta `docs/`).

## El problema

Una plataforma SaaS de comercio electrónico atiende a muchas tiendas a la vez. Darle a cada una su propia base de datos encarece la operación; compartir una sola obliga a garantizar que ninguna tienda pueda leer ni modificar los datos de otra. NexaSaaS resuelve ese aislamiento dentro de una única base compartida, y sobre él construye el flujo completo de una tienda en línea.

## Qué hace

- **Aislamiento por inquilino.** Cada petición se asocia a un inquilino (cabecera `X-Inquilino-ID` validada contra el usuario autenticado) y Hibernate aplica un filtro por fila (`@Filter`) a todas las consultas. Hay pruebas que verifican que un inquilino no ve los datos de otro.
- **Catálogo y búsqueda.** Productos con variantes (talla, color) en PostgreSQL y una copia de lectura en Elasticsearch para búsqueda de texto completo (CQRS), sincronizada mediante eventos de dominio.
- **Carrito, pedidos e inventario.** Carrito activo en Redis; reserva de inventario con bloqueo optimista (`@Version`) para evitar sobreventas; cupones de descuento.
- **Pagos y facturas.** Pagos y reembolsos con Stripe (patrón Estrategia para las pasarelas) y factura en PDF.
- **Logística y reseñas.** Envíos con estados y seguimiento, y reseñas de productos.
- **Autenticación.** JWT sin estado, inicio de sesión con Google (OAuth2) y control de acceso por roles.
- **Integraciones.** Webhooks salientes firmados con HMAC-SHA256 (`X-NexaSaaS-Signature`), notificaciones en vivo por WebSocket (STOMP) y una consulta GraphQL de productos sobre el mismo caso de uso que expone REST.
- **Archivos y reportes.** Imágenes de productos en MinIO (compatible con S3) y reportes en Excel (Apache POI).
- **Asistente de ventas con IA.** Un endpoint que conversa con el cliente usando la API de OpenAI.
- **Resiliencia y observabilidad.** Límite de peticiones con Bucket4j, cortacircuitos con Resilience4j, métricas con Prometheus y Grafana y trazas con Zipkin.

## Arquitectura

**Monolito modular** (ver [ADR-003](docs/architecture/ADR-003-modular-monolith.md)): un solo despliegue, dividido en módulos de negocio con capas internas y dependencias hacia adentro.

```
src/main/java/com/ecommerce/
├── bootstrap/            punto de entrada
└── modulos/<dominio>/
    ├── domain/           entidades, eventos y reglas
    ├── application/      casos de uso y servicios
    └── infrastructure/   persistencia, controladores e integraciones
```

| Módulo | Responsabilidad |
|---|---|
| `identidad` | Usuarios, autenticación y JWT |
| `inquilino` | Inquilinos, planes, resolución del inquilino por petición y webhooks |
| `catalogo` | Productos y variantes |
| `busqueda` | Indexación y consulta en Elasticsearch |
| `carrito` | Carrito de compra en Redis |
| `ordenes` | Pedidos y eventos de dominio |
| `pagos` | Pasarelas de pago (Stripe) y facturas |
| `logistica`, `resenas`, `analiticas`, `ia` | Envíos, reseñas, reportes y asistente con IA |
| `notificacion` | Correos a partir de eventos de pedido |
| `compartido` | Seguridad, caché, filtro de inquilino, límites de uso y observabilidad |

**Eventos.** Los eventos de dominio se publican dentro del proceso (`ApplicationEventPublisher`), sin broker de mensajes. Los efectos externos (correos, webhooks) corren de forma asíncrona después de confirmar la transacción.

**Esquema.** Flyway es la única fuente de verdad del esquema (18 migraciones); Hibernate solo valida.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Java 21, Spring Boot 3.4 (Web, Security, Data JPA, GraphQL, WebSocket), Gradle |
| Datos | PostgreSQL 16 (Flyway), Elasticsearch 8.18, Redis 7 |
| Integraciones | Stripe, OpenAI, OAuth2 (Google), MinIO / S3, SMTP |
| Resiliencia | Resilience4j, Bucket4j |
| Observabilidad | Spring Boot Actuator, Micrometer, Prometheus, Grafana, Zipkin |
| Calidad | JUnit 5, Mockito, Testcontainers, Rest Assured, JaCoCo |
| Infraestructura | Docker, Docker Compose |
| CI | GitHub Actions: compilación, pruebas, cobertura e imagen Docker |

## Cómo levantarlo

Requisitos: **Docker Desktop** y **JDK 21**.

1. Clonar el repositorio y preparar la configuración local:

   ```bash
   git clone https://github.com/SebastianMontes-Dev/nexasaas-multitenant-api.git
   cd nexasaas-multitenant-api
   cp .env.example .env
   ```

   Las claves de Stripe, OpenAI y Google son opcionales para arrancar; sin ellas, esas integraciones no responden.

2. Levantar la infraestructura (PostgreSQL, Redis, Elasticsearch, MinIO, Mailhog, Prometheus, Grafana y Zipkin):

   ```bash
   docker compose -f docker/docker-compose.yml up -d
   ```

3. Arrancar la aplicación:

   ```bash
   ./gradlew bootRun
   ```

| Servicio | Dirección |
|---|---|
| API y Swagger UI | http://localhost:8081/swagger-ui.html |
| Métricas (Actuator) | http://localhost:8081/actuator |
| Grafana | http://localhost:3000 |
| Zipkin | http://localhost:9411 |
| Correos de prueba (Mailhog) | http://localhost:8025 |
| Consola de MinIO | http://localhost:9001 |

PostgreSQL queda en el puerto **5433** del equipo (no el 5432), para no chocar con una instalación local.

## Pruebas

```bash
./gradlew test    # pruebas unitarias y de integración, con informe de cobertura JaCoCo
./gradlew build   # compila y corre todas las pruebas
```

La suite tiene más de 550 pruebas en 91 clases. Las de integración usan Testcontainers (PostgreSQL y Elasticsearch reales) y necesitan Docker. El CI de GitHub Actions corre la suite completa en cada cambio y publica el informe de cobertura (`build/reports/jacoco/test/html/index.html` en local).

## Documentación

- [Decisiones de arquitectura (ADR)](docs/architecture/): framework, estrategia multi-inquilino, monolito modular y autenticación JWT.
- [Bitácora de cambios](docs/bitacora/README.md)
- [Hoja de ruta](ROADMAP.md)
- [Convenciones de commits, ramas y Pull Requests](CONTRIBUTING.md)

## Estado del proyecto

En desarrollo activo. Los módulos listados arriba están implementados y cubiertos por pruebas; la capa GraphQL es intencionalmente mínima (una consulta). Los siguientes pasos están en la [hoja de ruta](ROADMAP.md).

## Licencia

Proyecto personal. Sin licencia de uso externo definida.
