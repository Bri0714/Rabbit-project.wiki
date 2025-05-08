### Requerimientos Funcionales

| Código | Descripción                                                                                                                                                                                                                                                                                                     | Usuario | Desarrollador           |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------------- |
| Rq01   | Envío de pedidos al broker: capturar en la UI Flet los campos **cliente**, **producto**, **precio**, **email** y **teléfono**; publicar cada pedido al exchange **direct_pedidos** (direct) con `routing_key=pedidos_nuevos`; mensajes en JSON, persistentes (`delivery_mode=2`).                                   | N/A     | Brian Amezquita Parada |
| Rq02   | Confirmación manual de pedidos: mostrar los pedidos en el consumidor de procesamiento con botón **“Confirmar envío a logística”**; sólo al pulsar se emite el **ack** original y se re-publica al mismo exchange con `routing_key=procesados_logistica`.                                                             | N/A     | Brian Amezquita Parada |
| Rq03   | Notificación por e-mail: tras confirmar, publicar en el exchange **notificaciones_fanout** (fanout) un payload para correo; el consumidor de e-mail debe validar que el destinatario termine en **@ucentral.edu.co** y rechazar otros dominios.                                                                     | N/A     | Brian Amezquita Parada |
| Rq04   | Notificación por SMS: al confirmar también publicar en **notificaciones_fanout** para SMS; el consumidor de SMS leerá el campo **teléfono**, validará o añadirá prefijo **+57** y enviará el mensaje.                                                                                                          | N/A     | Brian Amezquita Parada |
| Rq05   | Colas y mensajes durables: todas las colas (`pedidos_nuevos`, `procesados_logistica`, `cola_email`, `cola_sms`) deben declararse **durables** y los mensajes marcados como **persistentes**; los consumidores usan **manual ack** y se re-publican cuando corresponde.                                            | N/A     | Brian Amezquita Parada |
| Rq06   | Auditoría de eventos: crear una **cola_auditoria** bindeada a **notificaciones_fanout** para registrar en un fichero o base de datos cada confirmación de envío, correo y SMS.                                                                                                                                 | N/A     | Brian Amezquita Parada |

---

### Requerimientos No Funcionales

| Código  | Descripción                                                                                                                                                     | Usuario | Desarrollador           |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------------- |
### Requerimientos No Funcionales

| Código | Descripción                                                                                                                                                                                   | Usuario | Desarrollador           |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------------- |
| RNF01  | **Aislamiento de entornos:** La aplicación debe usar el vhost `co.ucentral.tienda` en RabbitMQ para contener y aislar sus colas, exchanges y credenciales, garantizando control de acceso. | N/A     | Brian Amezquita Parada |
| RNF02   | **Rendimiento:** El sistema debe procesar al menos **100 pedidos por segundo** sin degradar la interfaz de usuario.                                              | N/A     | Brian Amezquita Parada |
| RNF03   | **Escalabilidad:** Permitir añadir dinámicamente nuevos productores y consumidores sin necesidad de downtime.                                                    | N/A     | Brian Amezquita Parada |
| RNF04   | **Seguridad:** Todas las conexiones AMQP deben usar **TLS/SSL** y autenticación por credenciales.                                                               | N/A     | Brian Amezquita Parada |
| RNF05   | **Usabilidad:** La interfaz Flet debe ser **responsiva**, accesible y mostrar mensajes de error claros al usuario.                                              | N/A     | Brian Amezquita Parada |
| RNF06   | **Mantenibilidad:** Código modular, configuración externalizada en variables de entorno y fácil sustitución de credenciales.                         | N/A     | Brian Amezquita Parada |

