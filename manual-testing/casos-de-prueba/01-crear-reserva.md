# Casos de prueba: crear una reserva

## Precondiciones comunes

- El servicio responde a `GET /ping`.
- La variable `baseUrl` está definida en Postman.
- Cada caso usa un `firstname` propio: `Ana` más el identificador del caso sin guiones (por ejemplo, `AnaCP002`), para localizar sus datos entre los de otras personas.
- No se incluirán tokens ni credenciales en estos casos.
- Antes de cada ejecución, consultar GET {{baseUrl}}/booking con el filtro firstname del caso y confirmar que no devuelve resultados. Si devuelve alguno, añadir una letra al final del firstname (por ejemplo, AnaCP004b) y usarlo en todo el caso.

## Datos base (DB-01)

```json
{
  "firstname": "Ana<ID>",
  "lastname": "Prueba",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": { "checkin": "2027-01-10", "checkout": "2027-01-15" },
  "additionalneeds": "Desayuno"
}
```

`<ID>` se sustituye por el identificador del caso, sin guiones.


## Análisis de particiones de `totalprice`

La documentación define `totalprice` como un campo numérico, pero no especifica un rango válido ni indica si acepta cero o valores negativos. Por eso, esos comportamientos se verificarán mediante pruebas; no se consideran reglas documentadas.

| Clase de equivalencia | Representante | Tipo de dato | Resultado esperado y fuente |
|---|---:|---|---|
| Número positivo | `150` | Número | **Documentación:** el campo es numérico. La respuesta concreta de la API se registra durante la ejecución. |
| Cero | `0` | Número | **Por verificar:** la documentación no indica si cero es válido. |
| Número negativo | `-1` | Número | **Por verificar:** la documentación no define un valor mínimo. |
| Texto no numérico | `"abc"` | Texto | **Documentación:** el campo está definido como numérico. Se espera rechazo por convención, pero la respuesta concreta queda **por verificar**. |

### Valores límite exploratorios

Se probarán `-1`, `0` y `1` para observar el comportamiento alrededor de cero. Son valores exploratorios, no límites oficiales de la API. La documentación tampoco define un límite superior.

---

### CP-MAN-001: Crear una reserva con todos los campos documentados

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Alta |
| **Requerimientos** | RF-008 |
| **Historia y criterio** | HU-001 / CA-001.1 |
| **Técnica de diseño** | Partición de equivalencia: datos válidos |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:** las comunes.

**Datos de prueba:**

```json
{
  "firstname": "AnaCP001",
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

1. En Postman, seleccionar el método `POST`.
2. Ingresar la URL `{{baseUrl}}/booking`.
3. Configurar el encabezado `Content-Type: application/json`.
4. Enviar el cuerpo JSON indicado en los datos de prueba.
5. Registrar el código de estado y el cuerpo de la respuesta.

**Resultado esperado:**

- El sistema devuelve `200 OK`.
- La respuesta contiene `bookingid`.
- La respuesta contiene el objeto `booking` con los datos enviados.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-002: Intentar crear una reserva sin el campo `lastname`

| Campo | Valor |
|---|---|
| **Tipo** | Negativo / Validación |
| **Prioridad** | Media |
| **Requerimientos** | RF-016 |
| **Historia y criterio** | HU-001 / CA-001.2 |
| **Técnica de diseño** | Partición de equivalencia: campo requerido ausente |
| **Fuente del resultado esperado** | Convención; por verificar |

**Precondiciones:** las comunes.

**Datos de prueba:**

DB-01 con `firstname` = `AnaCP002` y **sin** el campo `lastname`. Se asume que `lastname` es necesario porque figura en el cuerpo documentado, aunque la documentación no indica qué campos son obligatorios.

**Pasos:**

1. En Postman, enviar `POST {{baseUrl}}/booking` con el cuerpo sin el campo `lastname`.
2. Registrar el código de estado y el cuerpo de la respuesta.
3. Consultar `GET {{baseUrl}}/booking` con el filtro `firstname=AnaCP002`.
4. Registrar si la respuesta contiene algún `bookingid` para ese nombre.

**Resultado esperado:**

- Según la convención de RF-016, se espera que la solicitud sea rechazada y no cree una reserva.
- El código HTTP y el cuerpo de error quedan por verificar.
- En la consulta posterior no debería aparecer un ID asociado al nombre de prueba. La representación exacta de una lista sin coincidencias queda por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-003: Crear y consultar la reserva mediante el ID devuelto

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Alta |
| **Requerimientos** | RF-008, RF-020 |
| **Historia y criterio** | HU-001 / CA-001.1, CA-001.3 |
| **Técnica de diseño** | Flujo de creación y consulta |
| **Fuente del resultado esperado** | Documentación para las respuestas exitosas; Convención; por verificar para la coincidencia de datos |

**Precondiciones:** las comunes.

**Datos de prueba:**

```json
{
  "firstname": "AnaCP003",
  "lastname": "Prueba",
  "totalprice": 275,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-02-10",
    "checkout": "2027-02-12"
  },
  "additionalneeds": "Cuna"
}
```

**Pasos:**

1. Enviar `POST {{baseUrl}}/booking` con el cuerpo indicado.
2. Registrar el código de estado, el cuerpo y el valor de `bookingid`.
3. Usar ese `bookingid` en `GET {{baseUrl}}/booking/:id`.
4. Registrar el código de estado y el cuerpo de la consulta.
5. Comparar los campos de la reserva consultada con los enviados en la creación.

**Resultado esperado:**

- La creación devuelve `200 OK`, un `bookingid` y el objeto `booking`.
- La consulta devuelve `200 OK` y los campos documentados de la reserva.
- Que todos los valores consultados coincidan exactamente con los enviados es una expectativa de RF-020 y queda por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-004: Crear una reserva con `totalprice` igual a cero

| Campo | Valor |
|---|---|
| **Tipo** | Límite / Por verificar |
| **Prioridad** | Media |
| **Requerimientos** | RF-008, RF-016 |
| **Historia y criterio** | HU-001 / sin criterio: caso de comportamiento por verificar |
| **Técnica de diseño** | Análisis de valores límite |
| **Fuente del resultado esperado** | Por verificar |

**Precondiciones:** las comunes.

**Datos de prueba:**

DB-01 con `totalprice` = 0 y `firstname` = `AnaCP004`.

**Pasos:**

1. Enviar `POST {{baseUrl}}/booking` con `totalprice` igual a `0`.
2. Registrar el código de estado y el cuerpo de la respuesta.
3. Si se devuelve un `bookingid`, consultarlo mediante `GET {{baseUrl}}/booking/:id` y registrar el resultado.
4. En cualquier caso, consultar `GET {{baseUrl}}/booking` con el filtro `firstname=AnaCP004` y registrar si existe alguna reserva con ese nombre.

**Resultado esperado:**

- La documentación define `totalprice` como número, pero no indica si cero es un valor aceptado.
- La aceptación o rechazo de este valor queda por verificar; registrar el comportamiento observado sin clasificarlo como defecto hasta que exista una expectativa verificable.
- Si la solicitud se rechaza, el paso 4 no debería encontrar ninguna reserva con ese nombre. Si se acepta, debería encontrar una, con el precio 0 (por verificar).

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-005: Crear una reserva con `totalprice` negativo

| Campo | Valor |
|---|---|
| **Tipo** | Límite / Por verificar |
| **Prioridad** | Media |
| **Requerimientos** | RF-008, RF-016 |
| **Historia y criterio** | HU-001 / sin criterio: caso de comportamiento por verificar|
| **Técnica de diseño** | Análisis de valores límite |
| **Fuente del resultado esperado** | Por verificar |

**Precondiciones:** las comunes.

**Datos de prueba:**

DB-01 con `totalprice` = -1 y `firstname` = `AnaCP005`.

**Pasos:**

1. Enviar `POST {{baseUrl}}/booking` con `totalprice` igual a `-1`.
2. Registrar el código de estado y el cuerpo de la respuesta.
3. Si se devuelve un `bookingid`, consultarlo mediante `GET {{baseUrl}}/booking/:id` y registrar el resultado.
4. En cualquier caso, consultar `GET {{baseUrl}}/booking` con el filtro `firstname=AnaCP005` y registrar si existe alguna reserva con ese nombre.

**Resultado esperado:**

- La documentación define `totalprice` como número, pero no establece un valor mínimo ni indica si acepta valores negativos.
- La aceptación o rechazo de este valor queda por verificar; registrar el comportamiento observado sin clasificarlo como defecto hasta contar con una regla aprobada.
- Si la solicitud se rechaza, el paso 4 no debería encontrar ninguna reserva con ese nombre. Si se acepta, debería encontrar una, con el precio -1 (por verificar).

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-006: Crear una reserva con texto en `totalprice`

| Campo | Valor |
|---|---|
| **Tipo** | Negativo / Validación |
| **Prioridad** | Media |
| **Requerimientos** | RF-016 |
| **Historia y criterio** | HU-001 / CA-001.4 |
| **Técnica de diseño** | Partición de equivalencia: tipo de dato incorrecto |
| **Fuente del resultado esperado** | Documentación para el tipo Number; Convención; por verificar para el rechazo |

**Precondiciones:** las comunes.

**Datos de prueba:**

DB-01 con `"totalprice": "abc"` y `firstname` = `AnaCP006`.

**Pasos:**

1. Enviar `POST {{baseUrl}}/booking` con `totalprice` como texto.
2. Registrar el código de estado y el cuerpo de la respuesta.
3. Consultar `GET {{baseUrl}}/booking` con el filtro `firstname=AnaCP006`.
4. Registrar si la respuesta contiene algún `bookingid` para ese nombre.

**Resultado esperado:**

- La documentación define `totalprice` como un número; el texto `"abc"` no cumple ese tipo.
- Según la convención de RF-016, se espera que la solicitud sea rechazada y que no se cree la reserva.
- El código HTTP, el cuerpo del error y la ausencia de una reserva quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente