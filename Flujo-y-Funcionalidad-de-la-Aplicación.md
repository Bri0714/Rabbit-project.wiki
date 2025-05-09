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

| Paso | Descripción                                                                                               | Captura                                                                                                                                                   |
| ---- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **UI inicial Procesador:** muestra el pedido con botón "Confirmar envío a logística".                     | ![Paso 1](https://github.com/user-attachments/assets/771f0a33-be4e-4014-acf8-ed2b371a79eb)                                                                 |
| 2    | **Confirmación en UI:** aparece "✔ Pedido listo: Brian Alexander Amezquita Parada" en verde tras confirmar. | ![Paso 2](https://github.com/user-attachments/assets/b2d270ba-9118-4a18-a7f8-a62000b2ac6c)                                                                 |
| 3    | **RabbitMQ – Overview (procesados_logistica):** la cola `procesados_logistica` recibe 1 mensaje (Ready=1). | ![Paso 3](https://github.com/user-attachments/assets/b78ebea2-e002-44d0-8b91-e889452f9256)                                                                 |
| 4    | **RabbitMQ – Overview (cola_email & cola_sms):** ambas colas reciben 1 mensaje cada una (Ready=1).       | ![Paso 4](https://github.com/user-attachments/assets/1267e459-1ff2-454b-90e8-c8c436daaf64)                                                                 |
| 5    | **RabbitMQ – Detalle fanout:** inspecciona el payload JSON entregado a `notificaciones_fanout`.            | ![Paso 5](https://github.com/user-attachments/assets/3dfd003b-f5da-42c3-b220-eab03da8f522)                                                                 |


---

3. **Consumidor de Logística**  
```bash
python consumidor_logistica.py
```
Se abre la UI Flet con el título "🚚 Logística de Pedidos".
Por cada mensaje confirmado, aparece un contenedor con el texto
"📦 <cliente> – <producto> listo para envío".

### Flujo y Evidencias

| Paso | Descripción                                                                                       | Captura                                                                                                                                           |
| ---- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **Ejecución del consumidor**:<br>Arranca el servicio con:<br>```bash<br>python consumidor_logistica.py```<br>Se abre la UI Flet con el título “🚚 Pedidos Listos para Envío”. | ![image](https://github.com/user-attachments/assets/94e21960-e924-41c4-86b1-3b6f93916e30)                                                       |
| 2    | **Procesamiento del mensaje**:<br>Al leer el mensaje de `procesados_logistica`, aparece en pantalla:<br>“📦 Brian Alexander Amezquita Parada – Camiseta Tipo Polo Unicentralista listo para envío”. | ![image](https://github.com/user-attachments/assets/2cd3877b-dcf5-4af5-9917-7d9d1001a8d1)                                                       |
| 3    | **RabbitMQ – Overview tras ack**:<br>Después de procesar y hacer `ack`, la cola `procesados_logistica` queda con **Ready=0**, confirmando que el mensaje fue consumido. | ![image](https://github.com/user-attachments/assets/20df9854-04c4-402c-83fc-6a51c7c86da2)                                                         |

4. **Consumidor de email**  
```bash
python consumidor_email.py
```
El Consumidor de Email es un componente del sistema que procesa los mensajes de la cola de RabbitMQ para enviar notificaciones por correo electrónico a los usuarios cuando se confirma un pedido.

En la consola aparecerá:
```
Esperando notificaciones de e-mail...
```

El consumidor de email:

1. Se conecta a RabbitMQ (vhost `co.ucentral.tienda`) y declara el exchange `notificaciones_fanout` (tipo fanout).
2. Declara y enlaza la cola `cola_email` al exchange sin usar routing_key.
3. Carga las credenciales SMTP (host, puerto, usuario y contraseña) desde variables de entorno o parámetros.
4. Al recibir un mensaje JSON de `notificaciones_fanout`, comprueba que el campo email termine en `@ucentral.edu.co`.
5. Construye un `EmailMessage` con:
   - **From**: la cuenta smtp_user (por ejemplo `bamezquitap@ucentral.edu.co`)
   - **To**: el email del pedido
   - **Subject**: Pedido confirmado: \<producto\>
   - **Body**: texto informando fecha y estado
6. Abre conexión TLS al servidor SMTP (smtp.gmail.com:587), se autentica con la contraseña de aplicación, y envía el mensaje.
7. Hace ack en RabbitMQ para remover el mensaje de la cola.


Tras pulsar "Confirmar" en el Consumidor de Procesamiento, verás:

```
✅ Email enviado a bamezquitap@ucentral.edu.co para Brian Alexander Amezquita Parada
```
### Flujo y Evidencias

| Paso | Descripción                                                                                                            | Captura                                                                                                                         |
| ---- | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **UI Notificador Email:** aparece el mensaje verde: “✅ Email enviado a bamezquitap@ucentral.edu.co para Brian Alexander Amezquita Parada”. | ![image](https://github.com/user-attachments/assets/221c4a44-a438-4888-b412-6a9535e67730) |
| 2    | **RabbitMQ – Overview:** tras procesar el mensaje, `cola_email` queda en Ready=0 (ya entregado).                        | ![image](https://github.com/user-attachments/assets/2f61fa79-02f9-41b9-9fef-6fb039778fa2)                                      |
| 3    | **Email recibido:** captura del correo real en la bandeja de entrada del destinatario.                                  | ![image](https://github.com/user-attachments/assets/a4258abe-115e-47a5-9248-f93847a2bcaf)                                  |

---

5. Consumidor de SMS

```bash
python consumidor_email.py
```

### Consumidor de SMS

Al ejecutar este comando en la terminal, aparecerá el siguiente mensaje indicando que el consumidor está activo:

`Esperando notificaciones de SMS…`

El **Consumidor de SMS** se encarga de recibir los mensajes desde la cola `cola_sms`, que está enlazada al exchange `notificaciones_fanout`. Cuando un pedido se confirma, el mensaje es replicado a esta cola, y el consumidor se encarga de enviar un SMS al número asociado al cliente.

### Flujo paso a paso:

1. Se conecta a RabbitMQ usando el vhost `co.ucentral.tienda`.
2. Declara el exchange `notificaciones_fanout` de tipo `fanout`.
3. Declara la cola `cola_sms` y la enlaza al exchange (sin `routing_key`).
4. Carga las siguientes variables de entorno de Twilio:
   * `TWILIO_SID`
   * `TWILIO_TOKEN`
   * `TWILIO_FROM`
5. Al recibir un mensaje JSON:
   * Extrae los datos del `cliente`, `producto`, y `telefono`.
   * Si el número no contiene el prefijo internacional `+`, añade automáticamente `+57`.
   * Genera un texto como:

```
Hola <cliente>, tu pedido de <producto> está en camino.
```

   * Llama a la API de **Twilio** para enviar el mensaje.
   * Imprime en la consola (o muestra en la UI):

```
✅ SMS enviado a +57XXXXXXXXXX para <Cliente>. SID=<sid>
```

   * Hace `ack` del mensaje en RabbitMQ para removerlo de la cola.

### Flujo y Evidencias

### Flujo y evidencias – Paso 5: Consumidor de SMS

| Paso | Descripción                                                                                                  | Captura                                                                                                                                                          |
| ---- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **UI Notificador SMS:** Se inicia el consumidor y queda esperando notificaciones de SMS.                      | 
![image](https://github.com/user-attachments/assets/96e63a2c-d9a7-45a0-8a43-975f337de075)
![Paso 1](https://github.com/user-attachments/assets/e41c4477-a959-4070-9177-d5a2a6d11b90)                                                                        |
| 2    | **SMS Enviado:** Tras confirmar el pedido, se muestra mensaje de éxito con el SID del SMS en la UI.           | 
![Paso 1](https://github.com/user-attachments/assets/e41c4477-a959-4070-9177-d5a2a6d11b90)  
                                                                        |
| 3    | **RabbitMQ Overview:** La cola `cola_sms` queda vacía después de procesar el mensaje.                         | 
![image](https://github.com/user-attachments/assets/ce454fea-beb9-45c7-b6b9-9cfc65d10f9f)
                                                               |
| 4    | **SMS en Teléfono:** Visualización del SMS recibido en el dispositivo móvil, enviado desde la cuenta de Twilio. | ![Paso 4]![twilio](https://github.com/user-attachments/assets/43f218f1-860a-40fb-ba16-708c76b04494)                                                                   |


---


## Beneficio del uso de Exchange tipo Fanout

El uso del **exchange** `notificaciones_fanout` permite que el mismo mensaje de confirmación se replique automáticamente en todas las colas conectadas (`cola_email`, `cola_sms`, `cola_auditoria`) sin necesidad de duplicar lógica o establecer claves de enrutamiento (routing keys).

Esto facilita el desacoplamiento entre componentes, permitiendo que cada notificador funcione de forma autónoma sin depender de la lógica del productor.