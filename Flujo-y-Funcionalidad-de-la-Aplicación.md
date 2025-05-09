## 1. Preparación en RabbitMQ

Antes de ejecutar la aplicación, debes configurar tu broker RabbitMQ. Asegúrate de tener el **Management Plugin(Interfaz Grafica de Usuario)** habilitado (normalmente en http://localhost:15672).

1. **Crear vhost**  
   - Ve a **“Admin → Virtual Hosts”** y añade `co.ucentral.tienda`. 

![image](https://github.com/user-attachments/assets/69c3dcba-952d-4e8e-86f1-2e07beb98c0a)

---

2. **Crear usuario y permisos**  
   - En **“Admin → Users”** crea (o edita) un usuario con credenciales (guest/guest o tu usuario).  
   - Asigna permisos de configure/read/write sobre el vhost `co.ucentral.tienda`.

![image](https://github.com/user-attachments/assets/c44d76ff-aef9-49fa-9fc8-16d0285d76d2)

--- 

3. **Declarar Exchanges**  
   - En **“Exchanges → Add a new exchange”** crea:
     - `direct_pedidos` (type = direct, durable = ✓)  
     - `notificaciones_fanout` (type = fanout, durable = ✓

![image](https://github.com/user-attachments/assets/61423180-036f-4b26-9180-c469c3a517b1)

---

4. **Declarar Queues**  
   - En **“Queues → Add a new queue”** crea (durable = ✓):
     - `pedidos_nuevos`  
     - `procesados_logistica`  
     - `cola_email`  
     - `cola_sms`  
     - (opcional) `cola_auditoria` 

![image](https://github.com/user-attachments/assets/c68b9fb8-dec6-4d0c-b281-8a005859ac75)

---

5. **Bindings**  
   - Para cada cola, ve a su pestaña **“Bindings”** y enlaza:
     - `pedidos_nuevos` ← `direct_pedidos` (routing_key=`pedidos_nuevos`)  
     - `procesados_logistica` ← `direct_pedidos` (routing_key=`procesados_logistica`)  
     - `cola_email`, `cola_sms`, `cola_auditoria` ← `notificaciones_fanout` (no routing key) 

| Cola / Binding                                 | Captura                                                                                                                                                   |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `pedidos_nuevos` ← `direct_pedidos`             | <img src="https://github.com/user-attachments/assets/d944d7c9-aefc-4240-a264-ca0d6cc34140" width="300px" alt="Binding pedidos_nuevos" />                 |
| `procesados_logistica` ← `direct_pedidos`       | <img src="https://github.com/user-attachments/assets/3316fa39-7f12-4f07-8b43-f6a4dc704a86" width="300px" alt="Binding procesados_logistica" />             |
| `cola_email` ← `notificaciones_fanout`          | <img src="https://github.com/user-attachments/assets/a5c9725a-18c8-43eb-b909-de032e4070d0" width="300px" alt="Binding cola_email" />                       |
| `cola_sms` ← `notificaciones_fanout`            | <img src="https://github.com/user-attachments/assets/802d66d4-76cc-45f6-8b71-cb4f751d30be" width="300px" alt="Binding cola_sms" />                         |

---

## 2. Ejecución de la Aplicación

Con RabbitMQ listo, se siguen los siguientes pasos en la terminal terminal (o IDE) para ver el funcionamiento de la aplicación:

1. **Productor de Pedidos**  
   ```bash
   python productor_pedidos.py
   
- Se abre una ventana Flet con formulario.
- Rellena Cliente, Producto, Precio, Email, Teléfono y pulsa Enviar Pedido.

### Flujo y evidencias

| Paso | Descripción                                                                                               | Captura                                                                                                                                                     |
| ---- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **Formulario con datos:** pantalla inicial con todos los campos vacíos o ya completados.                  | ![Paso 1 Formulario](https://github.com/user-attachments/assets/b4043c56-41bb-465a-a028-5128327861bd)                                                        |
| 2    | **Mensaje de éxito en UI:** aparece el check verde y “Pedido enviado exitosamente.”                       | ![Paso 2 Éxito UI](https://github.com/user-attachments/assets/b97e37c9-0e78-4cd0-8da8-28d7c3aa5f0a)                                                        |
| 3    | **Consola:** JSON del pedido publicado y mensaje de “Conexión cerrada.”                                   | ![Paso 3 Consola](https://github.com/user-attachments/assets/27895d78-0fb7-41b3-a64c-a82f1429ed60)                                                         |
| 4    | **RabbitMQ – Overview:** la cola `pedidos_nuevos` recibe 1 mensaje (Ready=1).                             | ![Paso 4 Overview](https://github.com/user-attachments/assets/d8de08fc-f493-4a6f-97fd-566926bd9de9)                                                        |
| 5    | **RabbitMQ – Detalle mensaje:** inspección del payload en `direct_pedidos` → `pedidos_nuevos`.            | ![Paso 5 Detalle](https://github.com/user-attachments/assets/4d4dfbc1-ed2b-4b09-a769-b8e24fe44b05)                                                         |

---

2. **Consumidor de Procesamiento**  
   ```bash
   python consumidor_procesa_pedidos.py


Se abre la UI Flet con la lista de 📦 Procesador de Pedidos.
Verás el pedido pendiente junto al botón Confirmar envío a logística.
Al pulsar el botón, el pedido se marca como "listo para envío" y se publica en:
- Exchange direct_pedidos (routing_key=procesados_logistica)
- Exchange notificaciones_fanout (fanout, sin routing key)

## Exchange Fanout & Notificaciones

Cuando confirmas un pedido, además de reenviarlo a logística, se dispara el exchange fanout notificaciones_fanout.
Éste replica el mensaje a todas las colas ligadas:
- cola_email
- cola_sms
- cola_auditoria

Cada consumidor (Email, SMS, Auditoría) lee su copia de forma independiente y procesa la notificación.

### Flujo y evidencias

### Flujo y evidencias

| Paso | Descripción                                                                                               | Captura                                                                                                                                                   |
| ---- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **UI inicial Procesador:** muestra el pedido con botón "Confirmar envío a logística".                     | ![Paso 1](https://github.com/user-attachments/assets/771f0a33-be4e-4014-acf8-ed2b371a79eb)                                                                 |
| 2    | **Confirmación en UI:** aparece "✔ Pedido listo: Brian Alexander Amezquita Parada" en verde tras confirmar. | ![Paso 2](https://github.com/user-attachments/assets/b2d270ba-9118-4a18-a7f8-a62000b2ac6c)                                                                 |
| 3    | **RabbitMQ – Overview (procesados_logistica):** la cola `procesados_logistica` recibe 1 mensaje (Ready=1). | ![Paso 3](https://github.com/user-attachments/assets/b78ebea2-e002-44d0-8b91-e889452f9256)                                                                 |
| 4    | **RabbitMQ – Overview (cola_email & cola_sms):** ambas colas reciben 1 mensaje cada una (Ready=1).       | ![Paso 4](https://github.com/user-attachments/assets/1267e459-1ff2-454b-90e8-c8c436daaf64)                                                                 |
| 5    | **RabbitMQ – Detalle fanout:** inspecciona el payload JSON entregado a `notificaciones_fanout`.            | ![Paso 5](https://github.com/user-attachments/assets/3dfd003b-f5da-42c3-b220-eab03da8f522)                                                                 |


---

## 3. **Consumidor de Logística**  
```bash
python consumidor_logistica.py
```
Se abre la UI Flet con el título "🚚 Logística de Pedidos".
Por cada mensaje confirmado, aparece un contenedor con el texto
"📦 <cliente> – <producto> listo para envío".

### Flujo – Consumidor de Logística

| Paso | Descripción                                                                                       | Captura                                                                                                                                           |
| ---- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **Ejecución del consumidor**:<br>Arranca el servicio con:<br>```bash<br>python consumidor_logistica.py```<br>Se abre la UI Flet con el título “🚚 Pedidos Listos para Envío”. | ![Paso 1](https://github.com/user-attachments/assets/8383c3ef-fcf6-4110-91e6-4bcbdd31819c)                                                         |
| 2    | **Procesamiento del mensaje**:<br>Al leer el mensaje de `procesados_logistica`, aparece en pantalla:<br>“📦 Brian Alexander Amezquita Parada – Camiseta Tipo Polo Unicentralista listo para envío”. | ![Paso 2](https://github.com/user-attachments/assets/d85cc5f3-3188-4546-9b77-b05127e0f3c2)                                                         |
| 3    | **RabbitMQ – Overview tras ack**:<br>Después de procesar y hacer `ack`, la cola `procesados_logistica` queda con **Ready=0**, confirmando que el mensaje fue consumido. | ![Paso 3](https://github.com/user-attachments/assets/462c74f8-468b-4340-825e-2c4de91d2a62)                                                         |

