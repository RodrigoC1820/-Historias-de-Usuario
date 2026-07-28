# Casos de prueba — Historia de Usuario 4: Mensajes automáticos

## TC-007 — Respuesta automática correspondiente a cada opción

- **Tipo:** Positivo
- **Objetivo:** Validar que cada opción del menú genere una respuesta automática específica y comprensible.
- **Precondiciones:** El bot está activo y muestra el menú principal.
- **Datos de prueba:** Opciones `Pedido` y `Soporte`.
- **Pasos:**
  1. Seleccionar `Pedido`.
  2. Registrar la respuesta recibida.
  3. Regresar al menú principal.
  4. Seleccionar `Soporte`.
  5. Registrar la respuesta recibida.
  6. Comparar ambos mensajes.
- **Resultado esperado:** Cada opción genera una respuesta diferente, relacionada con la acción seleccionada y entendible para el usuario.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar capturas de ambas respuestas.

---

## TC-008 — Verificación de mensajes duplicados

- **Tipo:** Negativo
- **Objetivo:** Validar que el bot no envíe respuestas duplicadas ante una sola selección.
- **Precondiciones:** El bot está activo y el menú principal está visible.
- **Datos de prueba:** Una sola selección de la opción `Pedido`.
- **Pasos:**
  1. Abrir el menú principal.
  2. Presionar una sola vez la opción `Pedido`.
  3. Esperar unos segundos.
  4. Contar los mensajes automáticos recibidos.
- **Resultado esperado:** El bot envía únicamente un mensaje correspondiente a la selección realizada.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura donde se observe la cantidad de mensajes recibidos.
