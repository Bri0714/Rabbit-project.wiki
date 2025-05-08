<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Aplicativo de Gestión de Pedidos Online</h1>
<p>Repositorio: rabbit-python</p>
<p>Esta aplicación implementa un sistema desacoplado de gestión de pedidos para una tienda online, usando <strong>RabbitMQ</strong> como message broker y <strong>Flet</strong> para la interfaz. Permite capturar pedidos, procesarlos manualmente y emitir notificaciones por e-mail y SMS.</p>
<h2>Herramientas</h2>

Requerimiento | Versión mínima
-- | --
Python | 3.9
pip | 21.0
RabbitMQ | 3.8
flet | 0.9+
pika | 1.3+
twilio | 7.16+
python-dotenv (opcional) | 0.21+


<h2>Sistemas Distribuidos</h2>
<h3>Integrantes</h3>
<ul>
<li><strong>Brian Alexander Amezquita Parada</strong></li>
<li><strong>Andrés Santiago Puentes Munevar</strong></li>
</ul>
<h3>Profesor</h3>
<p><strong>Giovanny Alexander Briceño Riveros</strong></p>
<p>📍 <strong>Bogotá, 2025</strong></p>
<h2>App para Gestión de Pedidos Online</h2>
<p>Esta plataforma sigue una arquitectura distribuida y desacoplada mediante RabbitMQ. Se basa en dos patrones de enrutamiento:</p>
<ol>
<li><strong>Direct Exchange</strong> <code>direct_pedidos</code>
<ul>
<li>Flujo principal de pedidos:
<ul>
<li>Cola <code>pedidos_nuevos</code> (recibe nuevos pedidos)</li>
<li>Cola <code>procesados_logistica</code> (recibe pedidos confirmados)</li>
</ul>
</li>
</ul>
</li>
<li><strong>Fanout Exchange</strong> <code>notificaciones_fanout</code>
<ul>
<li>Notificaciones transversales:
<ul>
<li>Cola <code>cola_email</code> (envío de e-mail)</li>
<li>Cola <code>cola_sms</code> (envío de SMS)</li>
<li>(Opcional) <code>cola_auditoria</code> (registro/auditoría)</li>
</ul>
</li>
</ul>
</li>
</ol>
<p>Cada componente (productor/consumidores) está implementado en Python y se ejecuta en su propio proceso.</p>
<h2>Instrucciones para Configurar y Ejecutar</h2>
<h3>1️⃣ Instalar Python y pip</h3>
<ul>
<li>Descarga e instala <strong>Python 3.9+</strong> desde python.org.</li>
<li>Verifica con <code>python --version</code> y <code>pip --version</code>.</li>
</ul>
<h3>2️⃣ Instalar dependencias</h3>
<pre><code class="language-bash">pip install flet pika twilio python-dotenv
</code></pre>
<h3>3️⃣ Clonar el repositorio</h3>
<pre><code class="language-bash">git clone https://github.com/TU_USUARIO/rabbit-python.git
cd rabbit-python
</code></pre>
<h3>4️⃣ Configurar RabbitMQ</h3>
<ol>
<li>Instala RabbitMQ 3.8+ y habilita el management plugin.</li>
<li>En el Management UI crea el <strong>vhost</strong> <code>co.ucentral.tienda</code>.</li>
<li>Crea un usuario (p. ej. <code>guest</code>) y dale permisos sobre ese vhost.</li>
<li>Crea los exchanges:
<ul>
<li><code>direct_pedidos</code> (type=direct, durable)</li>
<li><code>notificaciones_fanout</code> (type=fanout, durable)</li>
</ul>
</li>
<li>Crea y bindea las colas:
<ul>
<li><code>pedidos_nuevos</code> ← <code>direct_pedidos</code> (routing_key=<code>pedidos_nuevos</code>)</li>
<li><code>procesados_logistica</code> ← <code>direct_pedidos</code> (routing_key=<code>procesados_logistica</code>)</li>
<li><code>cola_email</code>, <code>cola_sms</code>, <code>cola_auditoria</code> ← <code>notificaciones_fanout</code></li>
</ul>
</li>
</ol>
<h3>5️⃣ Configurar credenciales y variables de entorno</h3>
<p>Crea un archivo <code>.env</code> en la raíz con:</p>
<pre><code class="language-ini"># SMTP (Gmail App Password)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=bamezquitap@ucentral.edu.co
SMTP_PASS=TU_APP_PASSWORD_GMAIL

# Twilio
TWILIO_SID=ACXXXXXXXXXXXXXXXXXXXXXXXXXXXX
TWILIO_TOKEN=your_auth_token
TWILIO_FROM=+57XXXXXXXXXXX
</code></pre>
<p>Instala la carga automática de entorno:</p>
<pre><code class="language-bash">pip install python-dotenv
</code></pre>
<h3>6️⃣ Ejecutar la aplicación</h3>
<p>Abre varias terminales:</p>
<pre><code class="language-bash"># 1) UI de productor
python productor.py

# 2) Procesador de pedidos (UI Flet)
python consumidor_procesa_pedidos.py

# 3) Logística (UI Flet)
python consumidor_logistica.py

# 4) Notificaciones por e-mail (UI Flet o consola)
python consumidor_email.py

# 5) Notificaciones por SMS (UI Flet o consola)
python consumidor_sms.py
</code></pre>
<h2>Pruebas y Validaciones</h2>
<p>🔹 <strong>Funcionalidades implementadas:</strong></p>
<ul>
<li>Persistencia de mensajes (queues y messages durables).</li>
<li>Confirmación manual de pedidos (manual ack).</li>
<li>Enrutamiento <strong>direct</strong> para flujos principales.</li>
<li>Enrutamiento <strong>fanout</strong> para notificaciones.</li>
<li>Envío de e-mail solo a <code>@ucentral.edu.co</code>.</li>
<li>Envío de SMS con prefijo <code>+57</code> automático.</li>
</ul>
<p>🔹 <strong>Casos de prueba:</strong></p>
<ol>
<li>Enviar pedido completo y confirmar → "Pedido listo" en UI de logística.</li>
<li>Ver notificaciones de e-mail y SMS.</li>
<li>E-mail fuera de dominio → rechazo.</li>
<li>Teléfono sin <code>+</code> → prefijar <code>+57</code> o rechazo.</li>
<li>Reiniciar RabbitMQ y comprobar durabilidad de colas/exchanges.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>