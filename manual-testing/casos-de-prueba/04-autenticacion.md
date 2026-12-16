# Casos de prueba: autenticación (HU-004)

## Precondiciones comunes

- El servicio responde a `GET {{baseUrl}}/ping`.
- El entorno `restful-booker-local` está activo en Postman.
- Las variables `baseUrl`, `username` y `password` están configuradas localmente en el entorno. Sus valores no se incluyen en este archivo.
- Para CP-MAN-008, también están configuradas localmente las variables `invalidUsername` e `invalidPassword`, con valores de prueba que no coinciden con las credenciales válidas.
- Para CP-MAN-010 y CP-MAN-011, antes de iniciar cada caso se consulta la lista de reservas con el filtro `firstname` correspondiente. Si ya existe una coincidencia, se añade una letra al final del nombre y se usa el nuevo valor durante todo el caso.

## Datos de reserva para los casos de modificación

Usar estos valores para crear una reserva propia dentro de CP-MAN-010 o CP-MAN-011. Sustituir `<ID>` por el número del caso, sin guiones.

```json
{
  "firstname": "Ana<ID>",
  "lastname": "Inicial",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-10",
    "checkout": "2027-01-15"
  },
  "additionalneeds": "Desayuno"
}
```

Para la actualización con `PUT`, cambiar `lastname` a `"Actualizado"` y `totalprice` a `175`, y enviar también los demás campos.

---

### CP-MAN-007: Obtener un token con credenciales válidas

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Alta: las operaciones protegidas necesitan autenticación válida. |
| **Requerimientos** | RF-007 |
| **Historia y criterio** | HU-004 / CA-004.1 |
| **Técnica de diseño** | Partición de equivalencia (clase: credenciales válidas) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- `username` y `password` están configurados en valores locales protegidos de Postman.

**Datos de prueba:** `{ "username": "{{username}}", "password": "{{password}}" }`.

**Pasos:**

1. Enviar `POST {{baseUrl}}/auth` con el cuerpo indicado y `Content-Type: application/json`.
2. Registrar el código de estado y los nombres de los campos de la respuesta, sin mostrar el valor del token.
3. Si la respuesta contiene `token`, guardarlo en la variable local protegida `token` del entorno.

**Resultado esperado:**

- El código documentado es `200 OK`.
- La respuesta incluye el campo `token`.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-008: Solicitar autenticación con usuario incorrecto y contraseña válida

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Alta: comprueba que un usuario desconocido no obtenga un token con una contraseña válida de referencia. |
| **Requerimientos** | RF-013 |
| **Historia y criterio** | HU-004 / CA-004.3 |
| **Técnica de diseño** | Partición de equivalencia (clase: nombre de usuario inválido y contraseña válida) |
| **Fuente del resultado esperado** | Convención; por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes.
- `invalidUsername` contiene un usuario de prueba incorrecto.
- `password` contiene la contraseña válida configurada localmente.

**Datos de prueba:** `{ "username": "{{invalidUsername}}", "password": "{{password}}" }`.

**Pasos:**

1. Enviar `POST {{baseUrl}}/auth` con el cuerpo indicado y `Content-Type: application/json`.
2. Registrar el código de estado y los nombres de los campos de la respuesta.
3. Anotar si la respuesta incluye un campo `token`, sin copiar su valor.

**Resultado esperado:**

- El sistema rechaza la solicitud y no devuelve un token utilizable.
- El código HTTP y el cuerpo exacto quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-009: Solicitar autenticación con usuario válido y contraseña incorrecta

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Alta: comprueba que una contraseña incorrecta no permita obtener un token. |
| **Requerimientos** | RF-013 |
| **Historia y criterio** | HU-004 / CA-004.4 |
| **Técnica de diseño** | Partición de equivalencia (clase: solicitud con `password` inválido) |
| **Fuente del resultado esperado** | Por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes.

**Datos de prueba:** `{ "username": "{{username}}" , "password": "{{invalidPassword}}" }`.

**Pasos:**

1. Enviar `POST {{baseUrl}}/auth` con el cuerpo indicado y `Content-Type: application/json`.
2. Registrar el código de estado y los nombres de los campos de la respuesta.
3. Anotar si la respuesta incluye un campo `token`, sin copiar su valor.

**Resultado esperado:**

- El sistema rechaza la solicitud y no devuelve un token utilizable.
- El comportamiento esperado, el código HTTP y el cuerpo quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-010: Modificar una reserva propia usando un token en una cookie

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Alta: comprueba autenticación en una operación de modificación asociada a un riesgo del producto. |
| **Requerimientos** | RF-012 |
| **Historia y criterio** | HU-004 / CA-004.2 |
| **Técnica de diseño** | Partición de equivalencia (clase: token válido en cookie) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- La consulta previa por `firstname=AnaCP010` no devuelve reservas.

**Datos de prueba:**

- Crear la reserva con el bloque común y `firstname` = `AnaCP010`.
- Para actualizarla, cambiar `lastname` a `"Actualizado"` y `totalprice` a `175`; enviar también los demás campos.

**Pasos:**

1. Enviar `POST {{baseUrl}}/auth` con `{{username}}` y `{{password}}`. Guardar el campo `token` en la variable local protegida `token`.
2. Enviar `POST {{baseUrl}}/booking` con los datos de prueba.
3. Registrar el `bookingid` devuelto. Usar únicamente ese ID en los pasos restantes.
4. Enviar `PUT {{baseUrl}}/booking/{{bookingId}}` con los datos de actualización y los encabezados `Content-Type: application/json`, `Accept: application/json` y `Cookie: token={{token}}`.
5. Registrar el código y los nombres de los campos de la respuesta, sin mostrar el token.
6. Enviar `GET {{baseUrl}}/booking/{{bookingId}}` y comparar los datos obtenidos con los enviados en la actualización.

**Resultado esperado:**

- La documentación describe `200 OK` para la actualización y una respuesta con los datos de la reserva.
- La reserva del `bookingid` propio refleja los valores enviados.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-011: Modificar una reserva propia usando autenticación básica

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Alta: comprueba la segunda forma documentada de autenticación para modificar una reserva. |
| **Requerimientos** | RF-012 |
| **Historia y criterio** | HU-004 / CA-004.2 |
| **Técnica de diseño** | Partición de equivalencia (clase: credenciales válidas con autenticación básica) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- La consulta previa por `firstname=AnaCP011` no devuelve reservas.

**Datos de prueba:**

- Crear la reserva con el bloque común y `firstname` = `AnaCP011`.
- Para actualizarla, cambiar `lastname` a `"Actualizado"` y `totalprice` a `175`; enviar también los demás campos.
- Usar `{{username}}` y `{{password}}` para la autenticación básica.

**Pasos:**

1. Enviar `POST {{baseUrl}}/booking` con los datos de prueba.
2. Registrar el `bookingid` devuelto. Usar únicamente ese ID en los pasos restantes.
3. En **Authorization**, elegir **Basic Auth** y asignar `{{username}}` a Username y `{{password}}` a Password.
4. Enviar `PUT {{baseUrl}}/booking/{{bookingId}}` con todos los campos de la reserva y los encabezados `Content-Type: application/json` y `Accept: application/json`.
5. Registrar el código de estado y los nombres de los campos de la respuesta.
6. Enviar `GET {{baseUrl}}/booking/{{bookingId}}` y comparar los datos obtenidos con los enviados en la actualización.

**Resultado esperado:**

- La documentación describe Basic Auth como una forma válida de autorizar la actualización.
- La documentación describe `200 OK` para la actualización y una respuesta con los datos de la reserva.
- La reserva del `bookingid` propio refleja los valores enviados.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente