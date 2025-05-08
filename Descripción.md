## Descripción del Proyecto

Este proyecto es una **demostración** completa de cómo usar RabbitMQ para gestionar el flujo de pedidos en una tienda online simulando la tienda de la Universidad Central.

---

### 1. Idea principal

1. El **cliente** completa un formulario con:
   - Nombre  
   - Producto  
   - Precio  
   - Email  
   - Teléfono  
2. El **productor** envía ese pedido a RabbitMQ.  
3. El **consumidor de procesamiento** recibe el pedido y muestra un botón “Confirmar envío a logística”.  
4. Al confirmar:
   - El pedido pasa a la cola de logística.  
   - Se envía una copia a todas las colas de notificación (email y SMS).  
5. Otros consumidores se encargan de enviar el correo y el SMS de confirmación.

---

### 2. ¿Por qué RabbitMQ?

- **Desacopla** la UI de la lógica: cada parte corre sin bloquear a las demás.  
- Permite **añadir** nuevos servicios (auditoría, notificaciones push) sin cambiar el productor.  
- Garantiza **resiliencia**: si un servicio falla, los mensajes esperan en la cola.

---

### 3. Componentes y flujos

#### a) Productor de Pedidos (Flet UI)
- Recoge datos en pantalla.  
- Publica en el **Direct Exchange** `direct_pedidos` con routing key `pedidos_nuevos`.  
- Mensaje JSON con metadatos (`fecha_pedido`) y `delivery_mode=2` (persistente).

#### b) Consumidor de Procesamiento
- Consume de la cola `pedidos_nuevos` (bind a `direct_pedidos` + `pedidos_nuevos`).  
- Muestra botón de confirmación.  
- Al confirmar:
  1. Publica en `direct_pedidos` → routing key `procesados_logistica`.  
  2. Publica en el **Fanout Exchange** `notificaciones_fanout` (sin routing key), para replicar la notificación a todos los servicios interesados.  
  3. Confirma el ack del mensaje original.

#### c) Consumidor de Logística (Flet UI)
- Consume de la cola `procesados_logistica`.  
- Muestra “📦 Pedido listo para envío” con nombre de cliente.  
- Hace ack al mostrar.

#### d) Consumidor de Email
- Consume de la cola `cola_email` (bind a `notificaciones_fanout`).  
- Envía correo SMTP si el dominio es `@ucentral.edu.co`.  
- Registra en pantalla o log el resultado.

#### e) Consumidor de SMS
- Consume de la cola `cola_sms` (bind a `notificaciones_fanout`).  
- Envía SMS vía Twilio (o Textbelt), añadiendo `+57` si falta.  
- Registra en pantalla o log el resultado.

---

### 4. Exchanges y colas

| Exchange                | Tipo    | ¿Por qué?                                                                                               |
|-------------------------|---------|---------------------------------------------------------------------------------------------------------|
| `direct_pedidos`        | direct  | Encadena de forma explícita el flujo principal: nuevos pedidos → procesamiento → logística.             |
| `notificaciones_fanout` | fanout  | Replica automáticamente cada confirmación a **todas** las colas de notificación (email, SMS, auditoría). |

| Cola                      | Exchange               | Routing Key / Binding        |
|---------------------------|------------------------|------------------------------|
| `pedidos_nuevos`          | `direct_pedidos`       | `pedidos_nuevos`             |
| `procesados_logistica`    | `direct_pedidos`       | `procesados_logistica`       |
| `cola_email`              | `notificaciones_fanout`| — (fanout ignora routing key)|
| `cola_sms`                | `notificaciones_fanout`| —                            |
| `cola_auditoria` (opcional)| `notificaciones_fanout`| —                            |

---

### 5. Puntos clave de la implementación

- **Persistencia**: exchanges y colas marcados como `durable`, mensajes con `delivery_mode=2`.  
- **Manual ack**: control humano del flujo, evitando pérdida o duplicado de mensajes.  
- **Direct exchange**: rutas fijas para el camino principal de cada pedido.  
- **Fanout exchange**: distribución simultánea a múltiples servicios sin lógica adicional de routing.  
- **Modularidad**: cada productor/consumidor es independiente y se puede escalar por separado.  
- **Variables de entorno**: credenciales de SMTP y Twilio se cargan con `python-dotenv` para no exponer secretos en el código.

---
