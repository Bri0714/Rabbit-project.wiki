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

![image](https://github.com/user-attachments/assets/d944d7c9-aefc-4240-a264-ca0d6cc34140)

![image](https://github.com/user-attachments/assets/3316fa39-7f12-4f07-8b43-f6a4dc704a86)

![image](https://github.com/user-attachments/assets/a5c9725a-18c8-43eb-b909-de032e4070d0)

![image](https://github.com/user-attachments/assets/802d66d4-76cc-45f6-8b71-cb4f751d30be)

---

### 5. Bindings

En lugar de apilar las capturas una sobre otra, puedes organizarlas en una **tabla** o en un **grid** de dos columnas con leyendas. Por ejemplo:

| Cola / Binding                                 | Captura                                                                                                                                                   |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `pedidos_nuevos` ← `direct_pedidos`             | <img src="https://github.com/user-attachments/assets/d944d7c9-aefc-4240-a264-ca0d6cc34140" width="300px" alt="Binding pedidos_nuevos" />                 |
| `procesados_logistica` ← `direct_pedidos`       | <img src="https://github.com/user-attachments/assets/3316fa39-7f12-4f07-8b43-f6a4dc704a86" width="300px" alt="Binding procesados_logistica" />             |
| `cola_email` ← `notificaciones_fanout`          | <img src="https://github.com/user-attachments/assets/a5c9725a-18c8-43eb-b909-de032e4070d0" width="300px" alt="Binding cola_email" />                       |
| `cola_sms` ← `notificaciones_fanout`            | <img src="https://github.com/user-attachments/assets/802d66d4-76cc-45f6-8b71-cb4f751d30be" width="300px" alt="Binding cola_sms" />                         |
| `cola_auditoria` ← `notificaciones_fanout`      | (añade aquí tu captura correspondiente) 


