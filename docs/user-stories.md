# SCR-02 — Historias de usuario y criterios de aceptación FCE–UMSS

**Estado: aprobado.** Se refinan los 21 elementos de [SCR-01](product-backlog.md) en 19 historias de usuario y 11 tareas técnicas. PB-01 a PB-10 tienen criterios detallados para preparar el entorno y entregar el primer recorrido vertical. PB-11 a PB-21 tienen criterios esenciales; los casos adicionales se refinarán antes de implementar cada elemento.

Se conservan el alcance de V1.0, los identificadores, prioridades y dependencias de SCR-01 y la arquitectura aprobada: 45 Must, seis módulos, 19 tablas, 24 operaciones HTTP y nueve vistas. Las pruebas son **previstas**, no ejecutadas. Cada elemento funcional aporta sus propias pruebas automatizadas; PB-10 y PB-20 las consolidan sin sustituirlas. No se asignan estimaciones ni sprints.

## Incremento 1 — Entorno local reproducible

### TT-001 · PB-01 — Preparar el entorno con Docker Compose

**Objetivo:** levantar web, API, MySQL 8.4 y S3 compatible desde el monorepo, con configuración reproducible en Windows y Linux.  
**Requisitos:** RNF-029–031, 036, 043, 046, 048, 051; DEC-012–018. **Dependencias:** ARQ-08 y ARQ-09 aprobadas.

**Criterios de aceptación**

1. Dado un entorno limpio con los prerrequisitos documentados, cuando se configure y arranque Compose, entonces web, API y dependencias quedan disponibles; el navegador usa el mismo origen y no necesita conectarse a MySQL ni a S3.
2. Dadas configuraciones locales separadas, cuando se reinicie el entorno de desarrollo o se cree uno de pruebas, entonces desarrollo conserva sus datos locales y pruebas usa recursos y datos sintéticos aislados.
3. Si falta configuración obligatoria, el proceso afectado informa el problema sin revelar secretos. Las imágenes y plantillas no contienen credenciales reales.
4. Los bloqueos y la compilación se verifican en Windows y Linux. Se registra la evaluación de Python 3.13 como candidato, sin darlo por adoptado de antemano.

**Pruebas previstas:** arranque limpio en ambos sistemas, reinicio, aislamiento, configuración incompleta y revisión de artefactos y secretos.

### TT-002 · PB-02 — Preparar migraciones y datos sintéticos

**Objetivo:** preparar y evolucionar la base mediante Alembic separado del arranque de la aplicación.  
**Requisitos:** RNF-033, 038, 046–047, 051; ARQ-04. **Dependencia:** PB-01.

**Criterios de aceptación**

1. Dada una base vacía, cuando se ejecuten las migraciones del incremento y la carga sintética, entonces el esquema y los datos quedan disponibles sin pasos manuales en MySQL.
2. Dada la revisión anterior, cuando se aplique la siguiente migración, entonces se conservan los datos compatibles y se alcanza la revisión esperada. Reiniciar la aplicación no vuelve a ejecutar migraciones.
3. Dado un esquema con las restricciones del incremento, cuando se prueben FK inválidas, `CHECK` o nulos no permitidos, entonces MySQL rechaza los casos correspondientes. Se verifica el tratamiento de fechas en UTC y texto UTF-8.

**Pruebas previstas:** migración desde cero y desde una revisión anterior en MySQL real; casos negativos por restricción. Se añaden casos conforme se incorporen tablas del modelo aprobado.

### TT-003 · PB-03 — Automatizar comprobaciones iniciales y CI

**Objetivo:** detectar fallos de compilación, empaquetado y conectividad antes de integrar cambios.  
**Requisitos:** RNF-036–038, 041–043, 048, 051; DEC-020. **Dependencias:** PB-01 y PB-02.

**Criterios de aceptación**

1. Dada una revisión limpia, cuando se ejecute CI, entonces se comprueban compilación, análisis estático, instalación de la rueda en un entorno limpio y conectividad con las dependencias de prueba.
2. Cuando falle un control, CI informa el fallo. Ese resultado por sí solo no demuestra que GitHub impida integrar el cambio. La comprobación automatizada de CI se verifica por separado del bloqueo de integración.
3. Verificar qué protecciones de rama o reglas y comprobaciones obligatorias permite el plan, la visibilidad y la configuración del repositorio de GitHub. Cuando estén disponibles, configurar los controles obligatorios y demostrar en una solicitud de cambio que GitHub impide integrarla si un control requerido falla o no se ha satisfecho. Si no puede configurarse o demostrarse, documentar la limitación y dejar pendiente el bloqueo automático de RNF-042.
4. Una solicitud de cambio no recibe secretos de despliegue. Las comprobaciones de conectividad no añaden operaciones al contrato del portal.

**Pruebas previstas:** ejecución válida y ejecuciones controladas con fallos de compilación, instalación o conectividad; comprobación separada de protecciones y del intento de integración con un control obligatorio fallido o pendiente.

### TT-004 · PB-04 — Documentar el arranque local

**Objetivo:** que otra persona pueda preparar y diagnosticar el entorno sin asistencia ni secretos compartidos.  
**Requisitos:** RNF-009, 032, 043, 051; MVP-CA10–11. **Dependencias:** PB-01 a PB-03.

**Criterios de aceptación:** siguiendo solo la guía se puede configurar, arrancar, migrar y ejecutar la comprobación inicial en Windows y Linux. La guía distingue los datos sintéticos y explica cómo diagnosticar configuración o servicios no disponibles sin pedir credenciales reales.

**Pruebas previstas:** recorrido de la guía desde una copia limpia en los dos sistemas.

## Incremento 2 — Acceso, borrador, publicación y detalle público

### TT-005 · PB-05 — Registrar acciones relevantes con AU-01

**Objetivo:** atribuir acciones relevantes sin exponer secretos y conservar su atomicidad.  
**Requisitos:** RF-078; RNF-010, 050, 052. **Dependencia:** PB-02.

**Criterios de aceptación**

1. Dada una acción relevante confirmada, cuando el caso de uso invoca AU-01, entonces queda un único registro con acción, actor, recurso, instante UTC y contexto mínimo permitido.
2. Si falla el registro de una acción que debe ser atómica, no se confirma el cambio asociado. Un fallo o caso sin cambio que no deba auditarse no genera un registro ficticio.
3. No se incluyen contraseñas, tokens, binarios ni copias de fuentes privadas. AU-01 permanece interno, sin vista ni operación HTTP.

**Pruebas previstas:** integración con MySQL, fallo de escritura de auditoría, ausencia de secretos y pruebas por cada caso de uso que emite acciones. El soporte de PB-05 no agota RF-078.

### US-001 · PB-06 — Iniciar sesión en el panel

**Historia:** Como administrador central, quiero iniciar sesión de forma segura, para acceder a las funciones editoriales que tengo autorizadas.  
**Requisitos:** RF-001; RN-002–005, 007; RNF-002–006, 009; ARQ-10 I-02. **Dependencias:** PB-02 y PB-05.

**Criterios de aceptación**

1. Dada una cuenta activa aprovisionada por el procedimiento restringido, cuando A1 obtiene la prueba previa con ID-01 y envía credenciales válidas a ID-02, entonces se crea una sesión nueva y se abre el listado editorial. La cookie es `Secure`, `HttpOnly`, `SameSite=Lax`, sin `Domain`; el token de sesión no aparece en JSON ni registros.
2. Dada una cuenta inexistente, inactiva o no habilitada, o una contraseña incorrecta, cuando se intenta iniciar sesión, entonces se devuelve el mismo `401` genérico y no se crea una sesión. Un CSRF inválido o un origen no autorizado se rechaza; al superar el límite se devuelve `429`.
3. Dada una sesión válida, cuando el marco consulta ID-03, entonces recibe identidad y capacidades vigentes sin renovar la actividad. En el límite absoluto o por inactividad, el servidor rechaza la sesión con `401` y la interfaz pide autenticarse de nuevo.
4. El aprovisionamiento inicial usa Argon2id y una identidad operativa separada; el alcance global es implícito. Carecer de una capacidad impide la operación aunque la interfaz haya mostrado el control.

**Pruebas previstas:** unidad con reloj controlado, integración de ID-01–03 y aprovisionamiento, E2E de login y acceso; comprobación de cookie, límites y ausencia de secretos.

### US-002 · PB-06 — Cerrar sesión

**Historia:** Como administrador central, quiero cerrar mi sesión, para dejar de autorizar acciones desde el navegador que estaba usando.  
**Requisitos:** RF-002; RN-002, 004–005; RNF-003–005. **Dependencias:** PB-02 y PB-05; US-001.

**Criterios de aceptación**

1. Dada una sesión válida, cuando se cierra desde el origen autorizado con la prueba CSRF aplicable, entonces ID-04 devuelve `204`, revoca la sesión presentada y limpia la cookie. Una nueva solicitud protegida con la sesión anterior no se autoriza.
2. Si falta la prueba aplicable a una sesión válida, la solicitud devuelve `403` sin revocarla. Si ya no hay una sesión válida que revocar, repetir el cierre desde el origen autorizado devuelve `204`.
3. Una cuenta desactivada y reactivada no recupera sesiones revocadas. Una operación concurrente que se autorice después de la revocación debe comprobar la sesión vigente.

**Pruebas previstas:** integración de ID-04, cierre repetido, CSRF, revocación concurrente y E2E de retorno al panel tras cerrar.

### US-003 · PB-07 — Administrar los cuatro catálogos

**Historia:** Como administrador central, quiero crear, consultar y modificar carreras, tipos, categorías y destinatarios, para disponer de opciones de clasificación vigentes.  
**Requisitos:** RF-029–032; RN-047, 050–051; RNF-004, 010. **Dependencias:** PB-02, PB-05 y PB-06.

**Criterios de aceptación**

1. Dado cualquiera de los cuatro catálogos de A5, cuando un actor con `catalogos.gestionar` crea un elemento con nombre válido, entonces CA-02 devuelve `201`, el elemento nace activo y puede consultarse mediante CA-01/03 con permiso de lectura.
2. Dado un elemento existente y el ETag vigente de CA-03, cuando se modifica su etiqueta mediante CA-04, entonces cambia la etiqueta y se conserva su identidad y sus relaciones.
3. Un catálogo no admitido devuelve `404`; un nombre inválido devuelve `422`. Una mutación sin permiso o CSRF válido no cambia datos. CA-04 rechaza un ETag obsoleto con `412` y la ausencia de la precondición con `428`.

**Pruebas previstas:** integración parametrizada para los cuatro catálogos, pruebas de autorización y ETag, y recorrido E2E en A5.

### US-004 · PB-07 — Activar y desactivar opciones de catálogo

**Historia:** Como administrador central, quiero controlar qué opciones de clasificación siguen activas, para impedir nuevas asignaciones sin romper las existentes.  
**Requisitos:** RF-033; RN-048–050; RNF-004, 010. **Dependencias:** PB-02, PB-05 y PB-06; US-003. La integración editorial se verifica con PB-08 y la pública con PB-13.

**Criterios de aceptación**

1. Dado un elemento activo, cuando se confirma su desactivación con permiso y ETag vigente, entonces se quita de las opciones para nuevas asignaciones, pero el registro y sus referencias se conservan. Reactivarlo permite volver a seleccionarlo.
2. Dada una asignación previa a un elemento ya inactivo, cuando se edita otro dato de la publicación, entonces la referencia existente puede conservarse. Incorporarla como asignación nueva se rechaza.
3. Cancelar la confirmación o recibir un conflicto de versión no altera el elemento.

**Pruebas previstas:** integración de CA-04 y referencias existentes; pruebas con el editor en PB-08 y con filtros públicos en PB-13.

### US-005 · PB-08 — Crear y guardar un borrador privado

**Historia:** Como administrador central, quiero guardar una publicación incompleta, para continuar el trabajo más tarde sin hacerla visible.  
**Requisitos:** RF-008, 010, 025; RN-009, 011, 017, 021–022, 032; RNF-004–005, 010; ARQ-10 I-02. **Dependencias:** PB-05 a PB-07.

**Criterios de aceptación**

1. Dado un actor con `publicaciones.crear` y un título no vacío, cuando guarda en A3 sin completar los campos obligatorios de publicación, entonces ED-02 devuelve `201`, crea un borrador con prioridad `normal`, asigna enlace único y abre A4. Si no se indica responsable, se usa el actor.
2. Dada una creación que designa a otra cuenta responsable, cuando el actor carece de `publicaciones.asignar_responsable`, entonces se deniega sin persistir un borrador. Con capacidad y cuenta válida, se admite según el contrato.
3. Si el título es inválido o se envían campos de solo lectura, la API rechaza el alta y la interfaz conserva las entradas válidas. Ante una respuesta ambigua, se consulta el recurso o listado antes de intentar otra alta; el `POST` no se reintenta automáticamente.
4. El borrador se puede retomar en el panel y no se entrega públicamente por su enlace al integrar PB-09.

**Pruebas previstas:** unidad de validación, integración de ED-02 con y sin capacidad, persistencia y E2E A3→A4; prueba de privacidad con PU-03.

### US-006 · PB-08 — Retomar y editar una publicación

**Historia:** Como administrador central, quiero recuperar mi trabajo y guardar cambios sin pisar otra edición, para mantener el contenido correcto.  
**Requisitos:** RF-009; contribuye a RF-010 y RF-027; RN-017–018, 021–022; RNF-004–005, 010. **Dependencias:** PB-05 a PB-07; US-005. PB-09 integra la edición de vigentes y la evaluación de estado efectivo; PB-11 completa el ciclo y la gestión del vencimiento.

**Criterios de aceptación**

1. Dado un borrador, cuando se localiza en A2, se lee en A4 y se guarda con `publicaciones.editar` y el ETag de ED-03, entonces ED-04 conserva el estado privado y los campos omitidos, devuelve la versión confirmada y registra el cambio relevante.
2. Dada una publicación **efectivamente vigente**, cuando se solicita una edición ordinaria con `publicaciones.editar`, permiso sobre el recurso, CSRF válido y ETag vigente, entonces ED-04 comprueba permisos, estado y versión bajo bloqueo y valida el agregado completo, incluida una fuente válida. Un cambio efectivo actualiza la fecha de última modificación y conserva el enlace y la primera fecha de publicación. Un guardado sin cambios no altera la fecha ni duplica auditoría. Cambiar la prioridad o asignar a otro responsable exige además la capacidad correspondiente; PB-11 aplica `publicaciones.archivar` si se cambia efectivamente el vencimiento de una vigente.
3. Dada una publicación cuyo vencimiento ya se alcanzó, cuando se intenta una edición ordinaria, entonces se rechaza por estado efectivo histórico, aunque MySQL aún la registre como vigente y el disparador no se haya ejecutado. Con la versión actual y los demás controles satisfechos, el conflicto de estado se informa con `409`; no se modifican contenido, fechas ni enlace.
4. Dadas dos ediciones con el mismo ETag, cuando una ya se confirmó, entonces la otra recibe `412` y no sobrescribe datos. A4 conserva los cambios locales en memoria y permite compararlos con la versión actual; no fuerza la escritura.
5. Sin `If-Match` se devuelve `428`; un comodín, etiqueta débil o lista se rechaza con `400`. Sin permiso o con CSRF inválido no hay escritura ni efectos parciales.

**Pruebas previstas:** integración concurrente de ED-01/03/04, precondiciones y E2E de recuperación de conflicto. Con PB-09, probar edición válida de una vigente, pérdida de la última fuente, rechazo de edición efectiva histórica con reloj controlado y disparador detenido, preservación de enlace y fecha original y actualización solo ante cambios efectivos.

### US-007 · PB-08 — Clasificar y registrar fuentes internas

**Historia:** Como administrador central, quiero clasificar una publicación y registrar su respaldo, para que pueda encontrarse y se conozca el origen de la información.  
**Requisitos:** RF-018–022, 024; RN-010, 012–016, 048–049; RNF-004, 050. **Dependencias:** PB-05 a PB-07; US-005 y US-006. Las fuentes documentales se completan con PB-14 y PB-15.

**Criterios de aceptación**

1. Dado un borrador, cuando se seleccionan tipo, alcance, carreras, destinatarios y categorías permitidos y se agregan palabras clave, entonces el editor recupera las asociaciones guardadas. Se pueden registrar fuente textual y localizador permitido sin que el servidor visite el localizador.
2. Dada una publicación lista para validar, cuando se evalúa la clasificación, entonces alcance universitario admite cero carreras, facultativo admite cero o más y carrera exige exactamente una. Una asignación nueva a un elemento inactivo se rechaza; una referencia conservada no se pierde.
3. Dadas fuentes internas, cuando se consulta el detalle público, entonces no aparecen sus registros ni localizadores internos. La ausencia de una fuente válida puede tolerarse al guardar un borrador, pero impide publicar.

**Pruebas previstas:** unidad de cardinalidades y fuentes, integración de asociaciones y privacidad; con PB-15, fuente documental con y sin permiso de consulta.

### US-008 · PB-09 — Publicar de inmediato

**Historia:** Como administrador central, quiero publicar un borrador válido, para que el aviso esté disponible de inmediato para el público.  
**Requisitos:** RF-012; contribuye a RF-016; RN-009–017, 021–022, 024, 028; RNF-004–005, 010, 047. **Dependencia:** PB-08.

**Criterios de aceptación**

1. Dado un borrador con título, resumen, cuerpo, tipo, alcance, carreras válidas según el alcance, responsable y al menos una fuente válida, cuando un actor con `publicaciones.publicar` confirma ED-04 con el ETag vigente, entonces queda publicado, con primera fecha en UTC, el mismo enlace y auditoría confirmada. No se exige una imagen.
2. Si falta un requisito del agregado o el vencimiento indicado no es posterior a la primera publicación, entonces se rechaza sin hacer visible el borrador. Un vencimiento omitido no impide publicar.
3. Si el estado efectivo no admite la transición, el actor carece del permiso, falla CSRF o la versión es obsoleta, no se publica ni se confirma auditoría de publicación exitosa.
4. Si hay cambios locales sin guardar, A4 pide guardarlos o descartarlos antes de publicar y solo muestra el éxito tras la confirmación del servidor.

**Pruebas previstas:** unidad de transiciones y fechas; integración de faltantes, permisos, `If-Match` y auditoría; E2E de borrador a publicado.

### US-009 · PB-09 — Consultar el detalle y sus fechas

**Historia:** Como visitante, quiero abrir una publicación y ver sus fechas, para saber qué se comunicó y si se actualizó.  
**Requisitos:** RF-027, 045; contribuye a RF-009 y RF-016; RN-001, 017–018, 022, 024–028; RNF-005, 047, 049–050. **Dependencia:** PB-08; US-008 habilita el caso recién publicado.

**Criterios de aceptación**

1. Dada una publicación elegible, cuando un visitante abre el enlace permanente sin iniciar sesión, entonces P3 presenta el contenido completo sanitizado, la clasificación y la fecha original. Si hay una modificación posterior a la publicación, muestra también la actualización.
2. Dada una edición ordinaria efectiva de una vigente, confirmada con `publicaciones.editar`, permisos por recurso y adicionales aplicables, CSRF válido, ETag vigente y agregado válido según US-006, cuando el visitante vuelve a consultar P3, entonces ve el contenido y la fecha de actualización confirmados. El enlace y la primera fecha de publicación permanecen iguales. Una edición denegada, fallida o sin cambios no genera una nueva fecha visible.
3. Dada una publicación con vencimiento, cuando el reloj UTC alcanza ese instante, entonces el estado efectivo es histórico aunque aún figure vigente en persistencia. El detalle sigue consultable por el mismo enlace. ED-04 rechaza la edición ordinaria con ese estado efectivo aunque el disparador de PB-11 no haya corrido; la edición rechazada no modifica el detalle ni su fecha.
4. Dado un enlace inexistente, de un borrador o de una retirada, cuando PU-03 lo recibe, entonces devuelve el mismo `404` público. Una cookie administrativa no amplía la respuesta.
5. Dado contenido editorial con formato, cuando se genera el detalle, entonces solo se renderiza el HTML permitido. No se exponen fuentes internas, identificadores de cuenta ni procedencia protegida. La respuesta respeta `no-store`.

**Pruebas previstas:** integración PU-03 con reloj controlado antes, en y después del vencimiento; contraste entre edición vigente autorizada, sin cambios o rechazada por permiso, ETag o estado efectivo histórico; pruebas de sanitización y proyección; E2E del detalle anónimo. PB-15 y PB-16 agregan la parte documental y sus regresiones.

### TT-006 · PB-10 — Consolidar el primer recorrido

**Objetivo:** convertir las pruebas de los elementos anteriores en una regresión reproducible de extremo a extremo.  
**Requisitos:** RNF-037–042, 045; MVP-CA01–03, 05, 07, 09; ARQ-10 I-06. **Dependencias:** PB-03 y PB-05 a PB-09.

**Criterios de aceptación:** CI ejecuta el recorrido acceso → borrador privado → publicación → detalle público y registra el resultado. Se incluyen rechazos por permisos, CSRF, agregado incompleto y ETag obsoleto, el límite de vigencia y rechazo de edición histórica sin disparador, y la reversión ante fallo de AU-01. La suite usa datos sintéticos y conserva las pruebas individuales de cada historia.

**Pruebas previstas:** integración UI–API–MySQL, regresiones con reloj controlado y concurrencia, E2E y verificación del subconjunto OpenAPI entregado.

## Incremento 3 — Ciclo editorial y descubrimiento

### US-010 · PB-11 — Gestionar vigencia y archivo

**Historia:** Como administrador central, quiero fijar la vigencia o archivar una publicación, para que deje de aparecer como actual sin perder su enlace histórico.  
**Requisitos:** RF-015–016; RN-025–028, 037; RNF-004, 047. **Dependencias:** PB-05 y PB-09.

**Criterios esenciales:** una vigente con fecha posterior a la primera publicación se vuelve históricamente elegible al vencer, incluso si el proceso se retrasa; el disparador persiste la transición sin duplicarla. Archivar requiere `publicaciones.archivar`. Cambiar o quitar el vencimiento de una vigente exige esa capacidad además de edición; omitirlo o enviarlo sin cambio no. El histórico no admite edición ordinaria y conserva su enlace.

**Pruebas previstas:** reloj controlado, disparador repetido y concurrente, permisos de ED-04, detalle histórico y regresiones de portada, búsqueda y descarga con PB-12, PB-13 y PB-16.

### US-011 · PB-11 — Retirar una publicación

**Historia:** Como administrador central, quiero retirar una publicación, para cortar su acceso público conservando el registro editorial.  
**Requisitos:** RF-014; RN-027, 029, 037, 052; RNF-004, 010. **Dependencias:** PB-05 y PB-09.

**Criterios esenciales:** dada una vigente o histórica, al confirmar con `publicaciones.retirar` y ETag vigente se conserva el registro y PU-03 devuelve `404` público. Cancelar, carecer de permiso o usar una versión obsoleta no cambia el estado. Al integrar PB-12, PB-13 y PB-16, tampoco aparece en portada o búsqueda ni autoriza nuevas descargas por ese contexto.

**Pruebas previstas:** integración de transición, permiso y auditoría; E2E del enlace retirado y regresiones en resultados y descargas.

### US-012 · PB-12 — Cambiar la prioridad editorial

**Historia:** Como administrador central, quiero cambiar la prioridad de un aviso, para destacar información urgente o relevante.  
**Requisitos:** RF-017; RN-031–033; RNF-004, 010. **Dependencias:** PB-09 y PB-11.

**Criterios esenciales:** ED-02 crea con prioridad `normal`; A4/ED-04 permite cambiarla solo con `publicaciones.editar`, `publicaciones.priorizar` y ETag vigente. Una prioridad inválida o un permiso insuficiente no altera el aviso.

**Pruebas previstas:** integración de valores admitidos y rechazados, permisos y actualización de portada.

### US-013 · PB-12 — Ver los avisos en portada

**Historia:** Como visitante, quiero distinguir urgentes, destacados y recientes, para reconocer rápidamente los avisos que me interesan.  
**Requisitos:** RF-042–044; RN-034–037; RNF-023–028. **Dependencias:** PB-09 y PB-11; US-012 aporta cambios de prioridad.

**Criterios esenciales:** P1/PU-01 agrupa solo publicaciones efectivamente vigentes en el orden aprobado, sin duplicarlas. Si no hay urgentes, no se muestra su bloque. Históricas y retiradas no aparecen; una tarjeta sin imagen sigue siendo utilizable.

**Pruebas previstas:** unidad de agrupación, integración del estado efectivo y E2E de portada en móvil y escritorio.

### US-014 · PB-12 — Compartir una publicación

**Historia:** Como visitante, quiero compartir el enlace permanente de un aviso, para que otra persona pueda abrir su detalle.  
**Requisitos:** RF-049; RN-017, 024, 026–027; RNF-049; ARQ-10 I-04. **Dependencias:** PB-09 y PB-11.

**Criterios esenciales:** compartir usa la URL canónica del entorno y ofrece copiarla como alternativa. El enlace abre el detalle sin sesión mientras la publicación siga elegible; una retirada sigue denegada aunque la URL haya sido compartida.

**Pruebas previstas:** E2E de compartir o copiar, integración del origen canónico y validación del enlace tras retiro.

### US-015 · PB-13 — Buscar, filtrar y consultar el archivo

**Historia:** Como visitante, quiero combinar filtros y ordenar las publicaciones, para encontrar avisos vigentes e históricos.  
**Requisitos:** RF-048, 053–060; RN-025–027, 049, 052–053; RNF-015–016, 046–047. **Dependencias:** PB-07 a PB-09 y PB-11.

**Criterios esenciales:** P2/PU-02/05 admite palabras clave y filtros de carrera, tipo, categoría, destinatario, fechas y estado efectivo. Los valores de una dimensión son alternativas y las dimensiones se combinan. Archivo reutiliza P2 con estado histórico; se puede ordenar por fecha o por relevancia con consulta. El rango usa fechas civiles de Bolivia y fin exclusivo en API. Solo cuentan vigentes e históricas; sin coincidencias se devuelve `200` con lista vacía y un filtro inválido devuelve `422`. La URL conserva consulta, orden y paginación.

**Pruebas previstas:** integración con MySQL para coincidencias en español, filtros combinados, fechas límite, orden y paginación; E2E de Archivo y retorno a resultados.

## Incremento 4 — Repositorio, vínculos, imágenes y descarga

### US-016 · PB-14 — Gestionar documentos del repositorio

**Historia:** Como administrador central, quiero cargar y consultar documentos y corregir su procedencia o visibilidad, para reutilizarlos con controles de acceso.  
**Requisitos:** RF-034–036, 038; RN-038–040, 044–046; RNF-007–009, 048, 050, 052. **Dependencias:** PB-01, PB-02, PB-05 y PB-06.

**Criterios esenciales:** A6/DO-01–04 permite consultar el repositorio autorizado, cargar con procedencia y editar metadatos y visibilidad sin reemplazar el binario. La visibilidad inicial es privada. Solo se habilita el documento tras validar el archivo y confirmar registro y objeto. Tamaño o formato no admitidos, transferencia parcial, sesión inválida o fallo de S3 no producen un archivo utilizable. Un cambio a privado tiene efecto global sobre nuevas descargas públicas cuando se integra PB-16.

**Pruebas previstas:** integración MySQL–S3, tamaño y formato real, carga truncada, sesión revocada durante la carga y fallo parcial; E2E de carga, consulta y edición con ETag.

### US-017 · PB-15 — Vincular documentos y gestionar la imagen principal

**Historia:** Como administrador central, quiero reutilizar documentos y elegir o quitar la imagen principal, para completar publicaciones sin duplicar archivos ni cambiar su visibilidad.  
**Requisitos:** RF-037, 041; contribuye a RF-024, 027 y 078; RN-018, 041–046; RNF-007–008, 014; ARQ-10 I-01, I-03, I-05. **Dependencias:** PB-08, PB-09, PB-12 y PB-14. PB-16 no bloquea la gestión administrativa.

**Criterios esenciales:** DO-06/07 permite reutilizar un documento y designar como principal solo una imagen válida entre los adjuntos. Quitar la designación conserva el vínculo; quitar el vínculo elimina su designación sin borrar el archivo. Una fuente documental requiere permiso de consulta y no crea un adjunto. Un cambio efectivo de vínculos confirma fecha y AU-01 en la misma transacción; un guardado equivalente no los modifica. Permiso insuficiente, ETag obsoleto o imagen inválida no producen cambios parciales.

**Pruebas previstas:** integración de DO-06/07, asociación múltiple, fuente sin vínculo, conflicto y fallo de auditoría; E2E administrativo sin PU-04 ni DO-05. La exposición pública se verifica en US-018.

### US-018 · PB-16 — Descargar archivos del portal

**Historia:** Como visitante, quiero descargar un archivo publicado junto a un aviso, para consultar el documento autorizado en ese contexto.  
**Requisitos:** RF-039; completa la exposición pública de RF-041 y contribuye a RF-014 y RF-045; RN-027, 039–042; RNF-008, 048; ARQ-10 C-01, M-01. **Dependencias:** PB-11, PB-14 y PB-15.

**Criterios esenciales**

- Dada una publicación elegible, un vínculo existente y un documento público, cuando se solicita PU-04, entonces se comprueban juntas esas condiciones en MySQL primario antes de abrir S3. Se sirve por el portal con `no-store`, sin URL directa ni optimizador que conserve copias.
- Dado un archivo privado, inexistente, usado solo como fuente o sin vínculo elegible, entonces se devuelve el mismo `404`. Una imagen que pierde solo su designación desaparece de portada y detalle; puede seguir disponible como adjunto si conserva un vínculo autorizado.
- Si una revocación se confirma antes del punto de decisión, la nueva solicitud se deniega. Si se confirma después, la transferencia ya autorizada puede terminar sin mantener abierta la transacción. Un reintento comprueba permisos de nuevo. Otro vínculo puede seguir funcionando si conserva su autorización.

**Pruebas previstas:** integración concurrente de retiro, privatización y desvinculación antes y después de autorizar; E2E de imagen, descarga, reintento y navegación de retorno sin contenido revocado.

### US-019 · PB-16 — Descargar un archivo desde el repositorio

**Historia:** Como administrador central, quiero descargar desde el repositorio un archivo que tengo autorizado, para revisarlo sin hacerlo público.  
**Requisitos:** RF-039, compartido con US-018; RN-039–040; RNF-003–004, 008; ARQ-10 C-01. **Dependencias:** PB-11, PB-14 y PB-15.

**Criterios esenciales:** DO-05 decide con cuenta, sesión, capacidad y recurso vigentes en una transacción breve que termina antes de abrir S3. Sin sesión válida se rechaza; una denegación sobre un recurso protegido no revela su existencia. La descarga administrativa no habilita acceso público. Si se revoca la sesión después de autorizar, el flujo en curso puede terminar, pero un nuevo intento se comprueba de nuevo.

**Pruebas previstas:** integración con archivo privado autorizado y denegado, expiración y revocación concurrente; E2E desde A6.

## Incremento 5 — Validación y entrega demostrativa

| Tarea · PB | Objetivo y requisitos | Dependencias | Criterios esenciales y pruebas previstas |
|---|---|---|---|
| **TT-007 · PB-17 — Staging y despliegue por digest** | Reproducir la demostración con HTTPS y aislamiento. RNF-001, 009, 033, 035–036, 041–043, 048; MVP-CA10; ARQ-10 I-04. | PB-01–03 y PB-10; proveedor y presupuesto confirmados. | Registrar los digests de web, API y migración de una revisión; ejecutar la migración una vez con identidad separada. Verificar origen canónico en ejecución, aislamiento y reversión compatible. **Pruebas:** despliegue y reversión en staging, flujos HTTPS y separación de secretos. Railway y DigitalOcean siguen siendo candidatos. |
| **TT-008 · PB-18 — Copias y recuperación segura** | Recuperar MySQL y S3 sin reactivar permisos ni reutilizar identificadores. RNF-018–022, 048, 052; ARQ-10 C-02. | PB-11 y PB-14–17. | El punto base es el **último conjunto diario completo y verificado**, restaurado en aislamiento. Solo se avanza a un punto posterior si hay evidencia continua suficiente y se pueden recuperar y verificar todas las versiones exactas requeridas. Tras reproducir cambios, volver a inventariar y verificar clave, tamaño y huella, incluidas altas posteriores. Conciliar retiros y visibilidad aunque no se avance el punto, revocar sesiones recuperadas, invalidar CSRF y proteger IDs y enlaces con evidencia externa. Si falta evidencia, no reabrir el alcance afectado. **Pruebas:** restauración cronometrada del conjunto base, retención ≥ 30 días, versión incorrecta bajo la misma clave, altas posteriores, IDs ausentes, revocaciones y brechas; medir RPO ≤ 24 h y RTO ≤ 4 h. |
| **TT-009 · PB-19 — Observabilidad de staging** | Detectar degradaciones y comprobar la respuesta operativa. RNF-017, 050, 052–055. | PB-11 y PB-17–18. | Sondas, errores, consumo, vencimientos y respaldos tienen señales comprobables y alertas con responsable. Los registros no exponen datos sensibles. **Pruebas:** fallos controlados de servicio, tareas y respaldo; revisar alertas y redacción de datos sensibles. El 99,5 % mensual sigue siendo objetivo de producción. |
| **TT-010 · PB-20 — Consolidar la validación del MVP** | Reunir evidencia de funcionalidad, contrato, seguridad y calidad. RNF-011–016, 023–028, 037–045; MVP-CA07–09, 12; ARQ-10 I-06. | PB-10–17. | Trazar los 45 Must a resultados; verificar las 24 operaciones contra OpenAPI y recorridos de las nueve vistas. Evaluar Safari y los demás navegadores objetivo, WCAG 2.2 AA y cobertura inicial del 80 % en lógica de negocio. Medir LCP p75 ≤ 2,5 s, API p95 < 500 ms y la prueba objetivo de 100 usuarios concurrentes bajo condiciones acordadas. Clasificar la evidencia según la regla de aceptación bajo esta tabla. **Pruebas:** regresión integrada, accesibilidad automatizada y manual, y carga representativa. La consolidación no sustituye las pruebas de cada elemento. |
| **TT-011 · PB-21 — Documentar demostración y operación** | Permitir repetir la entrega y revisar su evidencia. RNF-032, 045, 051–054; MVP-CA10–12; DEP-13. | PB-04 y PB-17–20. | Las guías cubren instalación, contrato, demostración con datos ficticios, despliegue, reversión y recuperación. Distinguen resultados obtenidos, limitaciones y autorización institucional pendiente. **Pruebas:** revisión documental y recorrido de la demostración siguiendo solo la guía. |

**Regla de aceptación de TT-010:** un criterio está **satisfecho** cuando la prueba o medición aplicable, realizada en las condiciones acordadas, demuestra el comportamiento o umbral aprobado. Está **incumplido** si la evidencia válida demuestra que no se alcanza. Está **pendiente** si no se ejecutó la comprobación, las condiciones no son comparables o la evidencia es insuficiente. Registrar un resultado no acredita por sí solo el objetivo. Los criterios obligatorios incumplidos o pendientes no se presentan como superados en la aceptación del MVP.

## Trazabilidad y condiciones de cumplimiento

### Asignación primaria de los 45 Must

| PB | Historia o tarea primaria · RF | Total |
|---|---|---:|
| PB-05 | TT-005 · RF-078 | 1 |
| PB-06 | US-001 · RF-001; US-002 · RF-002 | 2 |
| PB-07 | US-003 · RF-029–032; US-004 · RF-033 | 5 |
| PB-08 | US-005 · RF-008, 010, 025; US-006 · RF-009; US-007 · RF-018–022, 024 | 10 |
| PB-09 | US-008 · RF-012; US-009 · RF-027, 045 | 3 |
| PB-11 | US-010 · RF-015–016; US-011 · RF-014 | 3 |
| PB-12 | US-012 · RF-017; US-013 · RF-042–044; US-014 · RF-049 | 5 |
| PB-13 | US-015 · RF-048, 053–060 | 9 |
| PB-14 | US-016 · RF-034–036, 038 | 4 |
| PB-15 | US-017 · RF-037, 041 | 2 |
| PB-16 | US-018 · RF-039; US-019 cubre la variante administrativa del mismo RF | 1 |
| **Total** | **Sin omisiones ni duplicaciones en la asignación primaria de SCR-01** | **45** |

### Cobertura parcial frente a cumplimiento completo

La columna «Cobertura parcial» indica qué podrá acreditarse al cerrar un elemento; no describe un estado ya alcanzado. El cumplimiento completo exige pruebas aprobadas para la asignación primaria y sus integraciones aplicables. Los demás Must se verifican en su elemento primario con los prerrequisitos indicados.

| RF | Cobertura parcial | Evidencia que completa el requisito |
|---|---|---|
| RF-008–009, 012 | Crear y editar el borrador en PB-08. | PB-09 verifica publicar, editar una vigente y consultar su detalle, con rechazo de edición ordinaria según el estado efectivo sin esperar al disparador. PB-11 completa y prueba las restricciones del ciclo y la gestión del vencimiento. |
| RF-014–016 | PB-09 ya comprueba vigencia y elegibilidad; PB-11 entrega transiciones y automatización. | PB-12/13 verifican portada, búsqueda e histórico; PB-16 comprueba la elegibilidad documental y que el retiro corte nuevas descargas. |
| RF-024 | Registrar fuentes textuales o localizadores permitidos en PB-08. | PB-14/15 incorporan la fuente documental autorizada; PB-16 comprueba que una fuente sola no concede descarga. |
| RF-027 | Mostrar en P3 la actualización de una edición ordinaria. | PB-12 conserva las fechas en la proyección de portada; PB-15 verifica que DO-07 actualiza la fecha cuando hay cambio efectivo. |
| RF-033 | Activar y desactivar desde A5. | PB-08 rechaza nuevas asignaciones a inactivos y conserva las existentes; PB-13 verifica que las referencias elegibles sigan resolviéndose. |
| RF-039, 041, 045 | PB-09 entrega detalle editorial y PB-15 verifica gestión de vínculos e imagen en administración. | PB-16 verifica las descargas pública y administrativa y la exposición autorizada en portada y detalle. **PB-15 puede cerrarse sin PB-16; PB-16 depende de PB-15.** |
| RF-078 | PB-05 entrega el mecanismo AU-01 y su atomicidad base. | PB-06–09, PB-11–12 y PB-14–15 aportan la evidencia de las acciones relevantes que habilitan. |

## Referencias de revisión

- **Producto y requisitos:** [visión](product-vision.md), [línea base](requirements-baseline.md), [decisiones](decision-log.md), [RF](functional-requirements.md), [RNF](non-functional-requirements.md), [reglas de negocio](business-rules.md), [alcance del MVP](mvp-scope.md), [riesgos y dependencias](risk-register.md) y [Product Backlog](product-backlog.md).
- **Arquitectura aprobada:** [ARQ-01](architecture.md), [ARQ-02](module-design.md), [ARQ-03](data-model.md), [ARQ-04](data-dictionary.md), [ARQ-05](api-design.md), [ARQ-06](ui-ux-design.md), [ARQ-07](security-design.md), [ARQ-08](project-structure.md), [ARQ-09](infrastructure-design.md) y [ARQ-10](architecture-review.md).
