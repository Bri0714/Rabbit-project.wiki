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

<html>
<body>
<!--StartFragment--><div class="flex-1  flex  flex-col  gap-3  px-4  max-w-3xl  mx-auto  w-full pt-1"><div data-test-render-count="1"><div style="height: auto; opacity: 1;"><div data-is-streaming="false" class="group  relative  -tracking-[0.015em] pb-3" style="opacity: 1; transform: none;"><div class="font-claude-message  relative  leading-[1.65rem]  [&amp;_pre>div]:bg-bg-000/50  [&amp;_pre>div]:border-0.5  [&amp;_pre>div]:border-border-400  [&amp;_.ignore-pre-bg>div]:bg-transparent  [&amp;>div>div>:is(p,blockquote,h1,h2,h3,h4,h5,h6)]:pl-2  [&amp;>div>div>:is(p,blockquote,ul,ol,h1,h2,h3,h4,h5,h6)]:pr-8"><div><div class="grid-cols-1 grid gap-2.5 [&amp;_>_*]:min-w-0"><h1 class="text-2xl font-bold mt-1 text-text-100" level="1">2. Consumidor de Procesamiento</h1>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">bash</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(56, 58, 66); font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-bash" style="background: transparent; color: rgb(56, 58, 66); font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>python consumidor_procesa_pedidos.py</span></span></code></pre></div></div></pre>
<p class="whitespace-pre-wrap break-words">Se abre la UI Flet con la lista de 📦 Procesador de Pedidos.
Verás el pedido pendiente junto al botón Confirmar envío a logística.
Al pulsar el botón, el pedido se marca como "listo para envío" y se publica en:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Exchange direct_pedidos (routing_key=procesados_logistica)</li>
<li class="whitespace-normal break-words" index="1">Exchange notificaciones_fanout (fanout, sin routing key)</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Exchange Fanout &amp; Notificaciones</h2>
<p class="whitespace-pre-wrap break-words">Cuando confirmas un pedido, además de reenviarlo a logística, se dispara el exchange fanout notificaciones_fanout. Éste replica el mensaje a todas las colas ligadas:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">cola_email</li>
<li class="whitespace-normal break-words" index="1">cola_sms</li>
<li class="whitespace-normal break-words" index="2">cola_auditoria</li>
</ul>
<p class="whitespace-pre-wrap break-words">Cada consumidor (Email, SMS, Auditoría) lee su copia de forma independiente y procesa la notificación.</p>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Flujo y evidencias</h2>
<pre class="font-styrene border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Paso | Descripción | Captura
-- | -- | --
1 | UI inicial Procesador: muestra el pedido con botón "Confirmar envío a logística". |  
2 | Confirmación en UI: aparece "✔ Pedido listo: Brian Alexander Amezquita Parada" en verde tras pulsar el botón. |  
3 | RabbitMQ – Overview: las colas cola_email y cola_sms reciben 1 mensaje cada una (Ready=1), publicado por el fanout. |  
4 | RabbitMQ – Detalle fanout: inspecciona el payload JSON entregado a notificaciones_fanout → cola_email / cola_sms. |  

</pre></div></div></div><div class="absolute bottom-0 right-2 pointer-events-none" style="transform: none;"><div class="rounded-lg transition min-w-max pointer-events-auto translate-x-2 translate-y-full pt-2"><div class="text-text-300 flex items-stretch justify-between"><button class="flex flex-row items-center gap-1.5 rounded-md p-2 text-sm transition text-text-300 active:scale-95 select-auto hover:bg-bg-300 py-1.5" data-state="closed"><div><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100" data-testid="action-bar-copy"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></div></button><button class="flex flex-row items-center gap-1.5 rounded-md p-2 text-sm transition text-text-300 active:scale-95 select-auto hover:bg-bg-300 py-1.5" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 256 256"><path d="M234,80.12A24,24,0,0,0,216,72H160V56a40,40,0,0,0-40-40,8,8,0,0,0-7.16,4.42L75.06,96H32a16,16,0,0,0-16,16v88a16,16,0,0,0,16,16H204a24,24,0,0,0,23.82-21l12-96A24,24,0,0,0,234,80.12ZM32,112H72v88H32ZM223.94,97l-12,96a8,8,0,0,1-7.94,7H88V105.89l36.71-73.43A24,24,0,0,1,144,56V80a8,8,0,0,0,8,8h64a8,8,0,0,1,7.94,9Z"></path></svg></button><button class="flex flex-row items-center gap-1.5 rounded-md p-2 text-sm transition text-text-300 active:scale-95 select-auto hover:bg-bg-300 py-1.5" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 256 256"><path d="M239.82,157l-12-96A24,24,0,0,0,204,40H32A16,16,0,0,0,16,56v88a16,16,0,0,0,16,16H75.06l37.78,75.58A8,8,0,0,0,120,240a40,40,0,0,0,40-40V184h56a24,24,0,0,0,23.82-27ZM72,144H32V56H72Zm150,21.29a7.88,7.88,0,0,1-6,2.71H152a8,8,0,0,0-8,8v24a24,24,0,0,1-19.29,23.54L88,150.11V56H204a8,8,0,0,1,7.94,7l12,96A7.87,7.87,0,0,1,222,165.29Z"></path></svg></button><div class="flex items-center gap-0.5"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none flex flex-row items-center gap-1 rounded-md p-2 py-1.5 text-sm transition-opacity delay-100 hover:bg-bg-300 select-none" type="button" id="radix-:rch:" aria-haspopup="menu" aria-expanded="false" data-state="closed">Reintentar<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" fill="currentColor" viewBox="0 0 256 256" class="text-text-500 shrink-0"><path d="M213.66,101.66l-80,80a8,8,0,0,1-11.32,0l-80-80A8,8,0,0,1,53.66,90.34L128,164.69l74.34-74.35a8,8,0,0,1,11.32,11.32Z"></path></svg></button></div></div></div></div><div data-testid="message-warning" class="flex flex-row gap-1 rounded-md p-2 text-xs select-none -mx-1 mb-1 mt-4 outline outline-1 text-text-100 bg-bg-300/80 text-text-300 outline-bg-400/80"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 256 256" class="shrink-0"><path d="M128,24A104,104,0,1,0,232,128,104.11,104.11,0,0,0,128,24Zm0,192a88,88,0,1,1,88-88A88.1,88.1,0,0,1,128,216Zm16-40a8,8,0,0,1-8,8,16,16,0,0,1-16-16V128a8,8,0,0,1,0-16,16,16,0,0,1,16,16v40A8,8,0,0,1,144,176ZM112,84a12,12,0,1,1,12,12A12,12,0,0,1,112,84Z"></path></svg><p>Claude aún no tiene la capacidad de ejecutar el código que genera.</p></div></div></div></div><div><div class="ml-1 mt-0.5 flex items-center transition-transform duration-300 ease-out"><div class="p-1 -translate-x-px"><div class="w-8 text-accent-brand inline-block select-none" data-state="closed" style=""><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" class="w-full fill-current"><path d="m19.6 66.5 19.7-11 .3-1-.3-.5h-1l-3.3-.2-11.2-.3L14 53l-9.5-.5-2.4-.5L0 49l.2-1.5 2-1.3 2.9.2 6.3.5 9.5.6 6.9.4L38 49.1h1.6l.2-.7-.5-.4-.4-.4L29 41l-10.6-7-5.6-4.1-3-2-1.5-2-.6-4.2 2.7-3 3.7.3.9.2 3.7 2.9 8 6.1L37 36l1.5 1.2.6-.4.1-.3-.7-1.1L33 25l-6-10.4-2.7-4.3-.7-2.6c-.3-1-.4-2-.4-3l3-4.2L28 0l4.2.6L33.8 2l2.6 6 4.1 9.3L47 29.9l2 3.8 1 3.4.3 1h.7v-.5l.5-7.2 1-8.7 1-11.2.3-3.2 1.6-3.8 3-2L61 2.6l2 2.9-.3 1.8-1.1 7.7L59 27.1l-1.5 8.2h.9l1-1.1 4.1-5.4 6.9-8.6 3-3.5L77 13l2.3-1.8h4.3l3.1 4.7-1.4 4.9-4.4 5.6-3.7 4.7-5.3 7.1-3.2 5.7.3.4h.7l12-2.6 6.4-1.1 7.6-1.3 3.5 1.6.4 1.6-1.4 3.4-8.2 2-9.6 2-14.3 3.3-.2.1.2.3 6.4.6 2.8.2h6.8l12.6 1 3.3 2 1.9 2.7-.3 2-5.1 2.6-6.8-1.6-16-3.8-5.4-1.3h-.8v.4l4.6 4.5 8.3 7.5L89 80.1l.5 2.4-1.3 2-1.4-.2-9.2-7-3.6-3-8-6.8h-.5v.7l1.8 2.7 9.8 14.7.5 4.5-.7 1.4-2.6 1-2.7-.6-5.8-8-6-9-4.7-8.2-.5.4-2.9 30.2-1.3 1.5-3 1.2-2.5-2-1.4-3 1.4-6.2 1.6-8 1.3-6.4 1.2-7.9.7-2.6v-.2H49L43 72l-9 12.3-7.2 7.6-1.7.7-3-1.5.3-2.8L24 86l10-12.8 6-7.9 4-4.6-.1-.5h-.3L17.2 77.4l-4.7.6-2-2 .2-3 1-1 8-5.5Z"></path></svg></div></div><div class="text-text-400 pt-5 flex-1 text-right text-[0.65rem] leading-[0.85rem] tracking-tighter sm:text-[0.75rem]"><a target="_blank" class="inline-block underline-offset-2 transition-opacity hover:underline select-none opacity-100 duration-700" data-state="closed" href="https://support.anthropic.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on">Claude puede cometer errores. <br class="block sm:hidden">Por favor, verifique las respuestas.</a></div></div></div><div aria-hidden="true" style="height: 0px;"></div></div><div class="sticky bottom-0 mx-auto w-full pt-6 z-[5]"><fieldset class="flex   w-full   min-w-0   flex-col"></fieldset></div><!--EndFragment-->
</body>
</html>2. Consumidor de Procesamiento
bashpython consumidor_procesa_pedidos.py
Se abre la UI Flet con la lista de 📦 Procesador de Pedidos.
Verás el pedido pendiente junto al botón Confirmar envío a logística.
Al pulsar el botón, el pedido se marca como "listo para envío" y se publica en:

Exchange direct_pedidos (routing_key=procesados_logistica)
Exchange notificaciones_fanout (fanout, sin routing key)

Exchange Fanout & Notificaciones
Cuando confirmas un pedido, además de reenviarlo a logística, se dispara el exchange fanout notificaciones_fanout. Éste replica el mensaje a todas las colas ligadas:

cola_email
cola_sms
cola_auditoria

Cada consumidor (Email, SMS, Auditoría) lee su copia de forma independiente y procesa la notificación.
Flujo y evidencias
PasoDescripciónCaptura1UI inicial Procesador: muestra el pedido con botón "Confirmar envío a logística".2Confirmación en UI: aparece "✔ Pedido listo: Brian Alexander Amezquita Parada" en verde tras pulsar el botón.3RabbitMQ – Overview: las colas cola_email y cola_sms reciben 1 mensaje cada una (Ready=1), publicado por el fanout.4RabbitMQ – Detalle fanout: inspecciona el payload JSON entregado a notificaciones_fanout → cola_email / cola_sms.ReintentarClaude aún no tiene la capacidad de ejecutar el código que genera.[Claude puede cometer errores. Por favor, verifique las respuestas.](https://support.anthropic.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on)