# Casos de prueba: estado del servicio (HU-008)

---

### CP-MAN-012: Comprobar el estado del servicio

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: confirma que el servicio responde antes de ejecutar otras pruebas. |
| **Requerimientos** | RF-001 |
| **Historia y criterio** | HU-008 / CA-008.1, , CA-008.2 |
| **Técnica de diseño** | Prueba positiva |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- La variable `baseUrl` está configurada en Postman.

**Datos de prueba:** no requiere datos en el cuerpo.

**Pasos:**

1. Enviar `GET {{baseUrl}}/ping`.
2. Registrar el código de estado, el tiempo de respuesta y el cuerpo recibido.

**Resultado esperado:**

- El código documentado es `201 Created` (CA-008.1).
- Registrar en Postman el código HTTP, el tiempo de respuesta y el cuerpo observado (CA-008.2).

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente