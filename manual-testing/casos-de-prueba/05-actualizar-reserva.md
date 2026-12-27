# Casos de prueba: actualizar una reserva completa (HU-005)

## Precondiciones comunes

- El entorno `restful-booker-local` está activo en Postman.
- La variable `baseUrl` está configurada.
- Cada caso crea su propia reserva cuando necesita un identificador existente.
- Los valores de autenticación utilizados durante la ejecución se gestionan localmente en Postman.
- Se obtiene un token con `POST {{baseUrl}}/auth` y se guarda en la variable local `token`.
- Salvo que el caso indique otra cosa, cada PUT envía `Content-Type: application/json`, `Accept: application/json` y `Cookie: token={{token}}`.

## Datos base (DB-03)

Sustituir `<ID>` por el identificador del caso sin guiones.

```json
{
  "firstname": "Ana<ID>",
  "lastname": "Prueba",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2028-01-10",
    "checkout": "2028-01-15"
  },
  "additionalneeds": "Desayuno"
}
```

---

### CP-MAN-029: Actualizar una reserva con todos los campos

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Alta: verifica la actualización completa de una reserva. |
| **Requerimientos** | RF-009, RF-014 |
| **Historia y criterio** | HU-005 / CA-005.1 |
| **Técnica de diseño** | Partición de equivalencia (datos válidos) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.

**Datos de prueba:**

Usar DB-03 con `firstname=AnaCP029`. Para la actualización, cambiar `lastname` a `Actualizado` y `totalprice` a `175`. Conservar los demás campos.

**Pasos:**

1. Crear la reserva con `POST {{baseUrl}}/booking`.
2. Registrar su `bookingId`.
3. Enviar `PUT {{baseUrl}}/booking/{{bookingId}}` con los datos completos actualizados y `Content-Type: application/json`.
4. Registrar el código HTTP y los campos devueltos.
5. Consultar `GET {{baseUrl}}/booking/{{bookingId}}`.
6. Comparar los datos obtenidos con los enviados en la actualización.ßß

**Resultado esperado:**

- La actualización responde con `200 OK`.
- La respuesta contiene los datos actualizados.
- La consulta posterior devuelve `lastname=Actualizado` y `totalprice=175`, junto con los demás valores enviados.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-030: Actualizar un identificador inexistente

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Media: comprueba el comportamiento ante un recurso inexistente. |
| **Requerimientos** | RF-017 |
| **Historia y criterio** | HU-005 / CA-005.3 |
| **Técnica de diseño** | Partición de equivalencia (identificador inexistente) |
| **Fuente del resultado esperado** | Convención; por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes.
- El identificador `999999999` no aparece en la lista de reservas antes de ejecutar el caso.

**Datos de prueba:**

- Identificador: `999999999`.
- Cuerpo completo basado en DB-03, con `firstname=AnaCP030`.

**Pasos:**

1. Consultar `GET {{baseUrl}}/booking` y confirmar que `999999999` no figura entre los identificadores.
2. Enviar `PUT {{baseUrl}}/booking/999999999` con los datos de prueba.
3. Registrar el código HTTP y el cuerpo recibido.
4. Consultar `GET {{baseUrl}}/booking?firstname=AnaCP030`.
5. Registrar si la consulta devuelve algún identificador asociado al nombre de prueba.

**Resultado esperado:**

- Se espera que la respuesta indique que el recurso no existe.
- No se crea una reserva nueva ni se modifica otra.
- El código HTTP y el cuerpo exacto quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-031: Actualizar con texto en `totalprice`

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Media: comprueba el tratamiento de un precio con tipo incorrecto. |
| **Requerimientos** | RF-018 |
| **Historia y criterio** | HU-005 / CA-005.4 |
| **Técnica de diseño** | Partición de equivalencia (tipo inválido) |
| **Fuente del resultado esperado** | Convención; por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Se dispone de una reserva propia creada para este caso.

**Datos de prueba:**

Usar DB-03 con `firstname=AnaCP031`. En el cuerpo de actualización, sustituir `totalprice` por `"abc"`.

**Pasos:**

1. Crear la reserva y registrar su `bookingId`.
2. Consultar la reserva con `GET {{baseUrl}}/booking/{{bookingId}}` y guardar los campos originales.
3. Enviar `PUT {{baseUrl}}/booking/{{bookingId}}` con `totalprice` como texto.
4. Registrar el código HTTP y el cuerpo.
5. Consultar nuevamente la reserva.
6. Comparar todos los campos con los valores del paso 2.

**Resultado esperado:**

- Se espera que el sistema rechace la actualización.
- La reserva conserva sus valores anteriores.
- El código HTTP y el cuerpo quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-032: Actualizar una reserva sin `lastname`

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Media: comprueba la respuesta ante un campo ausente. |
| **Requerimientos** | RF-018 |
| **Historia y criterio** | HU-005 / CA-005.5 |
| **Técnica de diseño** | Partición de equivalencia (campo ausente) |
| **Fuente del resultado esperado** | Convención; por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes.

**Datos de prueba:**

Crear la reserva con DB-03 y `firstname=AnaCP032`. Para la actualización, omitir `lastname` del cuerpo y conservar los demás campos.

**Pasos:**

1. Crear la reserva y registrar su `bookingId`.
2. Consultar la reserva con `GET {{baseUrl}}/booking/{{bookingId}}` y guardar sus campos originales.
3. Enviar `PUT {{baseUrl}}/booking/{{bookingId}}` con el cuerpo sin `lastname`.
4. Registrar el código HTTP y el cuerpo recibido.
5. Consultar nuevamente la reserva.
6. Comparar todos los campos con los valores del paso 2.

**Resultado esperado:**

- Se espera que el sistema rechace la actualización.
- La reserva conserva sus datos anteriores.
- El código HTTP y el cuerpo quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

### CP-MAN-033: Intentar actualizar una reserva sin token

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Alta: un cambio sin autorización afecta la integridad de los datos. |
| **Requerimientos** | RF-012 |
| **Historia y criterio** | HU-005 / CA-005.2 |
| **Técnica de diseño** | Partición de equivalencia (credencial ausente) |
| **Fuente del resultado esperado** | Convención; por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes, excepto el envío del token.
- Se han borrado las cookies guardadas en Postman para el dominio de la API.

**Datos de prueba:**

DB-03 con `firstname=AnaCP033`. Para la actualización, usar `lastname=Actualizado`.

**Pasos:**

1. Crear la reserva y registrar su `bookingId`.
2. Consultar la reserva y guardar sus campos originales.
3. Enviar `PUT {{baseUrl}}/booking/{{bookingId}}` con el cuerpo completo, sin los encabezados `Cookie` ni `Authorization`.
4. Registrar el código HTTP y el cuerpo recibido.
5. Consultar nuevamente la reserva y comparar con el paso 2.

**Resultado esperado:**

- El sistema rechaza la actualización.
- La reserva conserva sus datos anteriores.
- El código HTTP y el cuerpo quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-034: Intentar actualizar una reserva con un token inválido

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Alta: un token no válido no debe permitir cambios. |
| **Requerimientos** | RF-012 |
| **Historia y criterio** | HU-005 / CA-005.2 |
| **Técnica de diseño** | Partición de equivalencia (credencial inválida) |
| **Fuente del resultado esperado** | Convención; por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes, excepto el token válido.
- Se han borrado las cookies guardadas en Postman para el dominio de la API.

**Datos de prueba:**

DB-03 con `firstname=AnaCP034`. Para la actualización, usar `lastname=Actualizado`. Token ficticio: `invalido123`.

**Pasos:**

1. Crear la reserva y registrar su `bookingId`.
2. Consultar la reserva y guardar sus campos originales.
3. Enviar `PUT {{baseUrl}}/booking/{{bookingId}}` con el cuerpo completo y `Cookie: token=invalido123`, sin `Authorization`.
4. Registrar el código HTTP y el cuerpo recibido.
5. Consultar nuevamente la reserva y comparar con el paso 2.

**Resultado esperado:**

- El sistema rechaza la actualización.
- La reserva conserva sus datos anteriores.
- El código HTTP y el cuerpo quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente