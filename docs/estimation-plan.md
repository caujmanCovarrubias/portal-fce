# SCR-03 — Priorización y estimación del MVP FCE–UMSS

**Estado: estimación inicial aprobada.** El esfuerzo estimado es de **175 horas optimistas, 299 horas probables y 502 horas pesimistas**. Son horas efectivas de trabajo para planificar, no compromisos de entrega. Se conservan los 21 elementos del [Product Backlog](product-backlog.md), los cinco incrementos, las prioridades y dependencias, los 45 Must y la arquitectura aprobada. No se asignan sprints.

**Primeros hitos, en el escenario probable:**

- **Entorno reproducible (PB-01–04): 33 horas.** Arranque y comprobación local de web, API, MySQL y S3 compatible en Windows y Linux, con datos sintéticos y guía reproducible.
- **Primer recorrido editorial integrado (PB-01–10): 129 horas acumuladas.** Las 33 horas del primer incremento más 96 horas del segundo cubren inicio de sesión → borrador → publicación → detalle público, con verificación integrada.

## Base de la estimación

- **Perfil:** una persona con experiencia previa en programación, Python, React y MySQL, que usa OpenCode como asistente y está aprendiendo el flujo profesional full-stack. No se presupone un porcentaje fijo de ahorro por IA: el tiempo de aprender, revisar, comprender y corregir el código está incluido.
- **Esfuerzo de desarrollo incluido:** implementación o configuración, aprendizaje y revisión, integración, pruebas, corrección de errores y documentación de cada PB. Incluye el trabajo activo para preparar y verificar la demostración en staging.
- **Gestión de sprints y esperas externas:** la planificación, coordinación, revisión y retrospectiva de sprints se presupuestarán por separado; no forman parte de estas horas de desarrollo. Tampoco se cuentan las esperas por aprobaciones, proveedor, presupuesto o acceso a navegadores de prueba. Esas esperas pueden alargar el calendario. La gestión de sprints reduce las horas disponibles para desarrollar si comparte la misma dedicación semanal. La puesta en servicio y la operación de producción institucional quedan fuera del total.
- **Tres escenarios:** *optimista* si las herramientas y el diseño se integran con poco retrabajo; *probable* si hay aprendizaje y correcciones habituales; *pesimista* si coinciden incompatibilidades, fallos de integración o varias rondas de validación dentro del mismo alcance. La suma de extremos no es un intervalo estadístico. No se añade otra contingencia a los escenarios.
- **Sin doble conteo:** cada PB funcional incluye sus pruebas y correcciones. PB-10 añade el recorrido integrado y su regresión en CI. PB-20 añade la validación transversal, la matriz de navegadores, accesibilidad, rendimiento y consolidación de evidencias. No se vuelve a cargar en esos dos elementos la escritura de las pruebas individuales. PB-05 cubre el mecanismo común de auditoría; la integración se estima en los elementos que lo invocan.
- **Complejidad:** baja para trabajo acotado con patrones conocidos; media si integra capas o herramientas; alta si exige coordinar estados, seguridad o infraestructura; muy alta si la corrección debe preservarse ante concurrencia, fallos parciales o recuperación. La complejidad no cambia la prioridad del PB.

La estimación toma como base el backlog aprobado, las [19 historias y 11 tareas técnicas](user-stories.md), los casos pendientes de [ARQ-10](architecture-review.md) y los contratos operativos de [ARQ-08](project-structure.md) y [ARQ-09](infrastructure-design.md).

## Estimación por elemento

**O / Pr / Pe** = optimista / probable / pesimista, en horas efectivas. Las dependencias indican qué debe estar disponible para cerrar el elemento.

| PB | Actividad | Prioridad | Dependencias para cerrar | Complejidad | O | Pr | Pe | Principales incertidumbres |
|---|---|:---:|---|---|---:|---:|---:|---|
| **PB-01** | Entorno local con Docker Compose | P0 | ARQ-08 y ARQ-09 aprobadas | Alta | 8 | 13 | 22 | Windows/WSL 2 frente a Linux, bloqueos portables, Python 3.13 candidato, red y origen común. |
| **PB-02** | Migraciones y datos de prueba | P0 | PB-01 | Media | 4 | 7 | 12 | Arranque limpio, paquete y Alembic, datos sintéticos y diferencias del MySQL real. Las migraciones específicas se estiman con el PB que incorpora cada tabla. |
| **PB-03** | Comprobación local y CI inicial | P0 | PB-01, PB-02 | Alta | 5 | 9 | 16 | Rueda limpia, servicios de prueba y protecciones disponibles en GitHub. Un fallo de CI no demuestra un bloqueo de integración. |
| **PB-04** | Guía de desarrollo local | P0 | PB-01–03 | Baja | 2 | 4 | 7 | Repetición desde una copia limpia y diferencias de instalación entre ambos sistemas. |
| **PB-05** | Auditoría de acciones relevantes | P1 | PB-02 | Media | 4 | 7 | 12 | Límite transaccional de AU-01, reversión y minimización del contexto registrado. |
| **PB-06** | Acceso del administrador central | P1 | PB-02, PB-05 | Alta | 13 | 21 | 34 | Aprovisionamiento, cookies y CSRF, reloj, límites y revocación concurrente. |
| **PB-07** | Catálogos administrables | P1 | PB-02, PB-05–06 | Media | 8 | 13 | 21 | Reutilización de un flujo para cuatro catálogos, ETag, permisos y referencias inactivas. |
| **PB-08** | Crear y editar borradores | P1 | PB-05–07 | Alta | 16 | 26 | 40 | Formularios A2–A4, clasificación y fuentes, permisos por recurso, validaciones y recuperación de conflictos de versión. |
| **PB-09** | Publicación inmediata y detalle público | P1 | PB-08 | Alta | 12 | 20 | 32 | Validación del agregado, sanitización, estado efectivo con reloj UTC y rechazo de edición histórica aunque no haya corrido el disparador. |
| **PB-10** | Verificar el primer recorrido | P1 | PB-03, PB-05–09 | Media | 5 | 9 | 15 | Estabilidad de la regresión de extremo a extremo, datos de prueba, reloj controlado y fallos reproducibles en CI. |
| **PB-11** | Vigencia, archivo y retiro | P2 | PB-05, PB-09 | Alta | 8 | 14 | 23 | Automatización idempotente, concurrencia entre vencimiento y retiro, y permisos para cambiar la vigencia. |
| **PB-12** | Prioridades, portada y compartir | P2 | PB-09, PB-11 | Media | 8 | 13 | 21 | Agrupación sin duplicados, estados vacíos, diseño responsivo y enlaces canónicos. |
| **PB-13** | Búsqueda, filtros y archivo público | P2 | PB-07–09, PB-11 | Alta | 12 | 20 | 34 | `FULLTEXT` en español, relevancia, filtros combinados, fechas civiles, paginación y ajuste de consultas. |
| **PB-14** | Repositorio documental privado | P2 | PB-01–02, PB-05–06 | Muy alta | 13 | 23 | 38 | Política de formatos, inspección real, multipart, sesiones revocadas durante la carga y fallos parciales MySQL–S3. |
| **PB-15** | Vínculos, fuentes documentales e imagen principal | P2 | PB-08–09, PB-12, PB-14 | Alta | 10 | 17 | 29 | DO-07 atómico, ETag, fecha y auditoría; validación de imagen y distinción entre fuente, adjunto y designación. La gestión administrativa no depende de PB-16. |
| **PB-16** | Descarga pública contextual y administrativa | P2 | PB-11, PB-14–15 | Muy alta | 9 | 16 | 28 | Punto consistente de autorización, revocación concurrente, streaming sin transacción abierta y navegación sin contenido revocado. |
| **PB-17** | Staging aislado y entrega por digest | P3 | PB-01–03, PB-10; proveedor y presupuesto de staging confirmados | Alta | 8 | 15 | 27 | Compatibilidad del candidato, TLS, origen canónico, permisos, artefacto de migración y reversión compatible. |
| **PB-18** | Copias coordinadas y restauración segura | P3 | PB-11, PB-14–17 | Muy alta | 12 | 21 | 38 | Versiones exactas de objetos, evidencia independiente de permisos e IDs y ensayo de reapertura segura con medición de RPO y RTO. |
| **PB-19** | Observabilidad de staging | P3 | PB-11, PB-17–18 | Media | 5 | 8 | 14 | Señales y alertas disponibles, detección de fallos de tareas o copias y exclusión de datos sensibles. |
| **PB-20** | Validación integral del MVP | P3 | PB-10–17 | Alta | 10 | 17 | 29 | Disponibilidad de Safari, accesibilidad manual, condiciones reproducibles de carga y problemas que se descubran al integrar todo el portal. |
| **PB-21** | Guía de demostración y operación | P3 | PB-04, PB-17–20 | Baja | 3 | 6 | 10 | Repetir la demostración siguiendo la guía y consolidar resultados de despliegue, reversión y recuperación. |

Los ajustes propios de una función se cargan a su PB. Si la validación final descubre trabajo pendiente en ese elemento, se actualiza su estimación restante; la misma corrección no se carga también a PB-20.

## Subtotales por incremento y duración

| Incremento | Elementos | Optimista | Probable | Pesimista |
|---|---|---:|---:|---:|
| 1. Entorno local reproducible | PB-01–04 | 19 h | 33 h | 57 h |
| 2. Primer recorrido editorial | PB-05–10 | 58 h | 96 h | 154 h |
| 3. Ciclo editorial, portada y descubrimiento | PB-11–13 | 28 h | 47 h | 78 h |
| 4. Documentos, imágenes y descarga autorizada | PB-14–16 | 32 h | 56 h | 95 h |
| 5. Validación y entrega demostrativa | PB-17–21 | 38 h | 67 h | 118 h |
| **Total MVP** | **21 elementos** | **175 h** | **299 h** | **502 h** |

| Dedicación efectiva al desarrollo | Optimista | Probable | Pesimista |
|---|---:|---:|---:|
| **8 h/semana** | 21,9 semanas | 37,4 semanas | 62,8 semanas |
| **10 h/semana** | 17,5 semanas | 29,9 semanas | 50,2 semanas |
| **15 h/semana** | 11,7 semanas | 19,9 semanas | 33,5 semanas |

La duración divide el esfuerzo total de cada escenario entre las horas semanales efectivas de desarrollo de una sola persona y redondea a una décima. Si la disponibilidad semanal declarada incluye gestión de sprints, se descuenta esa dedicación antes de aplicar el cálculo. Las esperas externas se reflejan aparte en el calendario.

La [estimación preliminar del alcance](mvp-scope.md#estimación-preliminar) era de **170–256 h** e incluía análisis, diseño y planificación. No es directamente comparable con esta estimación desde el backlog: ahora se distingue el trabajo de portabilidad, seguridad concurrente, entrega reproducible y recuperación que debe verificarse. No se suman las dos cifras.

## Dependencias críticas y mayor incertidumbre

| Tramo | Implicación para la entrega |
|---|---|
| **PB-01–03 → primer recorrido editorial** | El entorno, las migraciones y CI permiten comprobar el recorrido. Si una protección de GitHub no está disponible, documentar la limitación; que CI falle no acredita RNF-042. |
| **PB-05/06/07 → PB-08 → PB-09 → PB-10** | Auditoría, acceso y catálogos sostienen el borrador y la publicación. PB-09 verifica estado efectivo y vigencia sin esperar a PB-11. PB-08 tiene la mayor estimación probable individual (**26 h**) por la integración de formularios, reglas y conflictos. |
| **PB-09 → PB-11 → PB-12/13/16** | Portada, archivo y descargas comparten reglas de vigencia y retiro. PB-13 tiene un rango amplio (**12–34 h**) por el ajuste de búsqueda y consultas con datos en español. |
| **PB-14 → PB-15 → PB-16** | Es el tramo con mayor riesgo de integración y acceso indebido. PB-15 puede cerrarse en administración; la exposición pública requiere PB-16. Comprobar temprano la inspección de archivos, la compatibilidad S3 y la autorización coherente sin cambiar el orden de entrega. |
| **PB-17 → PB-18 y PB-20; PB-17–20 → PB-21** | Staging puede prepararse antes de completar todas las funciones, pero proveedor, presupuesto y compatibilidad condicionan la demostración. PB-18 tiene el intervalo individual más amplio (**12–38 h**): conservar versiones exactas y evidencia independiente puede exigir varias pruebas. La meta de recuperación no permite reabrir un alcance sin evidencia suficiente. |

## Recalibración después del primer incremento

1. **Registrar horas reales por PB y tipo de trabajo:** implementación, aprendizaje y revisión, integración, pruebas, corrección y documentación. Registrar por separado la gestión de sprints, las esperas externas y la dedicación semanal efectiva.
2. **Comparar PB-01–04 con su base de 19 / 33 / 57 h.** Identificar por qué se desvió cada elemento: incompatibilidad puntual, aprendizaje reutilizable, verificación más costosa de lo previsto o reducción del retrabajo.
3. **Reestimar solo el trabajo pendiente y por analogía.** Usar lo observado en Compose, bloqueos y CI para ajustar PB-17 y otros trabajos afines. No trasladar automáticamente ese desvío a autenticación, búsqueda o recuperación, que todavía no se habrán medido. Mantener rangos amplios donde no haya evidencia.
4. **Actualizar el pronóstico como horas de desarrollo consumidas más esfuerzo restante.** Conservar la estimación inicial, explicar cada ajuste material y recalcular la duración con la dedicación efectiva. Mantener separadas la carga de gestión y las esperas de calendario. Volver a contrastar el pronóstico al terminar el primer recorrido editorial, comparándolo con la referencia acumulada de **129 h probables**.

## Referencias de revisión

- **Producto y requisitos:** [visión](product-vision.md), [línea base](requirements-baseline.md), [decisiones](decision-log.md), [RF](functional-requirements.md), [RNF](non-functional-requirements.md), [reglas de negocio](business-rules.md), [alcance del MVP](mvp-scope.md) y [riesgos y dependencias](risk-register.md).
- **Arquitectura aprobada:** [ARQ-01](architecture.md), [ARQ-02](module-design.md), [ARQ-03](data-model.md), [ARQ-04](data-dictionary.md), [ARQ-05](api-design.md), [ARQ-06](ui-ux-design.md), [ARQ-07](security-design.md), [ARQ-08](project-structure.md), [ARQ-09](infrastructure-design.md) y [ARQ-10](architecture-review.md).
- **Planificación:** [SCR-01 — Product Backlog](product-backlog.md) y [SCR-02 — Historias y criterios](user-stories.md).
