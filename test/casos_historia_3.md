# Casos de prueba — Historia de Usuario 3: Solicitar soporte

## TC-005 — Solicitud correcta de soporte

- **Tipo:** Positivo
- **Objetivo:** Validar que la opción `Soporte` muestre un mensaje de ayuda.
- **Precondiciones:** El bot está activo y el menú principal está visible.
- **Datos de prueba:** Opción `Soporte`.
- **Pasos:**
  1. Iniciar la conversación.
  2. Esperar que se muestre el menú principal.
  3. Seleccionar la opción `Soporte`.
  4. Revisar el mensaje recibido.
- **Resultado esperado:** El bot envía un mensaje claro indicando que el usuario recibirá asistencia, sin afectar las demás opciones del menú.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura del mensaje de soporte.

---

## TC-006 — Opción incorrecta dentro de soporte

- **Tipo:** Negativo
- **Objetivo:** Validar que el flujo de soporte controle una respuesta no reconocida.
- **Precondiciones:** El usuario se encuentra en el flujo de soporte.
- **Datos de prueba:** Mensaje `999`.
- **Pasos:**
  1. Seleccionar la opción `Soporte`.
  2. Enviar el mensaje `999`.
  3. Esperar la respuesta.
- **Resultado esperado:** El bot comunica que la entrada no es válida y permite continuar o regresar al menú principal, sin afectar el funcionamiento del pedido.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura de la validación.
