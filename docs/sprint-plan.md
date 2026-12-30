# SCR-04 — Hoja de ruta provisional de sprints FCE–UMSS

**Estado: aprobada como hoja de ruta provisional.** El escenario probable de **299 horas de desarrollo** se distribuye en **19 sprints previstos**, con **57 horas de gestión Scrum** y **24 horas de capacidad de desarrollo sin asignar**. Solo el **Sprint 01** tiene planificación inicial detallada. Los Sprints 02–19 son previsiones ajustables, no compromisos ni fechas garantizadas.

Se conservan los **21 PB, 19 historias, 11 tareas técnicas y 45 Must** del MVP V1.0. Las asignaciones se basan en el [Product Backlog](product-backlog.md), las [historias y criterios](user-stories.md), la [estimación aprobada](estimation-plan.md) y el [cierre de arquitectura](architecture-review.md). Las demostraciones, verificaciones y cierres que se describen son previstos; el plan no registra trabajo ejecutado.

## Capacidad y reglas de planificación

Escenario de una persona desarrolladora asistida por IA, sprints de dos semanas y disponibilidad de 10 horas por semana.

| Concepto | Por sprint | Total previsto (19 sprints) |
|---|---:|---:|
| Disponibilidad: 10 h/semana × 2 semanas | 20 h | 380 h |
| Planificación, seguimiento, revisión y retrospectiva | 3 h | 57 h |
| Capacidad de desarrollo | 17 h | 323 h |
| Desarrollo asignado | Hasta 17 h | 299 h |
| Capacidad de desarrollo sin asignar | Variable | 24 h |

Las 299 h son horas efectivas estimadas de desarrollo. La gestión Scrum se contabiliza por separado y las esperas externas pueden ampliar el calendario. La capacidad sin asignar se reserva para variaciones del trabajo aprobado, no para ampliar el MVP.

**Hitos probables:** entorno reproducible al cierre previsto del **Sprint 02**, con **33 h de desarrollo acumuladas**; primer recorrido editorial integrado al cierre previsto del **Sprint 08**, con **129 h acumuladas**. Ambos quedan sujetos a comprobar sus criterios de aceptación.

**Trazabilidad y cierre:** repartir esfuerzo entre sprints no cambia ningún identificador PB, US o TT. Los avances parciales son demostrables, pero **no equivalen a elementos del Product Backlog terminados**. Un PB se cierra solo cuando sus criterios y pruebas aplicables tienen evidencia; las integraciones posteriores aún pendientes se registran en la trazabilidad de los RF. Si un prerrequisito y su dependiente comparten sprint, se cierra el primero antes de ejecutar el trabajo que depende de él. Cada elemento funcional conserva sus pruebas; PB-10 y PB-20 las consolidan sin sustituirlas ni duplicar su estimación.

## Sprint 01 — Arrancar la base técnica del portal

**Objetivo:** comprobar que web y API arrancan desde el monorepo y que la API alcanza MySQL y S3 en el entorno local, sin exponer credenciales ni añadir operaciones de negocio.

**Alcance y orden:** priorizar PB-01 / TT-001 (**13 h estimadas**) hasta completar sus verificaciones. La primera parte de PB-02 / TT-002 (**hasta 4 de 7 h**) solo se inicia si PB-01 está completado con evidencia y queda capacidad real dentro de las **17 h de desarrollo**. Si PB-01 consume el margen o falta evidencia, trasladar PB-02 al siguiente sprint y revisar esa previsión. Esto no cambia las 299 h de referencia ni implica que PB-02 se haya completado.

**Dependencias:** ARQ-08 y ARQ-09 aprobadas; disponibilidad de Windows con WSL 2 y de un entorno Linux para las verificaciones previstas. No se incorpora ninguna historia funcional.

| Orden | Actividad de desarrollo | PB / tarea | Horas | Evidencia prevista |
|---|---|---|---:|---|
| 1 | Comprobar Docker y Compose en Windows mediante WSL 2 y en Linux; evaluar Python 3.13 como candidato y la combinación Node.js/Next.js con los bloqueos del proyecto. | PB-01 / TT-001 | 2 | Matriz inicial de versiones y compatibilidad, con plataforma e incompatibilidades observadas. |
| 2 | Preparar la estructura inicial de `apps/api` y `apps/web`: paquete FastAPI instalable bajo `src/` y estructura mínima de Next.js para comprobar arranque y compilación. Sin pantallas adicionales ni operaciones nuevas de API. | PB-01 / TT-001 | 3 | La API arranca desde el paquete instalado y la aplicación web compila. |
| 3 | Preparar los Dockerfiles y contextos independientes, exclusiones de archivos locales y secretos, `compose.yaml`, red interna y entrada de mismo origen. | PB-01 / TT-001 | 4 | Web y API se alcanzan por la entrada prevista; MySQL y S3 no se exponen como rutas públicas. |
| 4 | Preparar plantillas sin secretos y configuración sintética; comprobar recursos separados de desarrollo y pruebas. | PB-01 / TT-001 | 2 | Las plantillas no contienen credenciales reales y pruebas no comparte recursos con desarrollo. |
| 5 | Ejecutar las comprobaciones locales de arranque, conectividad, reinicio y configuración incompleta; corregir fallos y registrar el entorno exacto de cada comprobación. | PB-01 / TT-001 | 2 | Resultado por entorno y limitaciones explícitas; sin evidencia no se da por verificada una plataforma. |
| 6 | Si PB-01 se completó y queda capacidad, preparar Alembic como tarea separada, conectarlo al paquete instalado y comprobar su ejecución contra una base MySQL limpia, sin adelantar las 19 tablas. | PB-02 / TT-002 | 4 | Ejecución inicial de la tarea aparte de web/API. La carga sintética repetible y la verificación restante quedan pendientes. |
| | **Total previsto de desarrollo** | | **17** | La actividad 6 es condicional. |

Las **3 h de gestión** se reservan para planificación (**1 h**), seguimiento (**0,5 h**), revisión y demostración (**1 h**) y retrospectiva (**0,5 h**).

### Evidencia por entorno

| Entorno | Qué se prevé verificar | Cuándo |
|---|---|---|
| **Windows nativo** | Instalaciones limpias y bloqueos portables de Python y Node.js y compilación web en el host según ARQ-08. | Sprint 01, PB-01. Una ejecución en WSL 2 no acredita compatibilidad nativa. |
| **Windows con WSL 2** | Arranque local con Compose en Windows mediante WSL 2, orígenes y conectividad desde el puesto de desarrollo. | Sprint 01, PB-01. Registrar el host y el entorno desde el que se ejecutó Compose. |
| **Contenedores Linux y host Linux de desarrollo** | Dentro de los contenedores: compilación o instalación, arranque y conexiones de los servicios. En host Linux: repetir el flujo de Compose y conservar evidencia propia. | Sprint 01, PB-01. Un contenedor Linux ejecutado en WSL 2 no demuestra el flujo en un host Linux independiente. |
| **Linux de integración continua** | Ejecución automatizada en el runner: instalación limpia de la rueda, compilación, controles y conexión a dependencias de prueba. Verificar por separado las protecciones de GitHub. | Sprint 02, PB-03. El resultado del runner no sustituye los resultados locales de Windows o Linux. |

Registrar para cada comprobación el entorno, versiones, comando o prueba y resultado. Un entorno no disponible o una prueba no ejecutada se marca como **pendiente**, con su limitación; no se usa como evidencia de cierre.

**Entregable verificable:** base local reproducible conforme a TT-001. Si se realiza la actividad condicional, se añade evidencia de la ejecución inicial de la tarea de migración; PB-02 sigue abierto. Si falta evidencia de compatibilidad, PB-01 también sigue abierto.

**Demostración prevista:** arrancar desde una copia limpia con configuración sintética, mostrar web y API por el origen previsto, comprobar conexiones internas y mostrar un fallo de configuración que no revele secretos. Si se ejecutó la actividad 6, demostrar también la tarea de migración separada.

**Riesgos principales:** bloqueos incompatibles, diferencias de red y permisos entre Windows y Linux, y falta de acceso a un entorno de verificación. Ante un bloqueo, mantener la prioridad de PB-01 y trasladar PB-02 antes de recortar verificaciones o exceder capacidad.

## Sprints 02–08 — Previsión de entorno completo y primer recorrido

| Sprint · objetivo | PB, historias/tareas y esfuerzo | Dependencias | Entregable verificable | Demostración prevista | Riesgos principales |
|---|---|---|---|---|---|
| **02 · Cerrar entorno, CI y guía** | PB-02/TT-002 **3 h**; PB-03/TT-003 **9 h**; PB-04/TT-004 **4 h**. **16 h**. | PB-01; cerrar PB-02 antes de PB-03 y verificar la guía al final. Las 3 h de PB-02 presuponen el avance condicional del Sprint 01; si no se realiza, replanificar la carga. | Carga sintética repetible, CI inicial, protecciones de GitHub verificadas o limitaciones documentadas, y guía comprobada. **Hito: 33 h acumuladas.** | Repetir el arranque con la guía y mostrar por separado un control de CI fallido y el bloqueo de integración, si está disponible. | Permisos o plan de GitHub, diferencias de ejecución entre plataformas. |
| **03 · Establecer auditoría y base de identidad** | PB-05/TT-005 **7 h**; PB-06/US-001, base de cuenta y sesión **10 h**. **17 h**. | PB-02; cerrar el mecanismo AU-01 antes de integrar acciones de identidad que lo requieran. | Auditoría con reversión comprobada; persistencia de cuenta y sesión y aprovisionamiento de prueba. PB-06 sigue abierto. | Mostrar una operación auditada y la reversión ante fallo de AU-01; comprobar el aprovisionamiento sin revelar secretos. | Límites transaccionales, credenciales de prueba y configuración inicial de sesión. |
| **04 · Completar acceso e iniciar catálogos** | PB-06/US-001 y US-002 **11 h**; PB-07/US-003, alta y consulta iniciales **6 h**. **17 h**. | PB-02 y PB-05; cerrar PB-06 antes de verificar operaciones protegidas de catálogo. | Inicio y cierre de sesión integrados con sus pruebas; primeras operaciones de catálogo. PB-07 sigue abierto. | Entrar y salir del panel, rechazar la sesión anterior y mostrar un alta de catálogo autorizada. | Cookies, CSRF, expiración y límites; diferencias entre navegador y pruebas de API. |
| **05 · Cerrar catálogos y guardar el primer borrador** | PB-07/US-003 y US-004 **7 h**; PB-08/US-005 **10 h**. **17 h**. | PB-02 y PB-05–06; cerrar PB-07 antes de validar los selectores editoriales. | Cuatro catálogos administrables y creación privada de borrador desde A3. PB-08 sigue abierto. | Desactivar una opción, comprobar que no se puede asignar de nuevo y guardar un borrador sin publicarlo. | Referencias inactivas, permisos de asignación de responsable y validaciones del formulario. |
| **06 · Completar edición, clasificación y fuentes** | PB-08/US-006 y US-007 **16 h**. **16 h**. | PB-05–07 y avance de PB-08. | Retoma y edición del borrador con ETag, clasificación y fuentes textuales o localizadores. Fuentes documentales quedan en PB-15. | Guardar clasificación y fuente, y reproducir un conflicto en el que la segunda edición no sobrescribe la primera. | Concurrencia, cardinalidades por alcance y recuperación de cambios en el editor. |
| **07 · Integrar publicación inmediata y detalle** | PB-09/US-008 y US-009 **16 h**. **16 h**. | PB-08. | Flujo privado → publicado → detalle anónimo con validación del agregado, enlace estable y proyección sanitizada. PB-09 sigue abierto hasta completar regresiones. | Publicar un borrador válido y abrir su detalle sin cuenta; mostrar que un borrador incompleto no se vuelve público. | Sanitización, combinación de permisos y ETag, manejo de fechas. |
| **08 · Verificar vigencia y cerrar el primer recorrido** | PB-09/US-009 y regresiones de US-008 **4 h**; PB-10/TT-006 **9 h**. **13 h**. | PB-08 y avance de PB-09; PB-03 y PB-05–09 para cerrar PB-10. | Regresión integrada en CI, incluido estado efectivo sin disparador y rechazo de edición ordinaria tras vencer. **Hito: 129 h acumuladas.** | Iniciar sesión → guardar borrador → publicar → abrir el detalle; con reloj controlado, mostrar que al vencer se conserva el detalle histórico y se rechaza la edición. | Estabilidad E2E y casos límite en la fecha de vencimiento. |

## Sprints 09–19 — Previsión para completar y demostrar el MVP

| Sprint · objetivo | PB, historias/tareas y esfuerzo | Dependencias | Entregable verificable | Demostración prevista | Riesgos principales |
|---|---|---|---|---|---|
| **09 · Completar vigencia, archivo y retiro** | PB-11/US-010 y US-011 **14 h**. | PB-05 y PB-09. | Transiciones autorizadas y disparador idempotente; retiro efectivo por enlace. | Vencer un aviso, abrir su histórico y retirar otro para comprobar el `404` público. | Carrera entre retiro y vencimiento; permisos de archivo. |
| **10 · Entregar portada y enlaces compartibles** | PB-12/US-012 a US-014 **13 h**. | PB-09 y PB-11. | Prioridades, portada sin duplicados y enlace canónico compartible. | Cambiar la prioridad de un aviso y abrir su enlace compartido. | Navegación responsiva y agrupación por estado efectivo. |
| **11 · Integrar búsqueda y filtros principales** | PB-13/US-015 **17 h**. | PB-07–09 y PB-11. | P2 conectado a MySQL, con consulta, filtros y orden; PB-13 sigue abierto. | Combinar filtros y comprobar que una retirada no aparece en resultados. | Relevancia en español, `FULLTEXT` y coste de consultas combinadas. |
| **12 · Cerrar Archivo e iniciar el repositorio privado** | PB-13/US-015 **3 h**; PB-14/US-016 **14 h**. **17 h**. | PB-13 según avance; PB-01–02 y PB-05–06 para PB-14. | Archivo, fechas y paginación verificados; primera carga inspeccionada y registrada en entorno de prueba. PB-14 sigue abierto. | Navegar el histórico y mostrar que una carga válida queda privada; un fallo de carga no la habilita. | Límites de fechas, formatos reales y fallos parciales MySQL–S3. |
| **13 · Cerrar repositorio e iniciar vínculos** | PB-14/US-016 **9 h**; PB-15/US-017 **8 h**. **17 h**. | PB-01–02 y PB-05–06; para PB-15, PB-08–09, PB-12 y PB-14 cerrado. | Repositorio autorizado completo; asociación administrativa inicial. PB-15 sigue abierto. | Editar metadatos y visibilidad sin cambiar el binario; vincular un documento sin hacerlo público. | Recuperación de cargas parciales, permiso de consulta y ETag documental. |
| **14 · Cerrar vínculos e iniciar descarga administrativa** | PB-15/US-017 **9 h**; PB-16/US-019 **8 h**. **17 h**. | Cerrar PB-15 con sus prerrequisitos; PB-16 requiere PB-11 y PB-14–15. | Gestión administrativa de vínculos e imagen, fecha y auditoría atómicas; primera descarga administrativa comprobada. No se habilita exposición pública todavía. | Quitar la designación sin quitar el adjunto; descargarlo desde administración con permiso y rechazar el caso denegado. | Atomicidad de DO-07, ETag y autorización antes de abrir S3. |
| **15 · Completar descarga contextual e iniciar staging** | PB-16/US-018 y regresiones de US-019 **8 h**; PB-17/TT-007 **9 h**. **17 h**. | PB-11 y PB-14–15; para PB-17, PB-01–03, PB-10 y proveedor/presupuesto confirmados. | Descarga pública e imágenes autorizadas por PU-04; primera preparación de la entrega por digest. PB-17 sigue abierto. | Autorizar una descarga, revocar el contexto y comprobar que un nuevo intento se deniega; mostrar los artefactos de entrega. | Revocación concurrente, caché del navegador y disponibilidad del proveedor. |
| **16 · Cerrar staging y preparar la copia coordinada** | PB-17/TT-007 **6 h**; PB-18/TT-008 **11 h**. **17 h**. | Cerrar PB-17 antes de trabajar en PB-18, que también requiere PB-11 y PB-14–16. | Despliegue HTTPS por digest, migración y reversión comprobadas; copia base y manifiesto verificables. PB-18 sigue abierto. | Promover la revisión, verificar el origen canónico y comprobar la correspondencia de MySQL con objetos de la copia. | TLS, permisos de migración, integridad de copias e identidad de objetos. |
| **17 · Ensayar recuperación e iniciar observabilidad** | PB-18/TT-008 **10 h**; PB-19/TT-009 **5 h**. **15 h**. | PB-11 y PB-14–17; PB-19 requiere PB-11 y PB-17–18. | Restauración aislada del conjunto base, evidencia de reapertura y medición RPO/RTO; primeras señales de operación. PB-19 sigue abierto. | Restaurar con una revocación posterior a la copia y mostrar el bloqueo cuando falta evidencia o un objeto no coincide. | Evidencia incompleta de permisos o IDs; superar el RTO sin reabrir inseguramente. |
| **18 · Cerrar alertas e iniciar validación integral** | PB-19/TT-009 **3 h**; PB-20/TT-010 **12 h**. **15 h**. | PB-11 y PB-17–18 para PB-19; PB-10–17 para PB-20. | Alertas verificadas y primera matriz integral de contrato, recorridos y calidad. PB-20 sigue abierto. | Provocar un fallo controlado que genere alerta y mostrar resultados preliminares de regresión y OpenAPI. | Disponibilidad de Safari, falsos positivos y entorno poco representativo para medir. |
| **19 · Completar validación y demostración del MVP** | PB-20/TT-010 **5 h**; PB-21/TT-011 **6 h**. **11 h**. | Cerrar las verificaciones aplicables de PB-20; PB-21 requiere PB-04 y PB-17–20. | Evidencia de aceptación, guía de demostración y procedimientos de operación y recuperación. Los criterios obligatorios incumplidos o pendientes impiden declarar el MVP aceptado. | Recorrer el MVP en staging con datos sintéticos y mostrar la trazabilidad de los 45 Must, la recuperación y los resultados de calidad. | Correcciones de última integración; metas que requieren otra ronda de pruebas. Staging no autoriza producción institucional. |

## Revisión y recalibración tras el primer incremento

Al cerrar PB-01–04, contrastar los tiempos reales con el escenario de **19 / 33 / 57 h** de SCR-03 antes de comprometer el siguiente sprint:

1. **Registrar horas reales por PB y tipo de trabajo:** implementación, aprendizaje y revisión, integración, pruebas, correcciones y documentación. Registrar por separado las horas de gestión Scrum, las esperas externas y la disponibilidad efectiva. Anotar las comprobaciones pendientes y su evidencia por entorno.
2. **Reestimar el trabajo pendiente por analogía.** Usar lo observado en Compose, bloqueos y GitHub para revisar PB-17 y tareas comparables. No extrapolar el desvío en infraestructura a autenticación, búsqueda ni recuperación sin evidencia.
3. **Reajustar la secuencia y la carga.** Reubicar el trabajo pendiente antes de sus dependientes, conservar criterios y pruebas, y mantener las 17 h de desarrollo como máximo inicial, ajustándolas a la capacidad real disponible para el pronóstico posterior. Si el PB-02 condicional pasa al Sprint 02, redistribuir su esfuerzo y el de los elementos siguientes sin sobrecargar el Sprint 02.
4. **Actualizar el pronóstico sin borrar la línea base.** Sumar horas consumidas y esfuerzo restante; mostrar aparte gestión, disponibilidad y bloqueos externos. Volver a contrastar al terminar el primer recorrido editorial con la referencia de **129 h acumuladas**. Si se descubre un defecto durante la validación, cargar su corrección al PB de origen y replanificar la verificación sin doble conteo.

## Comprobación de la hoja de ruta

La previsión inicial asigna **299 h** a los 21 PB; cada fracción conserva su PB, historia o tarea. Ningún sprint supera **17 h de desarrollo**; las **57 h de gestión** más el desarrollo y las **24 h sin asignar** suman las **380 h disponibles**. Se conserva la secuencia de prerrequisitos, incluido el cierre administrativo de PB-15 antes de PB-16. Los **45 Must** mantienen la asignación primaria de [SCR-02](user-stories.md#trazabilidad-y-condiciones-de-cumplimiento). La suma de la previsión no acredita ejecución ni cumplimiento.

## Referencias

- **Producto y requisitos:** [visión](product-vision.md), [línea base](requirements-baseline.md), [decisiones](decision-log.md), [RF](functional-requirements.md), [RNF](non-functional-requirements.md), [reglas de negocio](business-rules.md), [MVP](mvp-scope.md) y [riesgos y dependencias](risk-register.md).
- **Arquitectura aprobada:** [ARQ-01](architecture.md), [ARQ-02](module-design.md), [ARQ-03](data-model.md), [ARQ-04](data-dictionary.md), [ARQ-05](api-design.md), [ARQ-06](ui-ux-design.md), [ARQ-07](security-design.md), [ARQ-08](project-structure.md), [ARQ-09](infrastructure-design.md) y [ARQ-10](architecture-review.md).
- **Planificación:** [SCR-01 — Product Backlog](product-backlog.md), [SCR-02 — Historias y criterios](user-stories.md) y [SCR-03 — Estimación](estimation-plan.md).
