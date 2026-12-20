# Casos de prueba: consultar la lista de reservas (HU-002)

## Información de los filtros

La operación `GET {{baseUrl}}/booking` permite consultar identificadores de reservas y aplicar estos filtros:

| Parámetro | Qué filtra | Condición documentada |
|---|---|---|
| `firstname` | Nombre de la persona asociada a la reserva | Devuelve coincidencias con el nombre enviado. |
| `lastname` | Apellido de la persona asociada a la reserva | Devuelve coincidencias con el apellido enviado. |
| `checkin` | Fecha de entrada de la reserva | Devuelve reservas cuya fecha de entrada es mayor o igual que la fecha del filtro. |
| `checkout` | Fecha de salida de la reserva | Devuelve reservas cuya fecha de salida es mayor o igual que la fecha del filtro. |

Los filtros de fecha deben enviarse con el formato `CCYY-MM-DD`, por ejemplo: `2028-01-10`.

**Nota:** la documentación consultada no deja claro si se pueden combinar filtros de nombre con filtros de fecha. Esa combinación queda como pregunta para las pruebas exploratorias.

## Precondiciones comunes

- El servicio responde a `GET {{baseUrl}}/ping`.
- El entorno de Postman `restful-booker-local` está activo.
- La variable `baseUrl` está configurada en Postman.
- Las solicitudes GET de este módulo no requieren autenticación.
- Cada caso que necesita una reserva crea la suya y guarda el `bookingId` devuelto.
- Las variables y los datos usados en estos casos no contienen credenciales ni tokens.
- No se usa una cantidad fija de reservas como resultado esperado, porque el servicio es compartido y sus datos pueden cambiar.

## Datos base de reserva (DB-02)

Usar estos datos cuando un caso indique que necesita crear una reserva. Sustituir `<ID>` por el identificador del caso, sin guiones. Cambiar las fechas cuando el caso lo indique.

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

### CP-MAN-017: Listar reservas sin filtros

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: verifica la consulta básica de identificadores de reservas. |
| **Requerimientos** | RF-002 |
| **Historia y criterio** | HU-002 / CA-002.1 |
| **Técnica de diseño** | Partición de equivalencia (clase: solicitud sin filtros) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.

**Datos de prueba:** no requiere datos propios ni cuerpo de solicitud.

**Pasos:**

1. Enviar `GET {{baseUrl}}/booking` sin parámetros.
2. Registrar el código HTTP y los nombres de campos de los elementos devueltos.

**Resultado esperado:**

- El código documentado es `200 OK`.
- La respuesta es una lista cuyos elementos incluyen el campo `bookingId`.
- No se valida una cantidad fija de elementos.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-018: Filtrar por el `firstname` de una reserva propia

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: verifica el filtro documentado por nombre. |
| **Requerimientos** | RF-003 |
| **Historia y criterio** | HU-002 / CA-002.2 |
| **Técnica de diseño** | Partición de equivalencia (clase: `firstname` coincidente) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Confirmar que no haya una reserva con `firstname=AnaCP018`; si existe, añadir una letra al final y usar el nuevo valor en todo el caso.

**Datos de prueba:** DB-02 con `firstname` = `AnaCP018`.

**Pasos:**

1. Crear una reserva mediante `POST {{baseUrl}}/booking` usando los datos de prueba.
2. Registrar el `bookingId` devuelto.
3. Enviar `GET {{baseUrl}}/booking?firstname=AnaCP018`.
4. Registrar los identificadores devueltos y comprobar si aparece el `bookingId` creado en el paso 1.

**Resultado esperado:**

- El código documentado para la consulta es `200 OK`.
- La lista incluye el `bookingId` de la reserva propia.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-019: Filtrar por el `lastname` de una reserva propia

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: verifica el filtro documentado por apellido. |
| **Requerimientos** | RF-003 |
| **Historia y criterio** | HU-002 / CA-002.5 |
| **Técnica de diseño** | Partición de equivalencia (clase: `lastname` coincidente) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.

**Datos de prueba:** DB-02 con `firstname` = `AnaCP019` y `lastname` = `ApellidoCP019`.

**Pasos:**

1. Crear una reserva `POST {{baseUrl}}/booking` usando los datos de prueba.
2. Registrar el `bookingId` devuelto.
3. Enviar `GET {{baseUrl}}/booking?lastname=ApellidoCP019`.
4. Registrar los identificadores devueltos y comprobar si aparece el `bookingId` propio.

**Resultado esperado:**

- El código documentado para la consulta es `200 OK`.
- La lista incluye el `bookingId` de la reserva propia.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-020: Filtrar por un `firstname` sin coincidencias

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Baja: explora cómo se representa una búsqueda sin coincidencias. |
| **Requerimientos** | RF-003 |
| **Historia y criterio** | HU-002 / CA-002.4 |
| **Técnica de diseño** | Partición de equivalencia (clase: nombre sin coincidencias) |
| **Fuente del resultado esperado** | Por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Usar un nombre ficticio e improbable, por ejemplo `SinCoincidenciasCP020`, y verificar antes que no aparezca en los datos disponibles.

**Datos de prueba:** `firstname=SinCoincidenciasCP020`.

**Pasos:**

1. Enviar `GET {{baseUrl}}/booking?firstname=SinCoincidenciasCP020`.
2. Registrar el código HTTP y el cuerpo recibido.

**Resultado esperado:**

- Se espera que la lista no incluya identificadores de reservas.
- La representación exacta de la lista vacía queda por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-021: Filtrar por `checkin` un día antes de la entrada propia

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: comprueba el borde anterior para el filtro de entrada. |
| **Requerimientos** | RF-004 |
| **Historia y criterio** | HU-002 / CA-002.3 |
| **Técnica de diseño** | Análisis de valores límite (B−1) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Confirmar que no haya una reserva con `firstname=AnaCP021`; si existe, añadir una letra al final.

**Datos de prueba:** DB-02 con `firstname` = `AnaCP021` y `checkin` = `2028-01-10`. El filtro será `2028-01-09`.

**Pasos:**

1. Crear una reserva propia con los datos indicados.
2. Registrar el `bookingId` devuelto.
3. Enviar `GET {{baseUrl}}/booking?checkin=2028-01-09`.
4. Registrar los identificadores devueltos
5. Comprobar si aparece el `bookingId` propio.

**Resultado esperado:**

- El código documentado para la consulta es `200 OK`.
- El `bookingId` propio aparece, porque su fecha de entrada (`2028-01-10`) es posterior a la fecha del filtro (`2028-01-09`).

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-022: Filtrar por `checkin` en la fecha de entrada propia

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: comprueba la inclusión de la fecha exacta en el filtro. |
| **Requerimientos** | RF-004 |
| **Historia y criterio** | HU-002 / CA-002.3 |
| **Técnica de diseño** | Análisis de valores límite (B) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Confirmar que no haya una reserva con `firstname=AnaCP022`; si existe, añadir una letra al final.

**Datos de prueba:** DB-02 con `firstname` = `AnaCP022` y `checkin` = `2028-01-10`. El filtro será `2028-01-10`.

**Pasos:**

1. Crear una reserva propia con los datos indicados.
2. Registrar el `bookingId` devuelto.
3. Enviar `GET {{baseUrl}}/booking?checkin=2028-01-10`.
4. Comprobar si aparece el `bookingId` propio en la lista.

**Resultado esperado:**

- El código documentado para la consulta es `200 OK`.
- El `bookingId` propio aparece porque la fecha de entrada coincide exactamente con la fecha del filtro.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-023: Filtrar por `checkin` un día después de la entrada propia

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: comprueba el borde posterior para el filtro de entrada. |
| **Requerimientos** | RF-004 |
| **Historia y criterio** | HU-002 / CA-002.3 |
| **Técnica de diseño** | Análisis de valores límite (B+1) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Confirmar que no haya una reserva con `firstname=AnaCP023`; si existe, añadir una letra al final.

**Datos de prueba:** DB-02 con `firstname` = `AnaCP023` y `checkin` = `2028-01-10`. El filtro será `2028-01-11`.

**Pasos:**

1. Crear una reserva propia con los datos indicados.
2. Registrar el `bookingId` devuelto.
3. Enviar `GET {{baseUrl}}/booking?checkin=2028-01-11`.
4. Comprobar si aparece el `bookingId` propio en la lista.

**Resultado esperado:**

- El código documentado para la consulta es `200 OK`.
- El `bookingId` propio no aparece porque su fecha de entrada (`2028-01-10`) es anterior a la fecha del filtro (`2028-01-11`).

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-024: Filtrar por `checkin` con formato inválido

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Baja: explora el manejo de un formato de fecha no válido. |
| **Requerimientos** | RF-004 |
| **Historia y criterio** | HU-002 / sin criterio: formato de `checkin` inválido |
| **Técnica de diseño** | Partición de equivalencia (clase: formato de fecha inválido) |
| **Fuente del resultado esperado** | Por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes.

**Datos de prueba:** `checkin=10-01-2028`.

**Pasos:**

1. Enviar `GET {{baseUrl}}/booking?checkin=10-01-2028`.
2. Registrar el código HTTP, el cuerpo y si se devuelve una lista de identificadores.

**Resultado esperado:**

- La respuesta ante el formato inválido, el código HTTP y el cuerpo quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-025: Filtrar por `checkout` un día antes de la salida propia

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: comprueba el borde anterior para el filtro de salida. |
| **Requerimientos** | RF-004 |
| **Historia y criterio** | HU-002 / CA-002.6 |
| **Técnica de diseño** | Análisis de valores límite (B−1) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Confirmar que no haya una reserva con `firstname=AnaCP025`; si existe, añadir una letra al final.

**Datos de prueba:** DB-02 con `firstname` = `AnaCP025` y `checkout` = `2028-01-15`. El filtro será `2028-01-14`.

**Pasos:**

1. Crear una reserva propia con los datos indicados.
2. Registrar el `bookingId` devuelto.
3. Enviar `GET {{baseUrl}}/booking?checkout=2028-01-14`.
4. Comprobar si aparece el `bookingId` propio en la lista.

**Resultado esperado:**

- El código documentado para la consulta es `200 OK`.
- El `bookingId` propio no aparece porque la fecha de salida (`2028-01-15`) es posterior a la fecha del filtro (`2028-01-14`).

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-026: Filtrar por `checkout` en la fecha de salida propia

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: comprueba la inclusión de la fecha exacta en el filtro de salida. |
| **Requerimientos** | RF-004 |
| **Historia y criterio** | HU-002 / CA-002.6 |
| **Técnica de diseño** | Análisis de valores límite (B) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Confirmar que no haya una reserva con `firstname=AnaCP026`; si existe, añadir una letra al final.

**Datos de prueba:** DB-02 con `firstname` = `AnaCP026` y `checkout` = `2028-01-15`. El filtro será `2028-01-15`.

**Pasos:**

1. Crear una reserva propia con los datos indicados.
2. Registrar el `bookingId` devuelto.
3. Enviar `GET {{baseUrl}}/booking?checkout=2028-01-15`.
4. Comprobar si aparece el `bookingId` propio en la lista.

**Resultado esperado:**

- El código documentado para la consulta es `200 OK`.
- El `bookingId` propio aparece porque la fecha de salida coincide exactamente con la fecha del filtro.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-027: Filtrar por `checkout` un día después de la salida propia

| Campo | Valor |
|---|---|
| **Tipo** | Positivo |
| **Prioridad** | Media: comprueba el borde posterior para el filtro de salida. |
| **Requerimientos** | RF-004 |
| **Historia y criterio** | HU-002 / CA-002.6 |
| **Técnica de diseño** | Análisis de valores límite (B+1) |
| **Fuente del resultado esperado** | Documentación |

**Precondiciones:**

- Aplican las precondiciones comunes.
- Confirmar que no haya una reserva con `firstname=AnaCP027`; si existe, añadir una letra al final.

**Datos de prueba:** DB-02 con `firstname` = `AnaCP027` y `checkout` = `2028-01-15`. El filtro será `2028-01-16`.

**Pasos:**

1. Crear una reserva propia con los datos indicados.
2. Registrar el `bookingId` devuelto.
3. Enviar `GET {{baseUrl}}/booking?checkout=2028-01-16`.
4. Comprobar si aparece el `bookingId` propio en la lista.

**Resultado esperado:**

- El código documentado para la consulta es `200 OK`.
- El `bookingId` propio aparece porque su fecha de salida (`2028-01-15`) es anterior a la fecha del filtro (`2028-01-16`).

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente

---

### CP-MAN-028: Filtrar por `checkout` con formato inválido

| Campo | Valor |
|---|---|
| **Tipo** | Negativo |
| **Prioridad** | Baja: explora el manejo de un formato de fecha no válido. |
| **Requerimientos** | RF-004 |
| **Historia y criterio** | HU-002 / sin criterio: formato de `checkout` inválido, comportamiento por verificar |
| **Técnica de diseño** | Partición de equivalencia (clase: formato de fecha inválido) |
| **Fuente del resultado esperado** | Por verificar |

**Precondiciones:**

- Aplican las precondiciones comunes.

**Datos de prueba:** `checkout=15-01-2028`.

**Pasos:**

1. Enviar `GET {{baseUrl}}/booking?checkout=15-01-2028`.
2. Registrar el código HTTP, el cuerpo y si se devuelve una lista de identificadores.

**Resultado esperado:**

- La respuesta ante el formato inválido, el código HTTP y el cuerpo quedan por verificar.

**Resultado obtenido:** Pendiente (tarea 4.8)

**Estado:** Pendiente