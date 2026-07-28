# Casos de prueba — Historia de Usuario 2: Realizar pedido

## TC-003 — Inicio correcto del proceso de pedido

- **Tipo:** Positivo
- **Objetivo:** Validar que la opción `Pedido` inicie el proceso de solicitud de productos o servicios.
- **Precondiciones:** El usuario se encuentra en el menú principal y el bot está activo.
- **Datos de prueba:** Opción `Pedido`.
- **Pasos:**
  1. Iniciar la conversación con el bot.
  2. Esperar que aparezca el menú principal.
  3. Seleccionar la opción `Pedido`.
  4. Revisar la respuesta recibida.
- **Resultado esperado:** El bot envía una sola respuesta clara relacionada con el proceso de pedido y guía al usuario al siguiente paso.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura del mensaje que inicia el pedido.

---

## TC-004 — Entrada inválida durante el proceso de pedido

- **Tipo:** Negativo
- **Objetivo:** Validar que el bot controle una entrada no permitida dentro del flujo de pedido.
- **Precondiciones:** El usuario ya seleccionó la opción `Pedido`.
- **Datos de prueba:** Texto no relacionado: `No sé`.
- **Pasos:**
  1. Seleccionar la opción `Pedido`.
  2. Esperar la solicitud del siguiente dato.
  3. Enviar el texto `No sé`.
  4. Revisar la respuesta del bot.
- **Resultado esperado:** El bot informa que el dato no es válido o solicita nuevamente la información, sin duplicar mensajes ni finalizar inesperadamente el flujo.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura o registro del flujo.
