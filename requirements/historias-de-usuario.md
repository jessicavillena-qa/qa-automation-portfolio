# Historias de usuario

## Introducción

Estas historias de usuario son derivadas de la documentación oficial de Restful-Booker y de las observaciones realizadas durante la exploración del servicio. No fueron recibidas de un cliente.

Los roles por ejemplo, “cliente del hotel” o "administrador" son una interpretación para expresar quién podría necesitar cada operación; no son perfiles definidos por el proveedor del servicio. Los criterios describen resultados que se comprobarán mediante solicitudes manuales en Postman. Cuando la documentación no especifica un código HTTP, se indica que queda por verificar.

### HU-001: Crear una reserva

**Historia:** Como cliente del hotel, quiero crear una reserva con los datos documentados, para obtener su identificador y poder consultarla.

**Requerimientos relacionados:** RF-008, RF-016, RF-020

**Criterios de aceptación:**

- **CA-001.1 — Documentado:** Dado que envío una solicitud con todos los campos documentados de una reserva y valores válidos, cuando solicito crearla, entonces el sistema devuelve un identificador  y  contiene los datos enviados.
- **CA-001.2 — Por verificar:** Dado que envió una solicitud cuando tengo un dato inválido 
(ausencia del apellido requerido), entonces el sistema rechaza la solicitud.
- **CA-001.3 — Por verificar:** Dado que creé una reserva y obtuve su identificador, cuando solicito consultarla, entonces comparo los campos devueltos con los que envié. La coincidencia entre ambas respuestas queda por verificar.
- **CA-001.4 — Por verificar:** Dado que envío una reserva con un dato de tipo incorrecto (por ejemplo, `totalprice` como texto no numérico), cuando solicito crearla, entonces el sistema rechaza la solicitud y no crea la reserva. El código HTTP queda por verificar.

### HU-002: Consultar la lista de reservas

**Historia:** Como administrador del hotel, quiero consultar la lista de identificadores de reservas y aplicar los filtros documentados, para localizar reservas que cumplan mis criterios.

**Requerimientos relacionados:** RF-002, RF-003, RF-004

**Criterios de aceptación:**

- **CA-002.1 — Documentado:** Dado que existe una reserva y envío autenticación válida, cuando consulto la lista de reservas sin ningún filtro, entonces el sistema devuelve una lista de objetos que contienen todos los campos completos de la lista.
- **CA-002.2 — Documentado:** Dado que existe una reserva y  envío autenticación válida, cuando consulto la lista de reserva con el filtro (por ejemplo de nombre) con un valor que corresponde a una reserva, entonces el sistema devuelve las reservas que contienen los datos del filtro enviado.
- **CA-002.3 — Documentado:** Dado que existe una reserva y envío autenticación válida, cuando consulto la lista de reserva y envío con el valor de fecha (en formato CCYY-MM-DD), entonces el sistema devuelve las reservas que cumplen la condición de fecha de entrada descrita por la documentación.
- **CA-002.4 — Por verificar:** Dado que existe una reserva y envío autenticación válida, cuando consulto la lista de reserva con un filtro para el que no hay coincidencias, entonces el sistema no muestra ninguna reserva. La documentación no especifica la representación de una lista sin coincidencias.
- **CA-002.5 — Documentado:** Dado que existe una reserva y envío autenticación válida, cuando consulto la lista de reservas y envío el filtro (por ejemplo, apellido) con un valor que corresponde a una reserva, entonces el sistema devuelve las reservas que corresponden al filtro enviado.
- **CA-002.6 — Documentado:** Dado que existe una reserva y envío autenticación válida,, cuando consulto la lista con el filtro `checkout` en formato `CCYY-MM-DD`, entonces el sistema devuelve las reservas cuya fecha de salida es mayor o igual a la fecha indicada en el filtro.

### HU-003: Consultar una reserva

**Historia:** Como cliente del hotel y administrador, quiero consultar una reserva mediante su identificador, para revisar sus datos.

**Requerimientos relacionados:** RF-005, RF-006, RF-015

**Criterios de aceptación:**

- **CA-003.1 — Documentado:** Dado que tengo el identificador de una reserva existente y envío autenticación válida, cuando consulto el identificador, entonces el sistema devuelve la reserva.
- **CA-003.2 — Documentado:** Dado que tengo el identificador de una reserva existente y envío autenticación válida, cuando consulto el identificador, entonces el sistema devuelve la reserva con sus datos.
- **CA-003.3 — Por verificar:** Dado que tengo el identificador que no corresponde a una reserva existente y envío autenticación válida, cuando solicitó consultar la reserva, entonces el sistema informa que el recurso no existe. La documentación consultada no especifica una respuesta de error para este caso.

### HU-004: Obtener un token de autenticación

**Historia:** Como administrador del hotel, quiero obtener un token con credenciales válidas, para autenticarme en las operaciones protegidas.

**Requerimientos relacionados:** RF-007, RF-012, RF-013

**Criterios de aceptación:**

- **CA-004.1 — Documentado:** Dado que envío credenciales válidas, descritas por la documentación, cuando solicito autenticación, entonces el sistema devuelve un identificador de autenticación.
- **CA-004.2 — Documentado:** Dado que tengo autenticación válida descrita, cuando envío una solicitud en una operación protegida, entonces el sistema permite que la solicitud se procese de acuerdo con la operación.
- **CA-004.3 — Por verificar:** Dado que envío credenciales inválidas, cuando solicito autenticación con un nombre de usuario incorrecto y mantengo los demás datos de la solicitud válidos, entonces el sistema rechaza la solicitud de registro de autenticación. La respuesta para credenciales inválidas no está especificada en la documentación consultada.
- **CA-004.4 — Por verificar:** Dado que envío credenciales inválidas, cuando solicito autenticación con un nombre de usuario válido y mantengo los demás datos de la solicitud válidos, entonces el sistema rechaza la solicitud de registro de autenticación. La respuesta para credenciales inválidas no está especificada en la documentación consultada.

### HU-005: Actualizar una reserva completa

**Historia:** Como administrador del hotel, quiero reemplazar los datos de una reserva existente, para actualizar su información.

**Requerimientos relacionados:** RF-009, RF-012, RF-014, RF-017, RF-018

**Criterios de aceptación:**

- **CA-005.1 — Documentado:** Dado que existe una reserva y envío una autenticación válida, cuando solicito actualizarla con una actualización completa (PUT) que incluye todos los campos, entonces el sistema devuelve la reserva con los datos que envié.
- **CA-005.2 — Por verificar:** Dado que existe una reserva y no envío autenticación válida, cuando solicito actualizarla, entonces el sistema rechaza la solicitud y la reserva conserva sus datos. El código HTTP queda por verificar.
- **CA-005.3 — Por verificar:** Dado que envío autenticación válida y un identificador que no corresponde a ninguna reserva, cuando solicito actualizar esa reserva, entonces el sistema informa que el recurso no existe, no crea una reserva nueva y no modifica ninguna otra. El código HTTP queda por verificar.
- **CA-005.4 — Por verificar:** Dado que existe una reserva y envío autenticación válida, cuando envío una actualización con un dato inválido (por ejemplo, un precio escrito con letras), entonces el sistema rechaza la solicitud y la reserva conserva sus datos anteriores. El código HTTP queda por verificar.
- **CA-005.5 — Por verificar:** (nuevo, resultado de dividir el 5.4): Dado que existe una reserva y envío autenticación válida, cuando envío una actualización sin un campo requerido (por ejemplo, sin el apellido), entonces el sistema rechaza la solicitud y la reserva conserva sus datos anteriores. El código HTTP queda por verificar.

### HU-006: Actualizar una reserva parcialmente

**Historia:** Como administrador del hotel, quiero modificar uno o varios campos de una reserva, para tener la información actualizada.

**Requerimientos relacionados:** RF-010, RF-012, RF-014, RF-017, RF-018, RF-019

**Criterios de aceptación:**

- **CA-006.1 — Documentado:** Dado que existe una reserva y envío autenticación válida, cuando envío un identificador válido de una reserva con un cuerpo parcial que incluye un campo documentado, entonces el sistema devuelve la reserva con los datos enviados.
- **CA-006.2 — Por verificar:** Dado que existe una reserva y envío autenticación inválida, cuando solicitó actualizarla, entonces el sistema rechaza la solicitud y conserva los datos. El código HTTP queda por verificar.
- **CA-006.3 — Por verificar:** Dado que existe una reserva y envío autenticación válida, cuando envío una actualización que modifica un campo (por ejemplo,apellido) de la reserva, entonces el sistema actualiza el campo (apellido) devolviendo su valor actualizado. La conservación del campo omitido queda por verificar. 
- **CA-006.4 — Por verificar:** Dado que existe una reserva y envío autenticación válida, cuando envío un identificador válido de una reserva con un campo inválido (por ejemplo, precio total), entonces el sistema rechaza la solicitud y la reserva conserva sus datos anteriores. El código HTTP queda por verificar.
- **CA-006.5 — Por verificar:** Dado una autenticación válida y existe una reserva, cuando envío un identificador no válido de una reserva que modifica un campo (por ejemplo, nombre), entonces el sistema informa que el recurso no existe, no modifique ninguna reserva y no crea ninguna otra; el resultado y el código HTTP quedan por verificar.

### HU-007: Eliminar una reserva

**Historia:** Como cliente del hotel, quiero eliminar una reserva mediante su identificador, para retirar una reserva existente.

**Requerimientos relacionados:** RF-011, RF-012, RF-014, RF-017

**Criterios de aceptación:**

- **CA-007.1 — Documentado:** Dado que existe una reserva y envío autenticación válida, cuando envío un identificador válido de una reserva, entonces el sistema elimina la reserva y devuelve un mensaje de éxito.
- **CA-007.2 — Por verificar:** Dado que existe una reserva y envío autenticación inválida, cuando envío un identificador válido de una reserva, entonces el sistema rechaza la solicitud y la reserva conserva sus datos. 
- **CA-007.3 — Por verificar:** Dado que existe una reserva eliminada y envió una autenticación válida, cuando consultó la reserva con su identificador, entonces el sistema informa que la reserva ya no existe; el código y el cuerpo quedan por verificar.
- **CA-007.4 — Por verificar:** Dado que existe una reserva y envío autenticación válida, cuando envío un identificador que no corresponde a ninguna reserva, entonces el sistema informa que el recurso no existe y no elimina otras reservas; el resultado y el código HTTP quedan por verificar.

### HU-008: Comprobar el estado del servicio

**Historia:** Como administrador del hotel, quiero enviar una solicitud de comprobación de estado, para saber si el servicio responde.

**Requerimientos relacionados:** RF-001

**Criterios de aceptación:**

- **CA-008.1 — Documentado:** Dado que el servicio está disponible, cuando envío `GET /ping`, entonces el sistema devuelve `201 Created`.
- **CA-008.2 — Por verificar:** Dado que envío `GET /ping`, cuando registro el resultado en Postman, entonces anoto el código HTTP, el tiempo y el cuerpo observados. El código esperado queda por verificar si la documentación no lo especifica.