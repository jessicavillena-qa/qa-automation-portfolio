# Plan de pruebas manuales de API

> **Sistema bajo prueba:** Restful-Booker  
> **Herramienta:** Postman  
> **Tipo de pruebas:** Funcionales manuales  
> **Estado:** Planificación

## Tabla de contenido

1. [Objetivo](#1-objetivo)
2. [Alcance](#2-alcance)
3. [Elementos a probar](#3-elementos-a-probar)
4. [Enfoque](#4-enfoque)
5. [Entorno y datos](#5-entorno-y-datos)
6. [Criterios de entrada](#6-criterios-de-entrada)
7. [Criterios de salida](#7-criterios-de-salida)
8. [Gestión de defectos](#8-gestión-de-defectos)
9. [Riesgos](#9-riesgos)
10. [Entregables y seguimiento](#10-entregables-y-seguimiento)

---

## 1. Objetivo

Definir el alcance, el enfoque, el entorno, los criterios y los riesgos para ejecutar pruebas funcionales manuales sobre Restful-Booker mediante Postman.

El plan guiará el diseño de los casos, las pruebas exploratorias, la ejecución y el registro de resultados y defectos con trazabilidad.

## 2. Alcance

Este plan concreta para las pruebas manuales el alcance definido en [`docs/00-alcance-y-arquitectura.md`](../../docs/00-alcance-y-arquitectura.md). Se probarán las ocho operaciones de Restful-Booker y los requerimientos RF-001 a RF-020.

### Incluye

- Pruebas funcionales positivas, negativas, de validación y de límites.
- Validación de métodos, rutas, parámetros, encabezados, autenticación, cuerpos y respuestas documentadas.
- Comprobación de expectativas identificadas como convenciones por verificar.
- Registro de observaciones cuando la documentación no determine el resultado esperado.
- Diseño, ejecución y trazabilidad de los casos manuales.

### No incluye

- Automatización con Newman o integración continua; se abordarán en la FASE 6 y posteriores.
- Pruebas de interfaz de usuario.
- Pruebas de rendimiento o seguridad.
- Acceso a la base de datos del servicio público.
- Uso de datos reales de personas o modificación intencional de reservas ajenas.

> **Nota:** La validación SQL del proyecto será una simulación local descrita por separado.

## 3. Elementos a probar

| Elemento | Operación | Requerimientos |
|---|---|---|
| Comprobación del estado | `GET /ping` | RF-001 |
| Lista de reservas y filtros | `GET /booking` | RF-002, RF-003, RF-004 |
| Consulta y representación de una reserva | `GET /booking/:id` | RF-005, RF-006, RF-015 |
| Autenticación | `POST /auth` | RF-007, RF-013 |
| Creación de una reserva | `POST /booking` | RF-008, RF-016, RF-020 |
| Actualización completa | `PUT /booking/:id` | RF-009, RF-012, RF-014, RF-017, RF-018 |
| Actualización parcial | `PATCH /booking/:id` | RF-010, RF-012, RF-014, RF-017, RF-018, RF-019 |
| Eliminación | `DELETE /booking/:id` | RF-011, RF-012, RF-014, RF-017 |

Los casos se vincularán además con las historias de usuario y los criterios de aceptación correspondientes en la matriz de trazabilidad.

## 4. Enfoque

Las pruebas serán **manuales**: cada solicitud se enviará desde Postman y se comparará la respuesta observada con el resultado esperado del caso.

### Tipos de prueba

- **Positivas:** entradas válidas para comprobar las respuestas exitosas documentadas.
- **Negativas:** condiciones como credenciales inválidas o identificadores inexistentes. Si la documentación no define el resultado, se clasificarán como **Por verificar**.
- **Validación:** campos requeridos, tipos de datos y formatos documentados.
- **Límites:** valores cercanos a límites definidos por una fuente aprobada. No se inventarán rangos para `totalprice` ni reglas de negocio ausentes.

### Técnicas de diseño

- **Partición de equivalencia:** agrupar entradas que deberían producir un comportamiento equivalente; por ejemplo, un valor numérico válido frente a texto en un campo numérico.
- **Análisis de valores límite:** aplicarlo cuando exista un límite definido y una expectativa justificable. Si no existe, la prueba se documentará como exploratoria o pendiente de una regla.
- **Pruebas exploratorias:** realizarlas en la tarea 4.7 para investigar diferencias entre documentación y comportamiento observado.

> En la FASE 6 podrán automatizarse los casos seleccionados, una vez definidos y ejecutados manualmente.

## 5. Entorno y datos

| Elemento | Configuración |
|---|---|
| Sistema bajo prueba | Servicio público Restful-Booker |
| Dirección base | `https://restful-booker.herokuapp.com` |
| Herramienta | Postman en macOS |
| Conectividad | Conexión a Internet |
| Datos de prueba | Valores ficticios creados para cada caso |
| Identificadores | Registrar el `bookingid` devuelto y usarlo en consultas posteriores |

### Reglas para los datos y las credenciales

- No depender de IDs preexistentes ni modificar reservas que no haya creado la ejecución.
- Usar datos ficticios, sin información real de personas.
- Mantener credenciales y tokens en variables locales de Postman.
- No incluir credenciales ni tokens en archivos versionados o evidencias públicas.
- Registrar la versión de Postman y el entorno utilizado durante cada ejecución.
- Conservar evidencia sanitizada con la solicitud, respuesta y resultado del caso.

El servicio es público y compartido; sus datos pueden cambiar. La diferencia observada entre la cantidad anunciada en Home y la respuesta de `GET /booking` se tratará como riesgo u observación, no como una condición estable del entorno.

Los tiempos de respuesta podrán registrarse como mediciones puntuales, pero no serán criterios de rendimiento porque no existe un umbral documentado.

## 6. Criterios de entrada

La ejecución puede comenzar cuando se cumplan estas condiciones:

- [ ] Los RF, las historias de usuario y la matriz de trazabilidad están revisados y fusionados en `main`.
- [ ] Los casos de la tarea 4.6 están escritos, identificados como `CP-MAN-NNN` y vinculados con RF, HU y CA.
- [ ] Cada caso tiene precondiciones, datos, pasos y resultado esperado verificable.
- [ ] Las expectativas no documentadas están marcadas como **Por verificar**.
- [ ] No se han inventado códigos HTTP ni respuestas esperadas.
- [ ] Postman está disponible y configurado con la dirección base.
- [ ] Las credenciales y los tokens están en variables locales, fuera de archivos versionados.
- [ ] `GET /ping` puede ejecutarse y su resultado inicial queda registrado.
- [ ] Los casos que modifican datos usan reservas creadas para la prueba.
- [ ] Las convenciones para registrar ejecución, evidencias y defectos están disponibles.

## 7. Criterios de salida

La ejecución se considera terminada cuando:

- [ ] Cada caso planificado tiene un estado: **Aprobado**, **Fallido**, **Bloqueado** o **No ejecutado**.
- [ ] Cada ejecución tiene fecha, entorno y evidencia suficiente para revisar el resultado.
- [ ] Toda diferencia entre lo esperado y lo observado está registrada como defecto, observación exploratoria o pendiente de aclaración.
- [ ] Los defectos identificados tienen ID, severidad, pasos para reproducir y evidencia disponible.
- [ ] La matriz de trazabilidad refleja los casos asociados y sus resultados.
- [ ] El informe resume cobertura, estado de ejecución, defectos y limitaciones.
- [ ] Los casos bloqueados o no ejecutados tienen sus motivos registrados.
- [ ] Ningún resultado se presenta como ejecutado si no se ejecutó.

Los defectos abiertos no impiden cerrar la ejecución si están registrados y comunicados.

## 8. Gestión de defectos

Los defectos se documentarán en `defects/` con identificadores `DEF-NNN`.

### Información del reporte

Cada reporte incluirá:

- Título descriptivo.
- Entorno y fecha de detección.
- RF, HU, CA y CP relacionados, cuando existan.
- Precondiciones y datos de prueba no sensibles.
- Pasos para reproducir.
- Resultado esperado y su fuente.
- Resultado observado.
- Evidencias sanitizadas.
- Severidad y estado de seguimiento.

### Estados de seguimiento

| Estado | Significado |
|---|---|
| **Nuevo** | El hallazgo acaba de registrarse y todavía no se ha repetido la prueba para confirmar su reproducibilidad. |
| **Reproducido** | Al repetir la prueba con las mismas condiciones, se obtuvo el mismo resultado inesperado. |
| **Documentado** | El hallazgo reproducido tiene descripción, pasos y evidencia suficientes. Como Restful-Booker es un servicio de terceros, el proyecto no controla su corrección; el seguimiento del hallazgo termina aquí. Este estado no significa que el proveedor lo haya corregido. |
| **Descartado** | La revisión determinó que el comportamiento observado es el esperado o está respaldado por la fuente aplicable. Se registra la razón y se cierra el seguimiento. |

Si la expectativa está marcada **Por verificar** y no existe una regla aprobada, se registrará primero como observación exploratoria. Se clasificará como defecto cuando exista una expectativa verificable que el comportamiento incumpla.

### Niveles de severidad

| Severidad | Criterio | Ejemplo |
|---|---|---|
| Alta | Impide una operación principal o compromete la integridad de los datos. | Una reserva creada con éxito no puede consultarse con el identificador devuelto. |
| Media | La operación funciona, pero devuelve un resultado funcional incorrecto. | Un filtro documentado devuelve identificadores que no corresponden al criterio enviado. |
| Baja | Problema menor que no impide la operación principal. | Un texto informativo es confuso, pero la respuesta y los datos son correctos. |

La severidad describe el impacto del defecto. La prioridad de corrección, si se utiliza, se gestiona por separado.

## 9. Riesgos

Las escalas siguientes son cualitativas y específicas de este plan; no representan mediciones estadísticas.

| Nivel | Probabilidad | Impacto |
|---|---|---|
| **Alta** | Se considera probable que ocurra con frecuencia bajo las condiciones descritas. | Podría afectar una operación principal, la seguridad o la integridad de los datos. |
| **Media** | Puede ocurrir ocasionalmente. | Podría afectar una función, pero su alcance es limitado o existe una alternativa. |
| **Baja** | Es improbable, aunque posible. | El efecto sería menor y no impediría las funciones principales. |

### Riesgos del proyecto

Estos riesgos pueden dificultar la planificación o ejecución de las pruebas.

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| El servicio compartido cambia o reinicia sus datos entre ejecuciones. | Alta | Medio | Crear datos propios por caso, registrar sus IDs y no depender de reservas preexistentes. |
| El servicio está temporalmente inaccesible o responde de forma inestable. | Media | Alto | Ejecutar `GET /ping` al inicio; registrar el bloqueo y reprogramar los casos afectados. |
| La documentación no define respuestas para entradas inválidas o IDs inexistentes. | Alta | Medio | Marcar esas expectativas como **Por verificar**, registrar la respuesta observada y no inventar códigos o cuerpos esperados. |
| La documentación contiene inconsistencias, como el ejemplo `PUT` en la operación `PATCH`. | Media | Medio | Usar el método declarado para la operación y documentar la discrepancia para la exploración. |
| Una solicitud modifica o elimina una reserva ajena en el servicio compartido. | Baja | Alto | Usar únicamente IDs creados para la prueba; confirmar el ID y el método antes de enviar `PUT`, `PATCH` o `DELETE`. |
| Un token o credencial aparece en un archivo o captura versionada. | Baja | Alto | Mantenerlos en variables locales, sanitizar evidencias y revisar los archivos antes de incorporarlos al repositorio. |
| Una diferencia de tiempo se interpreta como defecto de rendimiento sin existir umbral documentado. | Media | Bajo | Registrar los tiempos como observaciones puntuales; no declarar fallo de rendimiento sin un criterio aprobado. |

### Riesgos del producto

Estos riesgos representan posibles problemas de calidad de Restful-Booker. Son hipótesis para orientar las pruebas, no defectos ya observados.

| Riesgo | Probabilidad | Impacto | RF relacionados | Efecto en las pruebas |
|---|---|---|---|---|
| Las operaciones de modificación o eliminación aceptan solicitudes sin autenticación válida. | Media | Alto | RF-012, RF-014 | Los casos de autenticación de `PUT`, `PATCH` y `DELETE` tendrán **prioridad Alta** y se ejecutarán primero. |
| Una reserva creada no puede recuperarse con el identificador devuelto o sus campos no coinciden con los enviados. | Media | Alto | RF-008, RF-020 | Los casos de creación seguida de consulta tendrán **prioridad Alta** e incluirán comparación de los campos. |
| Los filtros de la lista devuelven IDs que no corresponden a los criterios enviados. | Media | Medio | RF-003, RF-004 | Se probará cada filtro de nombre y fecha con datos controlados; prioridad **Media**, salvo que la evaluación durante el diseño indique mayor impacto. |
| Una reserva eliminada continúa apareciendo o puede consultarse como si existiera. | Media | Alto | RF-011, RF-017 | Los casos de eliminación y consulta posterior tendrán **prioridad Alta** y usarán una reserva creada para la prueba. |
| Un `PATCH` borra campos omitidos o una actualización inválida altera datos de la reserva. | Media | Alto | RF-018, RF-019 | Los casos compararán los datos antes y después de actualizar; tendrán **prioridad Alta**. |

> **Nota sobre la estimación:** las probabilidades e impactos de esta sección son estimaciones iniciales, no resultados observados ni valores estadísticos. Se revisarán después de ejecutar las pruebas y obtener evidencia.

### Uso de los riesgos del producto para priorizar casos

En la tarea 4.6, cada caso se asociará con el riesgo de producto que ayuda a mitigar. Los casos que cubran riesgos de impacto alto como autenticación, integridad de reservas y eliminación recibirán prioridad alta y se ejecutarán primero. Los demás se priorizarán según el nivel de riesgo estimado y la cobertura restante.

Este enfoque aplica pruebas basadas en riesgos; la prioridad podrá ajustarse cuando haya nuevos resultados o información.

## 10. Entregables y seguimiento

### Entregables

- Este plan: `manual-testing/plan-de-pruebas.md`.
- Casos manuales: `manual-testing/casos-de-prueba/`, con IDs `CP-MAN-NNN`.
- Pruebas exploratorias: `manual-testing/pruebas-exploratorias/`.
- Registros y evidencias: `manual-testing/ejecucion/`.
- Reportes de defectos: `defects/`, con IDs `DEF-NNN`.
- Matriz de trazabilidad actualizada.
- Informe final: `manual-testing/informe-de-resultados.md`.

### Métricas

| Métrica | Cálculo |
|---|---|
| Ejecución | Casos ejecutados / casos planificados |
| Tasa de aprobación | Casos aprobados / casos ejecutados |
| Cobertura de requerimientos | RF con al menos un caso asociado / RF incluidos en el alcance |
| Defectos | Cantidad por severidad y estado |
| Pendientes | Casos bloqueados o no ejecutados, con sus motivos |

Estas métricas describen lo que se registre durante el trabajo. El plan no fija cifras de resultados ni afirma que las pruebas ya se hayan ejecutado.