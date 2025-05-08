# Descripción Detallada del Diagrama de Clases

A continuación se describen cada una de las clases que participan en el flujo de la aplicación, junto con sus atributos y métodos principales, para entender qué responsabilidad tiene cada componente.

![image](https://github.com/user-attachments/assets/fb8ce6fc-01dc-41ac-b9f7-7ae5760a45f9)


---

## Exchanges (modelados como clases)

### `direct_pedidos` <<exchange>>
- **Tipo**: `direct`
- **Responsabilidad**:  
  Encadena de forma estructurada el flujo principal de pedidos:
  1. Recibe mensajes nuevos (`routing_key = pedidos_nuevos`).  
  2. Después de la confirmación, reenvía a la cola de logística (`routing_key = procesados_logistica`).

### `notificaciones_fanout` <<exchange>>
- **Tipo**: `fanout`
- **Responsabilidad**:  
  Distribuye **simultáneamente** cada mensaje de "pedido listo" a **todas** las colas de notificación (email, SMS, auditoría), sin usar routing keys.

---

## Clase `ProductorPedidos`

```python
class ProductorPedidos:
    - conexion: pika.BlockingConnection
    - canal: pika.Channel
    - direct_exchange: str = "direct_pedidos"
    - fanout_exchange: str = "notificaciones_fanout"  # futuro

    + __init__(host: str, vhost: str, usuario: str, clave: str)
    + enviar_pedido(cliente: str, producto: str, precio: float, email: str, telefono: str)
    + enviar_notificacion(pedido: dict)  # (no implementado) publica a fanout
    + cerrar_conexion()
```

### Atributos

- **conexion**: conexión AMQP abierta con RabbitMQ.
- **canal**: canal de comunicación donde se declaran exchanges y se publican mensajes.
- **direct_exchange**: nombre del Direct Exchange usado para el flujo principal.
- **fanout_exchange**: nombre del Fanout Exchange reservado para notificaciones.

### Métodos

- **__init__(...)**:
  - Crea credenciales y parámetros de conexión.
  - Abre BlockingConnection y obtiene channel.
  - Declara el Direct Exchange direct_pedidos (durable).

- **enviar_pedido(...)**:
  - Empaqueta el pedido en un diccionario con campos cliente, producto, precio, email, telefono, fecha_pedido.
  - Convierte a JSON y publica en direct_pedidos con routing_key = pedidos_nuevos.
  - Marca el mensaje como persistente (delivery_mode=2).
  - Imprime confirmación en consola.

- **enviar_notificacion(pedido)**:
  - (Opcional) Publicaría el mismo pedido en notificaciones_fanout.

- **cerrar_conexion()**: cierra la conexión AMQP.

---

## Clase `ConsumidorProcesaPedidos`

```python
class ConsumidorProcesaPedidos:
    - conn: pika.BlockingConnection
    - ch: pika.Channel
    - pedidos_vista: ft.Column

    + __init__(page: ft.Page)
    + _consume()
    + _on_message(ch, method, props, body)
    + _confirm(e, method, pedido: dict)
```

### Atributos

- **conn** y **ch**: conexión y canal AMQP.
- **pedidos_vista**: componente Flet (Column) donde se listan pedidos en la UI.

### Métodos

- **__init__(page)**:
  - Configura la UI de Flet (tema oscuro, alineaciones, padding).
  - Declara direct_pedidos (direct) y bindea la cola pedidos_nuevos.
  - Declara el Fanout Exchange notificaciones_fanout.
  - Lanza _consume() en un hilo separado.

- **_consume()**:
  - Inicia basic_consume sobre pedidos_nuevos con auto_ack=False.

- **_on_message(...)**:
  - Deserializa el JSON del body a un dict pedido.
  - Crea un botón "Confirmar a logística" en la UI.
  - Inserta un contenedor en pedidos_vista con los datos y el botón.

- **_confirm(e, method, pedido)**:
  - Añade estado='listo_para_envio' al dict pedido.
  - Publica en direct_pedidos → routing_key=procesados_logistica.
  - Publica en notificaciones_fanout → sin routing key (fanout).
  - Hace basic_ack del mensaje original.
  - Muestra feedback en UI ("✔ Pedido listo: cliente").

---

## Clase `ConsumidorLogistica`

```python
class ConsumidorLogistica:
    - conn: pika.BlockingConnection
    - ch: pika.Channel
    - lista_vista: ft.Column

    + __init__(page: ft.Page)
    + _consume()
    + _on_message(ch, method, props, body)
```

### Atributos

- **conn**, **ch**: conexión y canal AMQP.
- **lista_vista**: columna Flet donde se muestran pedidos listos.

### Métodos

- **__init__(page)**:
  - Configura UI (tema oscuro, centrado).
  - Declara direct_pedidos y bind de procesados_logistica.
  - Lanza _consume() en hilo.

- **_consume()**: inicia basic_consume sobre procesados_logistica.

- **_on_message(...)**:
  - Deserializa pedido.
  - Añade un contenedor "📦 cliente – producto listo para envío" a lista_vista.
  - Hace basic_ack.

---

## Clase `ConsumidorEmail`

```python
class ConsumidorEmail:
    - conn: pika.BlockingConnection
    - ch: pika.Channel

    + __init__(...)
    + enviar_email(to_addr: str, subject: str, body: str) → bool
    + _callback(ch, method, props, body)
    + consume()
```

### Atributos

- **conn**, **ch**: conexión y canal AMQP.
- **smtp_host**, **smtp_port**, **smtp_user**, **smtp_pass**: configuración SMTP.
- **messages** (opcional): columna Flet para feedback.

### Métodos

- **__init__(...)**:
  - Carga credenciales SMTP (pueden venir de .env).
  - Configura UI (si page no es None).
  - Declara notificaciones_fanout y bindea cola_email.

- **enviar_email(...)**:
  - Construye EmailMessage.
  - Conecta a SMTP con TLS, hace login y envía.
  - Retorna True o lanza excepción.

- **_callback(...)**:
  - Deserializa pedido.
  - Verifica dominio @ucentral.edu.co.
  - Llama a enviar_email().
  - Si UI está presente, muestra un contenedor de éxito/error.
  - Hace basic_ack.

- **consume()**: inicia basic_consume sobre cola_email.

---

## Clase `ConsumidorSMS`

```python
class ConsumidorSMS:
    - conn: pika.BlockingConnection
    - ch: pika.Channel

    + __init__(...)
    + enviar_sms(to_number: str, body: str) → str
    + _callback(ch, method, props, body)
    + consume()
```

### Atributos

- **conn**, **ch**: conexión y canal AMQP.
- **twilio_sid**, **twilio_token**, **twilio_from**: credenciales Twilio.
- **client**: instancia Client de Twilio.
- **messages** (opcional): columna Flet para feedback.

### Métodos

- **__init__(...)**:
  - Carga credenciales Twilio (de .env).
  - Configura UI si recibe page.
  - Declara notificaciones_fanout y bindea cola_sms.

- **enviar_sms(...)**:
  - Usa self.client.messages.create() para enviar.
  - Retorna el sid.

- **_callback(...)**:
  - Deserializa pedido.
  - Ajusta prefijo +57 si falta.
  - Llama a enviar_sms().
  - Muestra en UI un contenedor de éxito/error.
  - Hace basic_ack.

- **consume()**: inicia basic_consume sobre cola_sms.

---

## Clase `ConsumidorAuditoria` (opcional)

```python
class ConsumidorAuditoria:
    - conn: pika.BlockingConnection
    - ch: pika.Channel

    + __init__(...)
    + _consume()
    + _on_message(ch, method, props, body)
```

### Responsabilidad:

- Consume de cola_auditoria (bind a notificaciones_fanout).
- Registra cada body en una base de datos o archivo de log para auditoría.
- Hace basic_ack tras guardar.