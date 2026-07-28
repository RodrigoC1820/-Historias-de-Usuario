# Casos de prueba — Historia de Usuario 5: Flujo guiado

## TC-009 — Navegación completa por el flujo guiado

- **Tipo:** Positivo
- **Objetivo:** Validar que el bot guíe al usuario desde el menú principal hacia una opción y permita regresar al inicio.
- **Precondiciones:** El bot está activo y el usuario puede iniciar una conversación.
- **Datos de prueba:** `/start`, opción `Pedido` y opción `Menú principal`.
- **Pasos:**
  1. Enviar `/start`.
  2. Seleccionar la opción `Pedido`.
  3. Revisar la indicación del siguiente paso.
  4. Seleccionar la opción `Menú principal`.
  5. Revisar la pantalla o mensaje mostrado.
- **Resultado esperado:** El flujo inicia en el menú principal, dirige al usuario al proceso de pedido y permite regresar correctamente al menú principal.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar capturas de cada etapa del recorrido.

---

## TC-010 — Intento de regresar mediante una opción inexistente

- **Tipo:** Negativo
- **Objetivo:** Validar el comportamiento cuando el usuario intenta regresar usando una entrada no configurada.
- **Precondiciones:** El usuario está dentro de un flujo diferente al menú principal.
- **Datos de prueba:** Mensaje `volver atrás`.
- **Pasos:**
  1. Iniciar la conversación.
  2. Ingresar al flujo de `Pedido` o `Soporte`.
  3. Enviar el texto `volver atrás`.
  4. Revisar la respuesta del bot.
- **Resultado esperado:** El bot informa que la opción no es reconocida y ofrece o indica la opción válida `Menú principal`, sin bloquear la conversación.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura de la respuesta.
