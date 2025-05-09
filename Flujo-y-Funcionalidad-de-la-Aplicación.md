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

| Paso | Descripción                                                                                               | Captura                                                                                                                                                   |
| ---- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **Formulario con datos:** pantalla inicial con todos los campos vacíos o ya completados.                  | <img src="/mnt/data/70706675-0fb7-4190-91c8-53a66e6148ab.png" width="300px" alt="Formulario con datos" />                                                 |
| 2    | **Mensaje de éxito en UI:** aparece el check verde y “Pedido enviado exitosamente.”                       | <img src="/mnt/data/e0c1cef2-3fde-4a83-a0b9-95f5b5f88b82.png" width="300px" alt="Mensaje de éxito en UI" />                                               |
| 3    | **Consola:** JSON del pedido publicado y mensaje de “Conexión cerrada.”                                   | <img src="/mnt/data/b1e75558-9ed0-4055-bae1-bdbdcd065d59.png" width="300px" alt="Consola muestra JSON y cierre" />                                       |
| 4    | **RabbitMQ – Overview:** la cola `pedidos_nuevos` recibe 1 mensaje (Ready=1).                             | <img src="/mnt/data/feac0a82-ca40-40ad-930d-0507b2fe7f64.png" width="400px" alt="Overview colas en RabbitMQ" />                                          |
| 5    | **RabbitMQ – Detalle mensaje:** inspección del payload en `direct_pedidos` → `pedidos_nuevos`.            | <img src="/mnt/data/c6ea0b00-2acd-40da-9654-219e409dfb41.png" width="400px" alt="Detalle del mensaje en RabbitMQ" />                                       |


---
