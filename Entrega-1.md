<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wiki Técnica — QuickBite Backend</h1>
<blockquote>
<p><strong>Proyecto:</strong> QuickBite — Plataforma de pedidos de comida a domicilio
<strong>Curso:</strong> Arquitectura de Software 2026
<strong>Entrega:</strong> No. 1 — Núcleo de Negocio y Exposición de API Profesional</p>
</blockquote>
<hr>
<h2>Tabla de Contenidos</h2>
<ol>
<li><a href="https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#1-justificaci%C3%B3n-de-la-estructura-de-carpetas">Justificación de la Estructura de Carpetas</a></li>
<li><a href="https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#2-diagrama-de-secuencia--creaci%C3%B3n-de-una-orden">Diagrama de Secuencia — Funcionalidad más Compleja</a></li>
<li><a href="https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#3-estrategia-de-api-gateway--visi%C3%B3n-de-escalabilidad">Estrategia de API Gateway — Visión de Escalabilidad</a></li>
<li><a href="https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#4-patrones-creacionales-implementados">Patrones Creacionales Implementados</a></li>
<li><a href="https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#5-principios-solid-aplicados">Principios SOLID Aplicados</a></li>
</ol>
<hr>
<h2>1. Justificación de la Estructura de Carpetas</h2>
<pre><code>QuickBite/
├── config/                        # Configuración global del proyecto Django
│   ├── settings.py
│   ├── urls.py                    # Enrutador raíz
│   └── wsgi.py
│
└── orders/                        # Módulo principal de negocio
    ├── domain/                    # Capa de Dominio
    │   └── order_builder.py       # Builder para construcción de Orders
    │
    ├── infra/                     # Capa de Infraestructura
    │   ├── notifiers.py           # Implementaciones concretas de notificación
    │   └── notifier_factory.py    # Factory para instanciar notificadores
    │
    ├── migrations/                # Control de versiones del esquema de BD
    ├── models.py                  # Entidades de persistencia (solo campos)
    ├── serializers.py             # Contratos de entrada/salida de la API
    ├── services.py                # Lógica de negocio (OrderService, CartService, PaymentService)
    ├── views.py                   # Capa de presentación — traduce HTTP a servicios
    ├── urls.py                    # Rutas del módulo
    ├── admin.py                   # Registro en el panel de administración
    └── tests.py                   # Pruebas unitarias por servicio
</code></pre>
<h3>¿Por qué esta estructura?</h3>
<p>La arquitectura sigue el patrón de <strong>Layered Architecture</strong> con separación explícita en cuatro capas:</p>

Capa | Carpeta / Archivo | Responsabilidad
-- | -- | --
Dominio | domain/ | Objetos de construcción compleja, reglas de negocio puras sin dependencias de framework
Aplicación | services.py | Orquestación de flujos de negocio. Único lugar donde vive la lógica
Infraestructura | infra/ | Detalles técnicos externos: email, SMS, pasarelas. Reemplazables sin tocar el negocio
Presentación | views.py, serializers.py | Traducción entre HTTP y el lenguaje del dominio


<h3>Ejemplos de Request/Response</h3>
<h4>POST <code>/api/orders/create/</code> — 201 Created</h4>
<pre><code class="language-json">// Request
{
  "items": [{"product_id": 1, "quantity": 2}],
  "discount": 10
}

// Response 201
{
  "id": 1,
  "status": "PENDING",
  "discount": 10,
  "total": 39600.00,
  "created_at": "2026-03-04T22:00:00Z",
  "items": [{"product": "Smash Burger", "quantity": 2, "unit_price": 22000}]
}
</code></pre>
<h4>POST <code>/api/orders/create/</code> — 400 Bad Request</h4>
<pre><code class="language-json">// Request con cantidad inválida
{"items": [{"product_id": 1, "quantity": -1}]}

// Response 400
{"items": [{"quantity": ["Ensure this value is greater than or equal to 1."]}]}
</code></pre>
<h4>POST <code>/api/orders/create/</code> — 404 Not Found</h4>
<pre><code class="language-json">// Request con producto inexistente
{"items": [{"product_id": 9999, "quantity": 1}]}

// Response 404
{"error": "Producto con id 9999 no encontrado"}
</code></pre>
<h4>POST <code>/api/orders/create/</code> — 409 Conflict</h4>
<pre><code class="language-json">// Request con stock insuficiente
{"items": [{"product_id": 1, "quantity": 9999}]}

// Response 409
{"error": "Not enough stock for 'Smash Burger'. Available: 50, requested: 9999"}
</code></pre></body></html><!--EndFragment-->
</body>
</html># Wiki Técnica — QuickBite Backend

> **Proyecto:** QuickBite — Plataforma de pedidos de comida a domicilio
> **Curso:** Arquitectura de Software 2026
> **Entrega:** No. 1 — Núcleo de Negocio y Exposición de API Profesional

---

## Tabla de Contenidos

1. [[Justificación de la Estructura de Carpetas](https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#1-justificaci%C3%B3n-de-la-estructura-de-carpetas)](#1-justificación-de-la-estructura-de-carpetas)
2. [[Diagrama de Secuencia — Funcionalidad más Compleja](https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#2-diagrama-de-secuencia--creaci%C3%B3n-de-una-orden)](#2-diagrama-de-secuencia--creación-de-una-orden)
3. [[Estrategia de API Gateway — Visión de Escalabilidad](https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#3-estrategia-de-api-gateway--visi%C3%B3n-de-escalabilidad)](#3-estrategia-de-api-gateway--visión-de-escalabilidad)
4. [[Patrones Creacionales Implementados](https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#4-patrones-creacionales-implementados)](#4-patrones-creacionales-implementados)
5. [[Principios SOLID Aplicados](https://claude.ai/chat/db535a25-c4f6-4343-82d1-4fbcf4b41dcf#5-principios-solid-aplicados)](#5-principios-solid-aplicados)

---

## 1. Justificación de la Estructura de Carpetas

```
QuickBite/
├── config/                        # Configuración global del proyecto Django
│   ├── settings.py
│   ├── urls.py                    # Enrutador raíz
│   └── wsgi.py
│
└── orders/                        # Módulo principal de negocio
    ├── domain/                    # Capa de Dominio
    │   └── order_builder.py       # Builder para construcción de Orders
    │
    ├── infra/                     # Capa de Infraestructura
    │   ├── notifiers.py           # Implementaciones concretas de notificación
    │   └── notifier_factory.py    # Factory para instanciar notificadores
    │
    ├── migrations/                # Control de versiones del esquema de BD
    ├── models.py                  # Entidades de persistencia (solo campos)
    ├── serializers.py             # Contratos de entrada/salida de la API
    ├── services.py                # Lógica de negocio (OrderService, CartService, PaymentService)
    ├── views.py                   # Capa de presentación — traduce HTTP a servicios
    ├── urls.py                    # Rutas del módulo
    ├── admin.py                   # Registro en el panel de administración
    └── tests.py                   # Pruebas unitarias por servicio
```

### ¿Por qué esta estructura?

La arquitectura sigue el patrón de **Layered Architecture** con separación explícita en cuatro capas:

| Capa | Carpeta / Archivo | Responsabilidad |
|---|---|---|
| **Dominio** | `domain/` | Objetos de construcción compleja, reglas de negocio puras sin dependencias de framework |
| **Aplicación** | `services.py` | Orquestación de flujos de negocio. Único lugar donde vive la lógica |
| **Infraestructura** | `infra/` | Detalles técnicos externos: email, SMS, pasarelas. Reemplazables sin tocar el negocio |
| **Presentación** | `views.py`, `serializers.py` | Traducción entre HTTP y el lenguaje del dominio |

**Principio guía:** La capa de presentación (`views.py`) no sabe cómo funciona el negocio. La capa de negocio (`services.py`) no sabe que existe HTTP. Esto garantiza que cada capa pueda evolucionar o testearse de forma independiente.

---

## 2. Diagrama de Secuencia — Creación de una Orden

La funcionalidad más compleja del sistema es `POST /orders/orders/create/`, ya que involucra cinco capas, dos patrones creacionales, validaciones de negocio y una notificación asíncrona.

```
Cliente            CreateOrderAPIView     OrderService         OrderBuilder        NotificationFactory
   │                      │                    │                    │                     │
   │  POST /orders/create/│                    │                    │                     │
   │─────────────────────▶│                    │                    │                     │
   │                      │                    │                    │                     │
   │                      │ OrderCreateSerializer.is_valid()        │                     │
   │                      │────────────────────────────────────────▶│                     │
   │                      │◀────────────────────────────────────────│                     │
   │                      │  validated_data                         │                     │
   │                      │                    │                    │                     │
   │                      │ Product.objects.get(id) x N             │                     │
   │                      │──────────────────────────────────────────────────────────────▶│
   │                      │                    │                    │                     │
   │                      │ create_order(user, items, discount)     │                     │
   │                      │───────────────────▶│                    │                     │
   │                      │                    │                    │                     │
   │                      │                    │ validate_stock() x N                     │
   │                      │                    │────────────────────────────────────────▶ │
   │                      │                    │                    │                     │
   │                      │                    │ OrderBuilder()     │                     │
   │                      │                    │───────────────────▶│                     │
   │                      │                    │ .for_user(user)    │                     │
   │                      │                    │───────────────────▶│                     │
   │                      │                    │ .add_item(p, q) x N│                     │
   │                      │                    │───────────────────▶│                     │
   │                      │                    │ .with_discount(d)  │                     │
   │                      │                    │───────────────────▶│                     │
   │                      │                    │ .build()           │                     │
   │                      │                    │───────────────────▶│                     │
   │                      │                    │                    │ Order.objects.create()
   │                      │                    │                    │──────────────────────
   │                      │                    │                    │ OrderItem.objects.create() x N
   │                      │                    │                    │──────────────────────
   │                      │                    │◀───────────────────│                     │
   │                      │                    │    order           │                     │
   │                      │                    │                    │                     │
   │                      │                    │ reduce_stock() x N │                     │
   │                      │                    │────────────────────────────────────────▶ │
   │                      │                    │                    │                     │
   │                      │                    │ NotificationFactory.get_notifier("email")│
   │                      │                    │──────────────────────────────────────────▶
   │                      │                    │◀─────────────────────────────────────────│
   │                      │                    │    notifier (Mock o Real según ENV)      │
   │                      │                    │                    │                     │
   │                      │                    │ notifier.send(email, mensaje)            │
   │                      │                    │──────────────────────────────────────────▶
   │                      │                    │                    │                     │
   │                      │◀───────────────────│                    │                     │
   │                      │       order        │                    │                     │
   │                      │                    │                    │                     │
   │                      │ OrderOutputSerializer(order)            │                     │
   │◀─────────────────────│                    │                    │                     │
   │   HTTP 201 Created   │                    │                    │                     │
```

### Códigos de respuesta

| Escenario | Código HTTP |
|---|---|
| Orden creada exitosamente | `201 Created` |
| Datos de entrada inválidos (serializer) | `400 Bad Request` |
| Producto no encontrado | `404 Not Found` |
| Stock insuficiente / validación de negocio | `409 Conflict` |

---

## 3. Estrategia de API Gateway — Visión de Escalabilidad

### Situación actual

El sistema expone actualmente un único módulo (`orders`) bajo el prefijo `/orders/`. La arquitectura está diseñada para escalar hacia un esquema de **microservicios detrás de un API Gateway** sin necesidad de reescribir la lógica de negocio.

### Arquitectura objetivo con API Gateway

```
                        ┌─────────────────────────┐
                        │       API GATEWAY        │
                        │  (Kong / AWS API GW /    │
                        │   nginx + rate limiting) │
                        └────────────┬─────────────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              │                      │                      │
              ▼                      ▼                      ▼
   ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
   │  orders-service  │   │  users-service   │   │ payment-service  │
   │  :8001           │   │  :8002           │   │  :8003           │
   │  (QuickBite)     │   │  (Auth / Perfiles│   │  (Pagos /        │
   │                  │   │   Direcciones)   │   │   Facturación)   │
   └──────────────────┘   └──────────────────┘   └──────────────────┘
```

### ¿Por qué el diseño actual ya está preparado?

**1. Sin estado en la capa de presentación**
Las `APIView` no guardan estado entre peticiones. Cada request es completamente independiente, lo cual es el requisito fundamental para escalar horizontalmente detrás de un gateway.

**2. Servicios inyectables y sin acoplamiento HTTP**
`OrderService`, `CartService` y `PaymentService` son clases puras que no dependen de `request` ni de Django directamente. Esto significa que pueden ser expuestos también por otros protocolos (gRPC, mensajería) sin modificaciones.

**3. Factory desacoplada del entorno**
`NotificationFactory` usa la variable de entorno `ENV_TYPE` para decidir qué implementación usar. En un despliegue con múltiples servicios, cada instancia puede configurarse independientemente sin cambiar código.

**4. Separación de módulos con prefijos de URL claros**
```python
# config/urls.py
path('orders/', include('orders.urls')),
```
Cada módulo tiene su propio prefijo. Al momento de extraerlo como microservicio independiente, solo se cambia el `include()` por una llamada al servicio externo.

### Responsabilidades que asumiría el Gateway

| Responsabilidad | Estado actual | Con API Gateway |
|---|---|---|
| Autenticación JWT | En cada servicio | Centralizada en el Gateway |
| Rate limiting | No implementado | Gateway lo maneja por cliente |
| Logging / Trazabilidad | Por aplicación | Centralizado (Datadog, ELK) |
| Balanceo de carga | No aplica (monolito) | Round-robin entre instancias |
| SSL/TLS | Por servicio | Terminación en el Gateway |

---

## 4. Patrones Creacionales Implementados

### Builder — `orders/domain/order_builder.py`

**Entidad objetivo:** `Order` (la más compleja del sistema, ya que implica crear también múltiples `OrderItem` asociados y coordinar stock).

**Justificación:** Una `Order` no puede crearse válida en un solo paso. Requiere: un usuario, al menos un ítem con su precio de snapshot, y opcionalmente un descuento. El Builder permite construir este objeto paso a paso, garantizando que solo se persiste cuando está completamente configurado (método `build()`).

```python
order = (
    OrderBuilder()
    .for_user(user)          # Paso 1: asignar usuario
    .add_item(product, 2)    # Paso 2: agregar ítems (repetible)
    .with_discount(10)       # Paso 3: configurar descuento
    .build()                 # Paso 4: persistir solo cuando está listo
)
```

**Sin el Builder**, el código de creación estaría duplicado en múltiples servicios y sería propenso a crear órdenes en estado inconsistente.

---

### Factory — `orders/infra/notifier_factory.py`

**Dependencia gestionada:** Sistema de notificaciones (email real vs. mock según entorno, SMS como canal alternativo).

**Justificación:** El sistema necesita enviar notificaciones en varios flujos (creación de orden, confirmación de pago). La implementación concreta debe variar según el entorno (`DEV` usa mock para no enviar emails reales durante desarrollo; `PROD` usa el notificador real). La Factory centraliza esta decisión.

```python
# El servicio no sabe si es email real o mock:
notifier = NotificationFactory.get_notifier("email")
notifier.send(user.email, "Tu orden fue creada")
```

**Beneficio:** Agregar un nuevo canal (push notification, WhatsApp) solo requiere añadir una clase que implemente `BaseNotifier` y una línea en la Factory, sin tocar ningún servicio.

---

## 5. Principios SOLID Aplicados

| Principio | Aplicación en QuickBite |
|---|---|
| **S** — Single Responsibility | `OrderService` orquesta órdenes. `CartService` gestiona carritos. `PaymentService` maneja pagos. Cada clase tiene una única razón para cambiar. |
| **O** — Open/Closed | Agregar un nuevo canal de notificación (ej. WhatsApp) solo requiere una nueva clase `WhatsAppNotifier` y una línea en `NotificationFactory`, sin modificar código existente. |
| **L** — Liskov Substitution | `RealEmailNotifier`, `MockEmailNotifier` y `SMSNotifier` son intercambiables porque todos implementan `BaseNotifier.send()`. El servicio funciona igual con cualquiera. |
| **I** — Interface Segregation | Los serializers están divididos: `OrderCreateSerializer` (entrada) y `OrderOutputSerializer` (salida). Ningún cliente recibe más datos de los que necesita. |
| **D** — Dependency Inversion | `OrderService` no instancia `RealEmailNotifier` directamente. Depende de `NotificationFactory`, que devuelve una abstracción (`BaseNotifier`). |

---

*Wiki generada para el Entregable No. 1 — Arquitectura de Software 2026*

---

## 6. Endpoints de la API

Base URL: `http://127.0.0.1:8000/api/`

| Método | Endpoint | Autenticación | Descripción | Códigos |
|---|---|---|---|---|
| GET | `/products/` | No requerida | Lista todos los productos disponibles | 200 |
| GET | `/restaurants/` | No requerida | Lista todos los restaurantes | 200 |
| GET | `/cart/` | Requerida | Obtiene el carrito activo del usuario | 200 |
| POST | `/cart/` | Requerida | Agrega un producto al carrito | 201, 400, 404, 409 |
| GET | `/orders/` | Requerida | Lista las órdenes del usuario autenticado | 200 |
| POST | `/orders/create/` | Requerida | Crea una nueva orden | 201, 400, 404, 409 |

### Ejemplos de Request/Response

#### POST `/api/orders/create/` — 201 Created
```json
// Request
{
  "items": [{"product_id": 1, "quantity": 2}],
  "discount": 10
}

// Response 201
{
  "id": 1,
  "status": "PENDING",
  "discount": 10,
  "total": 39600.00,
  "created_at": "2026-03-04T22:00:00Z",
  "items": [{"product": "Smash Burger", "quantity": 2, "unit_price": 22000}]
}
```

#### POST `/api/orders/create/` — 400 Bad Request
```json
// Request con cantidad inválida
{"items": [{"product_id": 1, "quantity": -1}]}

// Response 400
{"items": [{"quantity": ["Ensure this value is greater than or equal to 1."]}]}
```

#### POST `/api/orders/create/` — 404 Not Found
```json
// Request con producto inexistente
{"items": [{"product_id": 9999, "quantity": 1}]}

// Response 404
{"error": "Producto con id 9999 no encontrado"}
```

#### POST `/api/orders/create/` — 409 Conflict
```json
// Request con stock insuficiente
{"items": [{"product_id": 1, "quantity": 9999}]}

// Response 409
{"error": "Not enough stock for 'Smash Burger'. Available: 50, requested: 9999"}
```