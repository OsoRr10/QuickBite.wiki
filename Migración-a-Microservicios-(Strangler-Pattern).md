<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Migración a Microservicios (Strangler Pattern)</h1>
<h2>Módulo Estrangulado: Servicio de Pagos</h2>
<hr>
<h2>Matriz de Decisión</h2>

Módulo | Consumo de Recursos | Frecuencia de Cambio | Acoplamiento con BD | Decisión
-- | -- | -- | -- | --
Autenticación | Bajo | Bajo | Alto (User model) | Mantener en Django
Restaurantes / Productos | Bajo | Bajo | Alto (FK a varios modelos) | Mantener en Django
Carrito de Compras | Medio | Medio | Alto (Cart, CartItem, Product) | Mantener en Django
Pagos (PaymentService) | Alto | Alto | Bajo (solo referencia order_id) | Estrangular → Flask
Órdenes (OrderService) | Medio | Medio | Alto (Order, OrderItem, User) | Mantener en Django


<h3>Ejemplo de uso</h3>
<p><strong>Crear un pago:</strong></p>
<pre><code class="language-json">POST /api/v2/payments/create/
{
  "order_id": 5,
  "amount": 45.00,
  "order_total": 45.00,
  "method": "CREDIT_CARD",
  "reference": "TXN-001"
}
</code></pre>
<p><strong>Respuesta exitosa (201):</strong></p>
<pre><code class="language-json">{
  "id": 1,
  "order_id": 5,
  "amount": 45.0,
  "method": "CREDIT_CARD",
  "confirmed": false,
  "reference": "TXN-001"
}
</code></pre>
<hr>
<h2>Infraestructura</h2>
<h3>Estructura de archivos añadidos</h3>
<pre><code>QuickBite/
├── Dockerfile                        ← nuevo (Django)
├── docker-compose.yml                ← nuevo
├── nginx.conf                        ← nuevo
└── flask_payment_service/
    ├── Dockerfile                    ← nuevo (Flask)
    ├── requirements.txt              ← nuevo
    └── app.py                        ← nuevo (microservicio)
</code></pre>
<h3>Levantar el sistema completo</h3>
<pre><code class="language-bash">docker-compose up --build
</code></pre>
<p>El sistema queda disponible en <code>http://localhost</code>.</p>
<hr>
<h2>Impacto esperado</h2>
<ul>
<li><strong>Resiliencia</strong>: si el servicio de pagos cae, Django sigue sirviendo el catálogo y las órdenes sin interrupción.</li>
<li><strong>Escalabilidad independiente</strong>: el microservicio de pagos puede escalarse horizontalmente sin tocar Django.</li>
<li><strong>Despliegue independiente</strong>: cambios en la lógica de pagos no requieren redeploy del monolito completo.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>