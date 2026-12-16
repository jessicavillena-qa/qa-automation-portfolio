# Casos de prueba: consultar una reserva (HU-003)

## Precondiciones comunes

- El servicio responde a `GET {{baseUrl}}/ping`.
- El entorno `restful-booker-local` está activo en Postman.
- La variable `baseUrl` está configurada localmente.
- Para CP-MAN-013, CP-MAN-014 y CP-MAN-015, comprobar antes que el `firstname` del caso no corresponda a una reserva existente. Si existe, añadir una letra al final y usar el nuevo valor en todo el caso.

---

### CP-MAN-013: Consultar una reserva propia por su identificador

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: comprueba la consulta de una reserva existente; la prioridad se basa en la evaluación inicial de riesgos del proyecto. |
| **Requerimientos** | RF-005 |
| **Historia y criterio** | HU-003 / CA-003.1 |
| **Técnica de diseño** | Partición de equivalencia (clase: identificador de reserva existente) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Esta prueba crea su propia reserva con `firstname` = `AnaCP013`.

**Datos de prueba:**

```json
{
  "firstname": "AnaCP013",
  "lastname": "Prueba",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-10",
    "checkout": "2027-01-15"
  },
  "additionalneeds": "Desayuno"
}
```

**Pasos:**

1. Enviar `POST {{baseUrl}}/booking` con los datos de prueba y `Content-Type: application/json`.
2. Registrar el `bookingid` devuelto.
3. Enviar `GET {{baseUrl}}/booking/{{bookingId}}`.
4. Registrar el código de estado y los nombres de los campos devueltos.
5. Comparar los valores de la respuesta con los enviados al crear la reserva.

**Resultado esperado:**

- La respuesta de la consulta es `200 OK`.
- La respuesta incluye los campos documentados de la reserva: `firstname`, `lastname`, `totalprice`, `depositpaid`, `bookingdates` y `additionalneeds`.
- Los valores devueltos coinciden con los datos enviados al crear la reserva.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-014: Consultar una reserva propia solicitando respuesta JSON

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: comprueba una representación documentada de la consulta. |
| **Requerimientos** | RF-006 |
| **Historia y criterio** | HU-003 / CA-003.2 |
| **Técnica de diseño** | Partición de equivalencia (clase: encabezado `Accept: application/json`) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Esta prueba crea su propia reserva con `firstname` = `AnaCP014`.

**Datos de prueba:** usar una reserva con datos ficticios y conservar sus valores para compararlos con la respuesta.

**Pasos:**

1. Enviar `POST {{baseUrl}}/booking` con los datos de prueba y `Content-Type: application/json`.
2. Registrar el `bookingid` devuelto.
3. Enviar `GET {{baseUrl}}/booking/{{bookingId}}` con el encabezado `Accept: application/json`.
4. Registrar el código de estado, el formato recibido y los nombres de los campos.
5. Comparar los valores devueltos con los enviados al crear la reserva.

**Resultado esperado:**

- La respuesta corresponde al formato JSON solicitado.
- La respuesta es `200 OK` e incluye los campos documentados de la reserva.
- Los valores devueltos coinciden con los datos enviados al crearla.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-015: Consultar una reserva propia solicitando respuesta XML

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: comprueba la segunda representación documentada de la consulta. |
| **Requerimientos** | RF-006 |
| **Historia y criterio** | HU-003 / CA-003.2 |
| **Técnica de diseño** | Partición de equivalencia (clase: encabezado `Accept: application/xml`) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Esta prueba crea su propia reserva con `firstname` = `AnaCP015`.

**Datos de prueba:** usar una reserva con datos ficticios y conservar sus valores para compararlos con la respuesta.

**Pasos:**

1. Enviar `POST {{baseUrl}}/booking` con los datos de prueba y `Content-Type: application/json`.
2. Registrar el `bookingid` devuelto.
3. Enviar `GET {{baseUrl}}/booking/{{bookingId}}` con el encabezado `Accept: application/xml`.
4. Registrar el código de estado, el formato recibido y los nombres de los elementos XML.
5. Comparar los valores devueltos con los enviados al crear la reserva.

**Resultado esperado:**

- La respuesta corresponde al formato XML solicitado, según lo documentado.
- La respuesta es `200 OK`.
- La respuesta representa los datos de la reserva creada. Registrar los elementos XML que se observen y compararlos con los valores enviados.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-016: Consultar un identificador que se asume inexistente

| Campo | Valor |
|---|---|
| **Tipo** | Negativo / exploratorio |
| **Prioridad** | Media: explora el comportamiento ante un identificador sin reserva asociada. |
| **Requerimientos** | RF-015 |
| **Historia y criterio** | HU-003 / CA-003.3 |
| **Técnica de diseño** | Partición de equivalencia (clase: identificador que se asume inexistente) |
| **Fuente del resultado esperado** | Convención; por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Se asume que el identificador `987654321` no corresponde a ninguna reserva. La API no permite garantizar que nunca vaya a existir.

**Datos de prueba:** identificador `987654321`. Tiene nueve cifras: es improbable y queda dentro del rango de un entero habitual.

**Pasos:**

1. Enviar `GET {{baseUrl}}/booking/987654321`.
2. Registrar el código de estado y el cuerpo de la respuesta.
3. Anotar si la respuesta informa que la reserva no existe.

**Resultado esperado:**

- La respuesta no contiene los campos de ninguna reserva (`firstname`, `lastname`, `totalprice`, `depositpaid`, `bookingdates`, `additionalneeds`).
- Se espera que el sistema informe de que no existe una reserva asociada al identificador. El comportamiento exacto, el código HTTP y el cuerpo quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente