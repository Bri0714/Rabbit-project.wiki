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

![image](https://github.com/user-attachments/assets/b4043c56-41bb-465a-a028-5128327861bd)

![image](https://github.com/user-attachments/assets/b97e37c9-0e78-4cd0-8da8-28d7c3aa5f0a)

![image](https://github.com/user-attachments/assets/27895d78-0fb7-41b3-a64c-a82f1429ed60)

![image](https://github.com/user-attachments/assets/d8de08fc-f493-4a6f-97fd-566926bd9de9)

![image](https://github.com/user-attachments/assets/4d4dfbc1-ed2b-4b09-a769-b8e24fe44b05)

---

<table> <tr> <td align="center"> <strong>Pantalla 1: Formulario vacío</strong><br> <img src="https://github.com/user-attachments/assets/b4043c56-41bb-465a-a028-5128327861bd" width="250px" alt="Formulario vacío" /> </td> <td align="center"> <strong>Pantalla 2: Datos ingresados</strong><br> <img src="https://github.com/user-attachments/assets/b97e37c9-0e78-4cd0-8da8-28d7c3aa5f0a" width="250px" alt="Datos ingresados" /> </td> </tr> <tr> <td align="center"> <strong>Pantalla 3: Validación de precio</strong><br> <img src="https://github.com/user-attachments/assets/27895d78-0fb7-41b3-a64c-a82f1429ed60" width="250px" alt="Validación precio" /> </td> <td align="center"> <strong>Pantalla 4: Mensaje de éxito</strong><br> <img src="https://github.com/user-attachments/assets/d8de08fc-f493-4a6f-97fd-566926bd9de9" width="250px" alt="Mensaje éxito" /> </td> </tr> <tr> <td align="center" colspan="2"> <strong>Pantalla 5: Consola confirma envío</strong><br> <img src="https://github.com/user-attachments/assets/4d4dfbc1-ed2b-4b09-a769-b8e24fe44b05" width="250px" alt="Consola confirma envío" /> </td> </tr> </table>



