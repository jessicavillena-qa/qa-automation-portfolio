# Historias de usuario

## Introducción

Estas historias de usuario son derivadas de la documentación oficial de Restful-Booker y de las observaciones realizadas durante la exploración del servicio. No fueron recibidas de un cliente.

Los roles por ejemplo, “cliente del hotel” o "administrador" son una interpretación para expresar quién podría necesitar cada operación; no son perfiles definidos por el proveedor del servicio. Los criterios describen resultados que se comprobarán mediante solicitudes manuales en Postman. Cuando la documentación no especifica un código HTTP, se indica que queda por verificar.

### HU-001: Crear una reserva

**Historia:** Como cliente del hotel, quiero crear una reserva con los datos documentados, para obtener su identificador y poder consultarla.

**Requerimientos relacionados:** RF-008, RF-016, RF-020

**Criterios de aceptación:**

- **CA-001.1 — Documentado:** Dado que envío los campos de una reserva, cuando solicito crearla, entonces la respuesta incluye el identificador y los datos de la reserva según el formato documentado.
- **CA-001.2 — Por verificar:** Dado que envío una solicitud de creación con un campo requerido ausente, cuando solicito crearla, entonces el sistema rechaza la solicitud y no crea la reserva. El comportamiento y el código HTTP quedan por verificar.
- **CA-001.3 — Por verificar:** Dado que creé una reserva y obtuve su identificador, cuando la consulto con ese identificador, entonces se espera que los datos obtenidos coincidan con los enviados. Esta comparación queda por verificar.

### HU-002: Consultar la lista de reservas

**Historia:** Como administrador del hotel, quiero consultar la lista de identificadores de reservas y aplicar los filtros documentados, para localizar reservas que cumplan mis criterios.

**Requerimientos relacionados:** RF-002, RF-003, RF-004

**Criterios de aceptación:**

- **CA-002.1 — Documentado:** Dado que envío una solicitud sin filtros, cuando consulto, entonces la respuesta contiene una lista de identificadores de reservas.
- **CA-002.2 — Documentado:** Dado que envío uno de los filtros por nombre documentados, cuando consulto con ese parámetro, entonces la respuesta corresponde al filtro enviado.
- **CA-002.3 — Documentado:** Dado que envío uno o más filtros por fecha documentados, cuando consulto con esos parámetros, entonces la respuesta corresponde a los filtros enviados.
- **CA-002.4 — Por verificar:** Dado que envío un filtro sin coincidencias, cuando consulto la lista, entonces el sistema no debe mostrar ningun dato. El resultado esperado queda por verificar.

### HU-003: Consultar una reserva

**Historia:** Como cliente del hotel y administrador, quiero consultar una reserva mediante su identificador, para revisar sus datos.

**Requerimientos relacionados:** RF-005, RF-006, RF-015

**Criterios de aceptación:**

- **CA-003.1 — Documentado:** Dado que tengo el identificador de una reserva existente, cuando envío entonces la respuesta contiene los datos de esa reserva.
- **CA-003.2 — Documentado:** Dado que consulto una reserva existente, cuando recibo la respuesta, entonces puedo identificar los campos documentados.
- **CA-003.3 — Por verificar:** Dado que consulto un identificador inexistente, cuando envío, entonces el sistema no debe mostrarme nada. El comportamiento esperado y el código HTTP quedan por verificar, la documentación no los especifica.

### HU-004: Obtener un token de autenticación

**Historia:** Como administrador del hotel, quiero obtener un token con credenciales válidas, para autenticarme en las operaciones protegidas.

**Requerimientos relacionados:** RF-007, RF-013

**Criterios de aceptación:**

- **CA-004.1 — Documentado:** Dado que envío credenciales válidas, cuando solicito autenticación, entonces la respuesta contiene un token conforme al formato documentado.
- **CA-004.2 — Documentado:** Dado que obtuve un token válido, cuando lo envío según el mecanismo documentado en una operación protegida, entonces la solicitud se procesa de acuerdo con esa operación.
- **CA-004.3 — Por verificar:** Dado que envío credenciales inválidas, cuando solicito autenticación, entonces registro la respuesta observada. El comportamiento esperado y el código HTTP quedan por verificar, la documentación no los especifica.

### HU-005: Actualizar una reserva completa

**Historia:** Como administrador del hotel, quiero reemplazar los datos de una reserva existente, para actualizar su información.

**Requerimientos relacionados:** RF-009, RF-012, RF-014, RF-017, RF-018

**Criterios de aceptación:**

- **CA-005.1 — Documentado:** Dada una reserva existente, autenticación válida y un cuerpo con los datos requeridos, cuando envío, entonces la respuesta contiene los datos actualizados de la reserva.
- **CA-005.2 — Documentado:** Dada una solicitud sin autenticación válida, cuando intento actualizar la reserva, entonces el sistema rechaza y no actualiza la reserva. El código HTTP esperado queda por verificar, la documentación no lo especifica.
- **CA-005.3 — Por verificar:** Dado que uso un identificador inexistente, cuando intento actualizar la reserva, entonces el sistema lo rechaza. El comportamiento esperado y el código HTTP quedan por verificar.
- **CA-005.4 — Por verificar:** Dado que envío datos inválidos o requeridos ausentes, cuando intento actualizar la reserva, entonces compruebo si la solicitud se rechaza y si la reserva queda sin cambios. El comportamiento y el código HTTP quedan por verificar.

### HU-006: Actualizar una reserva parcialmente

**Historia:** Como administrador del hotel, quiero modificar uno o varios campos de una reserva, para tener la información actualizada.

**Requerimientos relacionados:** RF-010, RF-012, RF-014, RF-017, RF-018, RF-019

**Criterios de aceptación:**

- **CA-006.1 — Documentado:** Dada una reserva existente, autenticación válida y un cuerpo parcial, cuando envío, entonces la respuesta contiene la reserva actualizada.
- **CA-006.2 — Documentado:** Dada una solicitud sin autenticación válida, cuando intento actualizar parcialmente la reserva, entonces el sistema rechaza la solicitud. El código HTTP esperado queda por verificar si la documentación no lo especifica.
- **CA-006.3 — Por verificar:** Dado que envío solo algunos campos, cuando consulto la reserva, entonces compruebo si los campos omitidos conservan sus valores anteriores.
- **CA-006.4 — Por verificar:** Dado que envío un valor inválido, cuando intento actualizar parcialmente la reserva, entonces compruebo si la solicitud se rechaza y si no aplica cambios parciales. El comportamiento y el código HTTP quedan por verificar.
- **CA-006.5 — Por verificar:** Dado que uso un identificador inexistente, cuando intento actualizar parcialmente la reserva, entonces registro la respuesta observada. El comportamiento esperado y el código HTTP quedan por verificar.

### HU-007: Eliminar una reserva

**Historia:** Como cliente del hotel, quiero eliminar una reserva mediante su identificador, para retirar una reserva existente.

**Requerimientos relacionados:** RF-011, RF-012, RF-014, RF-017

**Criterios de aceptación:**

- **CA-007.1 — Documentado:** Dada una reserva existente y autenticación válida, cuando envío , entonces el sistema procesa la solicitud de eliminación según la operación documentada. El código HTTP queda por verificar, la documentación no lo especifica.
- **CA-007.2 — Documentado:** Dada una solicitud sin autenticación válida, cuando intento eliminar la reserva, entonces el sistema aplica el requisito de autenticación documentado. El código HTTP esperado queda por verificar, la documentación no lo especifica.
- **CA-007.3 — Por verificar:** Dado que elimino una reserva, cuando luego consulto su identificador, entonces compruebo si la reserva dejó de estar disponible.
- **CA-007.4 — Por verificar:** Dado que intento eliminar un identificador inexistente, cuando envío la solicitud, entonces registro la respuesta observada. El comportamiento esperado y el código HTTP quedan por verificar.

### HU-008: Comprobar el estado del servicio

**Historia:** Como administrador del hotel, quiero enviar una solicitud de comprobación de estado, para saber si el servicio responde.

**Requerimientos relacionados:** RF-001

**Criterios de aceptación:**

- **CA-008.1 — Documentado:** Dado que tengo acceso a la dirección base del servicio, cuando envío `GET /ping`, entonces recibo la respuesta de la operación de comprobación de estado.
- **CA-008.2 — Por verificar:** Dado que envío `GET /ping`, cuando registro el resultado en Postman, entonces anoto el código HTTP, el tiempo y el cuerpo observados. El código esperado queda por verificar si la documentación no lo especifica.