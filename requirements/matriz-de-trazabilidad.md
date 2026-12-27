# Matriz de trazabilidad

Esta matriz relaciona cada requerimiento funcional con las historias y los criterios de aceptación que lo cubren. Se actualizará cuando se creen los casos de prueba y se registren los resultados y defectos durante la ejecución.

| RF | Resumen | Fuente | HU | CA | CP | Resultado | Defectos |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RF-001 | Comprobar el estado del servicio | Documentación | HU-008 | CA-008.1, CA-008.2 | CP-MAN-012 | Pendiente (4.8) | Pendiente (4.8) |
| RF-002 | Consultar la lista de identificadores de reservas | Documentación | HU-002 | CA-002.1 | CP-MAN-017 | Pendiente (4.8) | Pendiente (4.8) |
| RF-003 | Filtrar reservas por nombre | Documentación | HU-002 | CA-002.2 | CP-MAN-018, CP-MAN-019, CP-MAN-020 | Pendiente (4.8) | Pendiente (4.8) |
| RF-004 | Filtrar reservas por fechas | Documentación | HU-002 | CA-002.3, CA-002.4, CA-002.6 | CP-MAN-021, CP-MAN-022, CP-MAN-023, CP-MAN-024, CP-MAN-025, CP-MAN-026, CP-MAN-027, CP-MAN-028 | Pendiente (4.8) | Pendiente (4.8) |
| RF-005 | Consultar una reserva por identificador y obtener sus campos documentados | Documentación | HU-003 | CA-003.1, CA-003.2 | CP-MAN-013 | Pendiente (4.8) | Pendiente (4.8) |
| RF-006 | Solicitar la representación de una reserva en JSON o XML | Documentación | HU-003 | CA-003.2, CA-003.4 | CP-MAN-014, CP-MAN-015 | Pendiente (4.8) | Pendiente (4.8) |
| RF-007 | Obtener un token de autenticación | Documentación | HU-004 | CA-004.1 | CP-MAN-007 | Pendiente (4.8) | Pendiente (4.8) |
| RF-008 | Crear una reserva | Documentación | HU-001 | CA-001.1 | CP-MAN-001, CP-MAN-003, CP-MAN-004, CP-MAN-005 | Pendiente (4.8) | Pendiente (4.8) |
| RF-009 | Actualizar una reserva completa | Documentación | HU-005 | CA-005.1 | CP-MAN-029 | Pendiente (4.8) | Pendiente (4.8) |
| RF-010 | Actualizar parcialmente una reserva | Documentación | HU-006 | CA-006.1 | Pendiente (4.6) | Pendiente (4.8) | Pendiente (4.8) |
| RF-011 | Eliminar una reserva | Documentación | HU-007 | CA-007.1, CA-007.3 | Pendiente (4.6) | Pendiente (4.8) | Pendiente (4.8) |
| RF-012 | Requerir autenticación para PUT, PATCH y DELETE | Documentación | HU-004, HU-005, HU-006, HU-007 | CA-004.2, CA-005.2, CA-006.2, CA-007.2 | CP-MAN-010, CP-MAN-011, CP-MAN-033, CP-MAN-034, Pendiente (4.6) | Pendiente (4.8) | Pendiente (4.8) |
| RF-013 | Comprobar el comportamiento ante credenciales inválidas | Convención; por verificar | HU-004 | CA-004.3, CA-004.4 | CP-MAN-008, CP-MAN-009 | Pendiente (4.8) | Pendiente (4.8) |
| RF-014 | Usar el mecanismo de autenticación documentado | Documentación | HU-005, HU-006, HU-007 | CA-005.1, CA-006.1, CA-007.1 | CP-MAN-029, Pendiente (4.6) | Pendiente (4.8) | Pendiente (4.8) |
| RF-015 | Comprobar la consulta con un identificador inexistente | Convención; por verificar | HU-003 | CA-003.3 | CP-MAN-016 | Pendiente (4.8) | Pendiente (4.8) |
| RF-016 | Rechazar la creación con datos requeridos ausentes o inválidos | Convención; por verificar | HU-001 | CA-001.2, CA-001.4 | CP-MAN-002, CP-MAN-004, CP-MAN-005, CP-MAN-006 | Pendiente (4.8) | Pendiente (4.8) |
| RF-017 | Comprobar actualización o eliminación con un identificador inexistente | Convención; por verificar | HU-005, HU-006, HU-007 | CA-005.3, CA-006.5, CA-007.4 | CP-MAN-030, Pendiente (4.6) | Pendiente (4.8) | Pendiente (4.8) |
| RF-018 | Comprobar el rechazo de actualizaciones con datos inválidos | Convención; por verificar | HU-005, HU-006 | CA-005.4, CA-005.5, CA-006.4 | CP-MAN-031, CP-MAN-032, Pendiente (4.6) | Pendiente (4.8) | Pendiente (4.8) |
| RF-019 | Comprobar si PATCH conserva los campos omitidos | Convención; por verificar | HU-006 | CA-006.3 | Pendiente (4.6) | Pendiente (4.8) | Pendiente (4.8) |
| RF-020 | Crear una reserva y comprobar que luego puede consultarse con sus datos | Convención; por verificar | HU-001 | CA-001.3 | CP-MAN-003 | Pendiente (4.8) | Pendiente (4.8) |

## Cobertura

- **Requerimientos con historias y criterios asociados:** 20 de 20.
- **Requerimientos sin criterios asociados:** ninguno, según la relación propuesta.