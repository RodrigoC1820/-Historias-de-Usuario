# Casos de prueba — Historia de Usuario 1: Menú principal

## TC-001 — Visualización correcta del menú principal

- **Tipo:** Positivo
- **Objetivo:** Validar que el bot muestre correctamente el menú principal al iniciar la conversación.
- **Precondiciones:** El bot de Telegram está activo y conectado al flujo de n8n.
- **Datos de prueba:** Comando `/start` o mensaje inicial `Hola`.
- **Pasos:**
  1. Abrir el chat del bot en Telegram.
  2. Enviar el comando `/start` o el mensaje `Hola`.
  3. Esperar la respuesta del bot.
  4. Revisar las opciones mostradas.
- **Resultado esperado:** El bot muestra una sola vez el menú principal con las opciones `Pedido`, `Soporte` y `Menú principal`.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura de pantalla del menú mostrado por el bot.

---

## TC-002 — Mensaje no reconocido al iniciar

- **Tipo:** Negativo
- **Objetivo:** Validar que el bot responda adecuadamente cuando recibe un mensaje que no corresponde a una opción válida.
- **Precondiciones:** El bot está activo y el usuario tiene acceso al chat.
- **Datos de prueba:** Mensaje `xyz123`.
- **Pasos:**
  1. Abrir el chat del bot.
  2. Enviar el mensaje `xyz123`.
  3. Esperar la respuesta del bot.
- **Resultado esperado:** El bot informa que la opción no es válida y vuelve a mostrar o indica cómo regresar al menú principal, sin detener el flujo.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura de la respuesta obtenida.
