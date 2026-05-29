<html>
<body>
<!--StartFragment--><html><head></head><body><h1>QuickBite — Arquitectura, Despliegue y Diagrama (Entrega 2)</h1><p>Este documento resume la arquitectura actual, el patrón Estrangulador aplicado, la orquestación con Docker Compose y los pasos mínimos para desplegar en AWS Academy (EC2 + Elastic IP). Incluye diagramas Mermaid para ilustrar componentes y flujos.</p><hr><h1>Resumen</h1><ul><li><p>Monolito Django (API + frontend) servido por <code inline="">django</code>.</p></li><li><p>Microservicio Flask <code inline="">services/restaurants</code> que expone <code inline="">/restaurants/</code> y es enrutado por Nginx mediante <code inline="">/api/restaurants/</code>.</p></li><li><p>Nginx actúa como API Gateway (ruteo y timeouts) definido en <code inline="">nginx/nginx.conf</code>.</p></li><li><p>Redis + Celery para procesamiento asíncrono (notificaciones y reportes).</p></li><li><p>PostgreSQL como base de datos principal en <code inline="">db</code>.</p></li><li><p>Adapter para consumo de API de terceros (TheMealDB) en <code inline="">orders/adapters/meal_adapter.py</code>.</p></li><li><p>Cliente aliado <code inline="">orders/clients/ally_client.py</code> y endpoint <code inline="">/api/ally/info/</code>.</p></li></ul><hr><h1>Diagrama: Arquitectura lógica (Mermaid)</h1><pre><code class="language-mermaid">graph LR

    Client["Browser"]
    Nginx["NGINX API Gateway"]
    Django["Monolito Django"]
    Flask["Microservicio Restaurants Flask"]
    Postgres[("Postgres DB")]
    Redis[("Redis Broker")]
    Celery["Celery Worker"]
    Ally["Servicio Aliado 3rd Party"]

    Client --&gt;|HTTP 80| Nginx

    Nginx --&gt;|/api/restaurants/| Flask
    Nginx --&gt;|/api/ y frontend| Django

    Django --&gt; Postgres
    Flask --&gt; Postgres

    Django --&gt; Redis
    Redis --&gt; Celery

    Django --&gt;|Consume API| Ally
</code></pre><hr><h1>Diagrama: Secuencia de creación de orden y notificación (Mermaid)</h1><pre><code class="language-mermaid">sequenceDiagram

    participant B as Browser
    participant N as Nginx
    participant D as Django API
    participant DB as Postgres
    participant R as Redis
    participant C as Celery Worker

    B-&gt;&gt;N: POST /api/orders/create/
    N-&gt;&gt;D: Forward request

    D-&gt;&gt;DB: Read and write order data
    D-&gt;&gt;R: enqueue send_order_notification

    Note right of D: Responde HTTP 201 al cliente

    C-&gt;&gt;R: Consume task
    C-&gt;&gt;D: send email or notification
    C--&gt;&gt;R: task completed
</code></pre><hr><h1>Requerimientos de Infraestructura (EC2 + Docker Compose)</h1><ol><li><p>Provisionar una instancia EC2 (Ubuntu 22.04 recomendado) en AWS Academy.</p></li><li><p>Asignar una Elastic IP.</p></li><li><p>Abrir puertos:</p><ul><li><p><code inline="">80</code> para HTTP</p></li><li><p><code inline="">22</code> para SSH</p></li><li><p><code inline="">443</code> opcional para HTTPS</p></li></ul></li><li><p>Instalar Docker y Docker Compose.</p></li><li><p>Clonar el repositorio y levantar los servicios.</p></li></ol><hr><h1>Instalación rápida en EC2</h1><pre><code class="language-bash">sudo apt update
sudo apt install -y docker.io docker-compose

sudo usermod -aG docker $USER

logout
</code></pre><p>Volver a conectarse por SSH y ejecutar:</p><pre><code class="language-bash">git clone &lt;REPO_URL&gt; quickbite

cd quickbite

# Opcional:
# export ALLY_URL=http://IP_DEL_ALIADO/api

docker compose up -d --build
</code></pre><hr><h1>Notas importantes</h1><ul><li><p>Se recomienda una instancia mínima de:</p><ul><li><p>2 vCPU</p></li><li><p>4 GB RAM</p></li></ul></li><li><p>Para esta entrega académica:</p><ul><li><p>Docker Compose en EC2 es suficiente.</p></li></ul></li><li><p>Para producción real:</p><ul><li><p>Amazon RDS para PostgreSQL</p></li><li><p>ElastiCache para Redis</p></li><li><p>ECS o EKS para contenedores</p></li></ul></li></ul><hr><h1>Cambios agregados en esta entrega</h1><h2>Backend</h2><ul><li><p><code inline="">orders/clients/ally_client.py</code></p><ul><li><p>Cliente HTTP para consumir el servicio aliado con reintentos.</p></li></ul></li><li><p><code inline="">orders/views.py</code></p><ul><li><p>Nuevo endpoint:</p></li></ul></li></ul><pre><code class="language-text">/api/ally/info/
</code></pre><hr><h2>Frontend</h2><ul><li><p><code inline="">templates/partials/_nav.html</code></p><ul><li><p>Placeholder <code inline="">#ally-info</code> para mostrar el estado del aliado.</p></li></ul></li><li><p><code inline="">templates/base.html</code></p><ul><li><p>Inyección de strings i18n para JavaScript.</p></li><li><p>Función <code inline="">loadAllyInfo()</code> para consultar:</p></li></ul></li></ul><pre><code class="language-text">/api/ally/info/
</code></pre><p>y mostrar el estado del servicio aliado en la navegación.</p><hr><h1>Patrón Estrangulador aplicado</h1><p>QuickBite implementa el patrón Strangler Fig migrando funcionalidades del monolito Django hacia microservicios independientes.</p><p>Actualmente:</p><ul><li><p>La funcionalidad de restaurantes fue separada a un microservicio Flask.</p></li><li><p>Nginx intercepta las rutas y decide si enviar la petición al monolito o al nuevo servicio.</p></li><li><p>Esto permite migraciones graduales sin detener el sistema principal.</p></li></ul><p>Flujo:</p><pre><code class="language-text">Cliente → Nginx → Django o Flask según la ruta
</code></pre><hr><h1>Tecnologías utilizadas</h1>
Tecnología | Uso
-- | --
Django | Monolito principal
Flask | Microservicio de restaurantes
PostgreSQL | Base de datos
Redis | Broker de tareas
Celery | Procesamiento asíncrono
Nginx | API Gateway
Docker Compose | Orquestación
AWS EC2 | Infraestructura

<pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>