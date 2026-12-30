# SCR-01 — Product Backlog inicial del portal FCE–UMSS

**Estado: aprobado.** El backlog del MVP V1.0 contiene **21 elementos** en cinco incrementos. Los **45 requisitos Must** tienen una asignación primaria en **11 elementos**; los otros 10 cubren infraestructura, seguridad, pruebas y documentación. Se conservan los seis módulos, las 19 tablas, las 24 operaciones HTTP y las nueve vistas aprobadas. No se incorporan funcionalidades aplazadas ni se asignan sprints.

**Prioridades:** P0 = entorno; P1 = primer recorrido integrado; P2 = completar el MVP; P3 = verificar y entregar la demostración. Ordenan el trabajo y no cambian MoSCoW. Las dependencias indican qué debe estar disponible para cerrar un elemento. Las pruebas y la preparación de staging pueden adelantarse cuando sus prerrequisitos lo permitan.

**Pruebas durante el desarrollo:** cada elemento funcional incorpora sus propias pruebas automatizadas, incluidas las unitarias, de integración o E2E que correspondan al cambio. Se preparan y ejecutan durante el desarrollo del elemento; se conservan sus resultados y se integran en CI. PB-10 y PB-20 consolidan la verificación del recorrido y del MVP; no sustituyen las pruebas de cada elemento. PB-05 también verifica de forma automatizada la auditoría y su atomicidad al integrarse con los casos de uso.

**Asignación primaria y cumplimiento:** el elemento primario es responsable de entregar el comportamiento base del RF. Un requisito se considera completo solo cuando funcionan y se verifican sus integraciones aplicables. La sección de trazabilidad identifica esas dependencias sin duplicar Must ni convertir una comprobación posterior en prerrequisito del elemento primario.

## Incremento 1 — Entorno local reproducible

**Resultado:** levantar Next.js, FastAPI, MySQL y S3 compatible con Compose, verificar la integración básica en Windows y Linux y repetir el arranque con datos ficticios sin agregar operaciones al contrato de producto.

| ID · Tipo · Prioridad | Nombre y descripción | Valor o justificación | Requisitos asociados | Módulos y componentes | Dependencias | Resultado esperado |
|---|---|---|---|---|---|---|
| **PB-01 · Infraestructura · P0** | **Entorno local con Docker Compose.** Configurar el monorepo, los servicios, la entrada de mismo origen y los ejemplos de configuración. Validar versiones y bloqueos en ambos sistemas; Python 3.13 sigue como candidato. | Reducir diferencias entre equipos y descubrir incompatibilidades temprano. | RNF-029–031, 036, 043, 046, 048, 051; DEC-012–018 | Web, API, MySQL, S3, Compose | ARQ-08/09 aprobadas | Los servicios arrancan con configuración reproducible y sin credenciales reales en el repositorio. |
| **PB-02 · Infraestructura de datos · P0** | **Migraciones y datos de prueba.** Preparar Alembic como tarea separada y un flujo repetible de arranque y carga sintética. Incorporar las tablas por incremento según ARQ-04. | Verificar la persistencia desde el inicio sin exigir todo el esquema antes de entregar valor. | RNF-033, 038, 046–047, 051 | API, MySQL, Alembic | PB-01 | La base local puede prepararse desde cero y evolucionar con migraciones versionadas. |
| **PB-03 · Pruebas y CI · P0** | **Comprobación local y CI inicial.** Automatizar compilación, instalación limpia de la rueda, análisis estático y conectividad de web y API con sus dependencias. Establecer controles obligatorios de integración. | Detectar fallos de arranque y empaquetado antes del trabajo funcional. | RNF-036–038, 041–043, 048, 051; DEC-020 | Web, API, MySQL, S3, GitHub Actions | PB-01, PB-02 | Una comprobación repetible confirma el arranque; CI falla si un control obligatorio no se cumple. |
| **PB-04 · Documentación · P0** | **Guía de desarrollo local.** Documentar requisitos del host, configuración, arranque, migraciones, pruebas y diagnóstico básico en Windows y Linux. | Permitir que otra persona prepare el entorno sin asistencia ni secretos compartidos. | RNF-009, 032, 043, 051; MVP-CA10–11 | Web, API, MySQL, S3, Compose | PB-01–03 | Una instalación limpia puede reproducir el entorno siguiendo la guía. |

## Incremento 2 — Primer recorrido editorial de extremo a extremo

**Resultado:** el administrador inicia sesión, clasifica y guarda un borrador privado, lo publica y un visitante abre su detalle por enlace permanente. Publicar exige título, resumen, cuerpo, tipo, alcance, carreras cuando correspondan, responsable y al menos una fuente válida. En este recorrido la fuente puede ser textual o un localizador permitido; el repositorio se integra después. No se exige imagen ni se omiten permisos, privacidad o auditoría. Desde PB-09 se comprueban estado efectivo y vigencia en UTC, sin depender del disparador de vencimientos de PB-11.

| ID · Tipo · Prioridad | Nombre y descripción | Valor o justificación | Requisitos asociados | Módulos y componentes | Dependencias | Resultado esperado |
|---|---|---|---|---|---|---|
| **PB-05 · Seguridad técnica · P1** | **Auditoría de acciones relevantes.** Incorporar `accion_administrativa` y AU-01, con actor, recurso e instante, sin secretos ni información privada innecesaria. Integrar el registro con cada acción relevante a medida que se habilite. | Poder atribuir cambios y preservar su atomicidad. | **RF-078**; RNF-010, 050, 052 | BE-06, MySQL; módulos que emiten acciones | PB-02 | Las operaciones integradas registran una sola acción y se revierten si falla la auditoría que debe confirmarse con ellas. |
| **PB-06 · Funcional · P1** | **Acceso del administrador central.** Aprovisionar la cuenta por el flujo operativo aprobado e integrar A1 y el marco administrativo con ID-01–04. Aplicar Argon2id, cookies, CSRF, límites, expiración y revocación en servidor. | Permitir trabajo editorial con acceso protegido desde el primer recorrido. | **RF-001–002**; RN-002–005, 007; RNF-002–006, 009; ARQ-10 I-02 | BE-01, BE-06, web A1 y marco, MySQL | PB-02, PB-05 | El administrador inicia y cierra sesión; las sesiones inválidas no autorizan acciones. |
| **PB-07 · Funcional · P1** | **Catálogos administrables.** Integrar A5 y CA-01–04 para carreras, tipos, categorías y destinatarios, con activación, desactivación y conservación de referencias. | Dar opciones válidas al editor sin romper publicaciones que ya las usan. | **RF-029–033**; RN-047–051; RNF-004, 010 | BE-03, BE-01, BE-06, web A5, MySQL | PB-02, PB-05–06 | El administrador mantiene los cuatro catálogos y el editor no puede crear asignaciones nuevas a elementos inactivos. |
| **PB-08 · Funcional · P1** | **Crear y editar borradores.** Integrar A2–A4 con ED-01–04 para guardado, clasificación, fuentes y responsable. Aplicar permisos, ETag y validaciones; completar el uso de fuentes documentales en PB-15. | Dejar que el editor prepare y retome contenido sin publicarlo por accidente. | **RF-008–010, 018–022, 024–025**; RN-009–017, 021–022, 048–049; RNF-004–005, 010; ARQ-10 I-02 | BE-02, BE-01, BE-03, BE-06, web A2–A4, MySQL | PB-05–07 | El borrador se guarda y se retoma; sus fuentes y datos internos no aparecen en el portal. |
| **PB-09 · Funcional · P1** | **Publicación inmediata y detalle público.** Integrar la transición de ED-04 con P3/PU-03. Validar el agregado, el estado efectivo y la vigencia, incluido el orden de la primera publicación y el vencimiento opcional. Calcular la elegibilidad con el reloj UTC incluso si el estado persistido todavía no refleja un vencimiento. Preservar enlace y fecha original, mostrar la última actualización y entregar solo contenido autorizado y sanitizado. | Completar el primer recorrido útil sin exponer borradores ni tratar una publicación vencida como vigente. | **RF-012, 027, 045**; contribuye a RF-016; RN-001, 017–018, 021–028; RNF-004–005, 047, 049, 050 | BE-02, BE-05, BE-01, BE-06, web A4/P3, MySQL | PB-08 | El visitante abre el detalle sin cuenta cuando la publicación es elegible. Al alcanzar el vencimiento se considera histórica y sigue consultable por enlace según ARQ-05; no se necesita que ya se haya ejecutado la tarea de PB-11. El borrador continúa privado y las ediciones conservan la fecha original y el enlace. |
| **PB-10 · Pruebas · P1** | **Verificar el primer recorrido.** Consolidar pruebas unitarias, de integración y E2E de acceso, borrador, publicación, detalle y auditoría, incluidos errores, vigencia y concurrencia. | Convertir el recorrido temprano en una base de regresión confiable. | RNF-037–042, 045; MVP-CA01–03, 05, 07, 09; ARQ-10 I-06 | BE-01/02/03/05/06, web, MySQL, CI | PB-03, PB-05–09 | CI puede verificar el recorrido positivo y los rechazos críticos con datos sintéticos, además de las pruebas propias de los elementos funcionales. |

## Incremento 3 — Ciclo editorial, portada y descubrimiento

**Resultado:** el visitante encuentra avisos en portada o por búsqueda, consulta históricos y comparte enlaces. El editor controla la vigencia y puede retirar una publicación sin dejarla accesible por portada, búsqueda ni enlace.

| ID · Tipo · Prioridad | Nombre y descripción | Valor o justificación | Requisitos asociados | Módulos y componentes | Dependencias | Resultado esperado |
|---|---|---|---|---|---|---|
| **PB-11 · Funcional · P2** | **Vigencia, archivo y retiro.** Completar ED-04, la gestión del vencimiento y el disparador de vencimientos automáticos. Aplicar la capacidad de archivo para cambiar el vencimiento de una vigente. Reutilizar el cálculo de estado efectivo de PB-09 aunque la tarea se retrase. | Mantener información oportuna y retirar contenido cuando corresponda. | **RF-014–016**; RN-021–029, 037, 052; RNF-004, 010, 047 | BE-02, BE-01, BE-05, BE-06, web A4/P3, MySQL | PB-05, PB-09 | El vencimiento o archivo conserva el histórico; el retiro corta nuevas consultas públicas. El proceso automático persiste la transición correspondiente. |
| **PB-12 · Funcional · P2** | **Prioridades, portada y compartir.** Cambiar prioridad desde A4 con permiso; integrar P1/PU-01, navegación fija y compartir el enlace canónico desde P3. | Hacer visibles avisos relevantes y facilitar su difusión. | **RF-017, 042–044, 049**; RN-017, 031–037; RNF-023–028, 049 | BE-02, BE-05, BE-01, BE-06, web P1/P3/A4, MySQL | PB-09, PB-11 | Portada sin duplicados ni bloque urgente vacío; los enlaces compartidos respetan la disponibilidad vigente. |
| **PB-13 · Funcional · P2** | **Búsqueda, filtros y archivo público.** Integrar P2 y PU-02/05 con búsqueda básica, filtros combinados, fechas y vigencia, orden por relevancia o fecha y paginación. Reutilizar P2 para Archivo. | Encontrar información actual e histórica sin recorrer toda la portada. | **RF-048, 053–060**; RN-025–027, 049, 052–053; RNF-015–016, 023–028, 046–047 | BE-05, BE-02, BE-03, web P2/P3, MySQL | PB-07–09, PB-11 | Filtros y orden reproducibles desde la URL, sin resultados ni recuentos de borradores o retiradas. |

## Incremento 4 — Documentos, imágenes y descarga autorizada

**Resultado:** el editor carga, reutiliza y vincula documentos, y puede designar una imagen principal. El público recibe solo archivos autorizados en el contexto de una publicación. Los controles de carga y revocación forman parte de la entrega de estas funciones.

| ID · Tipo · Prioridad | Nombre y descripción | Valor o justificación | Requisitos asociados | Módulos y componentes | Dependencias | Resultado esperado |
|---|---|---|---|---|---|---|
| **PB-14 · Funcional · P2** | **Repositorio documental privado.** Integrar A6 y DO-01–04 para cargar, consultar y editar metadatos y visibilidad. Inspeccionar antes de habilitar los archivos y reconciliar fallos parciales MySQL–S3. | Facilitar la gestión de archivos sin exponerlos por defecto. | **RF-034–036, 038**; RN-038–040, 044–046; RNF-007–009, 048, 050, 052 | BE-04, BE-01, BE-06, web A6, MySQL, S3 | PB-01–02, PB-05–06 | Solo un archivo inspeccionado y confirmado en ambos almacenes queda utilizable; la visibilidad inicial es privada. |
| **PB-15 · Funcional · P2** | **Vínculos, fuentes documentales e imagen principal.** Integrar DO-06/07 en A4 y completar el uso de documentos como fuente en PB-08. Validar imágenes preparadas para web y coordinar vínculos, fecha y auditoría en una transacción. | Reutilizar documentos y mejorar la presentación sin elevar su visibilidad. | **RF-037, 041**; completa parte de RF-024, 027; RN-018, 041–046; RNF-007–008, 014; ARQ-10 I-01, I-03, I-05 | BE-02, BE-04, BE-01, BE-05, BE-06, web A3/A4/P1/P3, MySQL, S3 | PB-08–09, PB-12, PB-14. PB-16 no bloquea el cierre del alcance administrativo. | Se verifica la reutilización, la designación y su eliminación sin quitar el vínculo. No se habilita la exposición pública de archivos o imágenes hasta completar PB-16. |
| **PB-16 · Funcional · P2** | **Descarga pública contextual y administrativa.** Integrar PU-04 y DO-05, y habilitar las imágenes y adjuntos públicos elegibles. Cerrar la lectura o transacción antes de abrir S3, usar `no-store` y volver a comprobar permisos en cada nueva solicitud. | Entregar documentos sin conceder acceso por conocer el ID, la URL o un vínculo antiguo. | **RF-039**; completa la exposición pública de RF-041; RN-027, 039–042; RNF-003–004, 008, 048; ARQ-10 C-01, M-01 | BE-01, BE-02, BE-04, BE-05, web A6/P1/P3, MySQL, S3 | PB-11, PB-14–15 | Una transferencia ya autorizada puede terminar tras una revocación; una solicitud nueva o un reintento se decide con permisos vigentes. Ninguna imagen privada aparece en las proyecciones públicas. |

**Límite de dependencia PB-15/PB-16:** PB-15 puede cerrarse y probarse por el panel y por DO-06/07, verificando vínculos, imagen principal, fecha y auditoría sin PU-04 ni DO-05. PB-16 usa ese resultado para habilitar y probar la exposición pública. El orden va de **PB-15 a PB-16**: la integración posterior es condición del cumplimiento público de RF-041, no del cierre administrativo de PB-15.

## Incremento 5 — Validación y entrega demostrativa

**Resultado:** disponer de una demostración reproducible en staging, con datos sintéticos, evidencias de aceptación y un ensayo de recuperación. La preparación de staging puede adelantarse en paralelo; la demostración completa depende de cerrar el alcance funcional y las verificaciones.

| ID · Tipo · Prioridad | Nombre y descripción | Valor o justificación | Requisitos asociados | Módulos y componentes | Dependencias | Resultado esperado |
|---|---|---|---|---|---|---|
| **PB-17 · Infraestructura · P3** | **Staging aislado y entrega por digest.** Validar candidato y presupuesto; configurar HTTPS, orígenes, secretos, migración separada y reversión compatible. Registrar los digests de web, API y artefacto operativo. | Repetir la entrega con la misma revisión y sin mezclar entornos. | RNF-001, 009, 033, 035–036, 041–043, 048; MVP-CA10; ARQ-10 I-04 | Web, API, MySQL, S3, proxy, GitHub Actions | PB-01–03, PB-10; proveedor y presupuesto de staging confirmados | Despliegue restringido y reproducible, con origen canónico correcto y evidencia de migración y reversión. |
| **PB-18 · Seguridad y recuperación · P3** | **Copias coordinadas y restauración segura.** Preparar copia diaria de MySQL/S3, manifiesto de versiones exactas, evidencia independiente de permisos e identificadores y ensayo de reapertura. | Recuperar datos sin reactivar sesiones, publicaciones o documentos revocados. | RNF-018–022, 048, 052; ARQ-10 C-02 | BE-01/02/04/06, MySQL, S3, operación | PB-11, PB-14–17 | Ensayo documentado con retención ≥ 30 días y medición de RPO ≤ 24 h y RTO ≤ 4 h; acceso bloqueado donde falte evidencia. |
| **PB-19 · Infraestructura y operación · P3** | **Observabilidad de staging.** Verificar sondas, registros sin datos sensibles, métricas de recursos, vencimientos, fallos de respaldo y canal de alertas. | Detectar degradaciones y comprobar que alguien puede responder. | RNF-017, 050, 052–055; DEC-011 | Web, API, MySQL, S3, operación | PB-11, PB-17–18 | Señales y alertas comprobables con responsables definidos. El 99,5 % mensual sigue siendo objetivo de producción. |
| **PB-20 · Pruebas · P3** | **Validación integral del MVP.** Consolidar las pruebas de cada elemento, la regresión, autorización, contrato, accesibilidad y rendimiento con escenarios y navegadores representativos. | Sustentar la aceptación de V1.0 con evidencia. | RNF-011–016, 023–028, 037–045; MVP-CA07–09, 12; ARQ-10 I-06 | BE-01–06, nueve vistas, MySQL, S3, CI | PB-10–17 | Evidencia de los 45 Must, las 24 operaciones y los recorridos críticos; resultados de las metas de calidad y hallazgos pendientes registrados. |
| **PB-21 · Documentación · P3** | **Guía de demostración y operación.** Consolidar instalación, API, despliegue, reversión, recuperación y recorrido con datos ficticios. | Permitir que la entrega se revise y se repita. | RNF-032, 045, 051–054; MVP-CA10–12; DEP-13 | Web, API, MySQL, S3, documentación y operación | PB-04, PB-17–20 | Material de entrega con instrucciones, resultados y limitaciones, sin presumir autorización institucional. |

Railway y DigitalOcean permanecen como candidatos. Staging no acredita autorización ni preparación operativa para producción institucional (DEP-14).

## Trazabilidad de los 45 Must

La asignación primaria se cotejó con la [matriz MoSCoW](mvp-scope.md#matriz-de-alcance) y la [responsabilidad modular](module-design.md#5-matriz-de-trazabilidad-de-los-45-must). Los requisitos citados como colaboración o verificación no se vuelven a contar.

| Responsable | RF Must y asignación primaria | Total |
|---|---|---:|
| BE-01 · Identidad | RF-001–002 → PB-06 | 2 |
| BE-02 · Publicaciones | RF-008–010, 018–022, 024–025 → PB-08; RF-012, 027 → PB-09; RF-014–016 → PB-11; RF-017 → PB-12 | 16 |
| BE-03 · Catálogos | RF-029–033 → PB-07 | 5 |
| BE-04 · Documentos | RF-034–036, 038 → PB-14; RF-037, 041 → PB-15; RF-039 → PB-16 | 7 |
| BE-05 · Consultas públicas | RF-045 → PB-09; RF-042–044, 049 → PB-12; RF-048, 053–060 → PB-13 | 14 |
| BE-06 · Auditoría | RF-078 → PB-05 | 1 |
| **Total** | **Sin omisiones ni duplicados en la asignación primaria** | **45** |

### Cumplimiento que requiere más de un elemento

Los requisitos no detallados aquí se verifican en su elemento primario con los prerrequisitos de la tabla correspondiente. PB-20 reúne evidencias de todos los Must. Las integraciones siguientes se verifican además del resultado primario:

| RF | Asignación primaria | Dependencia para verificar el cumplimiento completo |
|---|---|---|
| RF-008–009 | PB-08 | PB-09 integra las validaciones al publicar y al editar una vigente; PB-11 incorpora las restricciones de edición según el estado efectivo. |
| RF-012 | PB-09 | PB-08 suministra el borrador, clasificación, fuentes y responsable; PB-09 verifica el agregado, la vigencia y el detalle por enlace. |
| RF-014–015 | PB-11 | PB-12 y PB-13 verifican el efecto en portada, búsqueda e histórico; PB-16 comprueba que un retiro corte nuevas descargas en su contexto. |
| RF-016 | PB-11 | PB-09 valida orden temporal, estado efectivo y elegibilidad desde el primer recorrido. PB-11 completa edición autorizada, archivo automático y persistencia; PB-12, PB-13 y PB-16 verifican los efectos en consultas y descarga contextual. |
| RF-024 | PB-08 | PB-14 y PB-15 incorporan y verifican la fuente documental autorizada. Una fuente sola no crea un adjunto ni autoriza descarga (PB-16). |
| RF-027 | PB-09 | PB-08 actualiza la fecha en ediciones y PB-15 verifica el efecto de un cambio de vínculos o imagen mediante DO-07. PB-09 presenta la fecha sin modificar la original; PB-12 conserva las fechas de la proyección de portada. |
| RF-033 | PB-07 | PB-08 verifica el rechazo de nuevas asignaciones a elementos inactivos; PB-13 verifica que las referencias de publicaciones elegibles se conserven en consultas públicas. |
| RF-041 | PB-15 | PB-15 verifica la gestión y la designación en administración. PB-16 habilita la exposición pública autorizada por PU-04 en portada y detalle de PB-12 y PB-09, respectivamente. No se exige una imagen en cada publicación ni se incorporan las complementarias como Must. |
| RF-045 | PB-09 | PB-11 verifica la elegibilidad tras las transiciones; PB-15 y PB-16 incorporan los adjuntos y las imágenes autorizados del detalle. |
| RF-078 | PB-05 | Verificar el registro en los flujos relevantes de PB-06–09, PB-11–12 y PB-14–15. Cada elemento prueba su propia integración con AU-01 cuando corresponda. |

## Pruebas pendientes de ARQ-10

Los grupos de [ARQ-10 §6](architecture-review.md#6-pruebas-y-criterios-trasladados-al-product-backlog) quedan incorporados al backlog como verificaciones **pendientes de ejecución**. No constituyen historias ni criterios detallados.

- **PB-06, PB-08, PB-10 y PB-11:** aprovisionamiento, CSRF, expiración con reloj controlado, revocación concurrente y permisos diferenciados de ED-02 y ED-04.
- **PB-02, PB-05, PB-09–11 y PB-15:** migraciones reales, FK, `CHECK`, nulabilidad, ETag bajo concurrencia, reversión si falla AU-01 y comprobación del estado efectivo en el instante de vencimiento, incluso cuando se retrasa la tarea automática.
- **PB-14–16 y PB-20:** cargas incompletas, fuentes sin vínculo, revocación antes y después del punto de autorización, reintento como solicitud nueva, distinción entre designación y adjunto, y retorno a vistas sin copias revocadas.
- **PB-17–18:** promoción por digest, reversión compatible, objetos posteriores a la copia, versión incorrecta bajo la misma clave, IDs ausentes y evidencia incompleta que impide reabrir.
- **PB-20:** OpenAPI, navegadores objetivo incluido Safari, WCAG 2.2 AA, cobertura inicial del 80 % en lógica de negocio, LCP p75 ≤ 2,5 s, API p95 < 500 ms y prueba objetivo de 100 usuarios concurrentes. Las condiciones de medición se definirán en el refinamiento.

## Referencias de revisión

- **Producto y requisitos:** [visión](product-vision.md), [línea base](requirements-baseline.md), [decisiones](decision-log.md), [RF](functional-requirements.md), [RNF](non-functional-requirements.md), [reglas de negocio](business-rules.md), [alcance del MVP](mvp-scope.md) y [riesgos y dependencias](risk-register.md).
- **Arquitectura aprobada:** [ARQ-01](architecture.md), [ARQ-02](module-design.md), [ARQ-03](data-model.md), [ARQ-04](data-dictionary.md), [ARQ-05](api-design.md), [ARQ-06](ui-ux-design.md), [ARQ-07](security-design.md), [ARQ-08](project-structure.md), [ARQ-09](infrastructure-design.md) y [ARQ-10](architecture-review.md).
