# ARQ-07 — Autenticación, autorización y seguridad del portal FCE–UMSS

**Estado:** diseño aprobado para V1.0. Los valores iniciales y los controles que dependen del entorno se validarán durante la implementación antes de su uso institucional.

## 1. Decisiones y compatibilidad

- Se mantiene la administración centralizada, el acceso público sin cuenta y la autorización por recurso en FastAPI. Se conservan **19 tablas, 19 claves foráneas, 24 operaciones HTTP y el contrato interno AU-01**. No se incorporan JWT, OAuth, rutas de gestión de cuentas, tablas ni servicios adicionales.
- **Cambio originado durante la revisión de seguridad ARQ-07:** `sesion.ultima_actividad_en` se incorpora como `DATETIME(6)` obligatorio, en UTC, con valor inicial fijado por el backend igual a `creada_en` y sin valor predeterminado en MySQL. El [modelo lógico](data-model.md) y el [diccionario físico](data-dictionary.md) registran este ajuste. No cambia ninguna clave.
- Se aprueban la expiración absoluta y por inactividad en servidor, la revocación al desactivar una cuenta, cambiar su contraseña o incrementar sus privilegios, y la exigencia de `publicaciones.archivar` para modificar el vencimiento de una vigente.
- Se deniega el acceso público a documentos fuera del contexto de una publicación públicamente accesible en la que estén vinculados. DO-05 sigue siendo la descarga administrativa autorizada del repositorio, no una excepción pública.
- La condición de ED-04 sobre `publicaciones.archivar` está recogida en [ARQ-05 §2.3](api-design.md#23-administrativo--publicaciones-be-02), sin cambiar ruta, método ni esquemas. `SesionVista.expira_en` representa el límite absoluto: la sesión puede terminar antes por inactividad o revocación. `ultima_actividad_en` es interna y no se expone.

## 2. Modelo de amenazas

**Activos:** cuentas y sesiones; borradores y publicaciones retiradas; archivos, fuentes y metadatos confidenciales; integridad editorial; auditoría, secretos y respaldos.

**Fronteras de confianza:** navegador → entrada HTTPS → Next.js y FastAPI → MySQL y S3. React presenta las acciones disponibles; no concede permisos. FastAPI comprueba identidad, autorización e invariantes. MySQL aporta transacciones y restricciones; S3 conserva binarios privados. Los accesos operativos y las copias de seguridad tienen credenciales propias.

| Amenaza | Impacto | Control principal |
|---|---|---|
| Intentos repetidos, credenciales comprometidas o agotamiento de Argon2id | Suplantación o indisponibilidad del panel. | Argon2id, mensajes genéricos, límites por origen e identificador y presupuesto de verificaciones concurrentes. |
| Fijación, robo o reutilización de sesiones | Uso de una sesión anterior, inactiva o revocada. | Token nuevo al autenticar, cookies seguras, vencimientos en servidor y revocación sobre datos vigentes. |
| Acceso indebido o escalamiento | Lectura de borradores, cambios editoriales o descargas no autorizadas. | Denegación por defecto, capacidad y contexto de recurso, comprobados de nuevo bajo bloqueo en escrituras. |
| CSRF, XSS e inyección SQL | Mutaciones no consentidas, contenido activo o acceso a datos. | Origen y token CSRF, Markdown restringido, sanitización HTML, esquemas estrictos y consultas parametrizadas. |
| Carga maliciosa, documentos privados o fugas por caché | Exposición, ejecución de contenido activo o saturación. | Validación previa a habilitar archivos, S3 privado, descargas mediadas, proyección permitida y `no-store`. |
| Concurrencia o fallos MySQL–S3 | Acciones parciales, revocaciones ineficaces o pérdida de archivos. | Orden de bloqueo de ARQ-04, etiquetas fuertes, auditoría transaccional, reconciliación y recuperación coordinada. |
| Exposición de secretos o manipulación de auditoría | Acceso entre entornos o pérdida de trazabilidad. | Menor privilegio, secretos separados, registros restringidos y pruebas de rotación y restauración. |

Los riesgos prioritarios corresponden a RSK-05, RSK-07 y RSK-11 del [registro de riesgos](risk-register.md). Comprometer al administrador central sigue teniendo un impacto elevado; la recuperación operativa y la revocación deben poder ejecutarse sin depender de que el panel esté disponible.

## 3. Autenticación y aprovisionamiento

1. **Preparar e iniciar.** ID-01 emite una prueba CSRF previa, sin crear una sesión administrativa. ID-02 valida origen, prueba y límites antes de Argon2id. Una cuenta inexistente, inactiva, no habilitada o con credencial incorrecta recibe el mismo `401` externo. Para un identificador inexistente se realiza una verificación de coste comparable cuando la solicitud ha superado los límites de entrada.
2. **Emitir sesión.** BE-01 vuelve a verificar bajo bloqueo que la cuenta esté activa, el rol esté habilitado y la credencial comprobada siga siendo la vigente. Genera una sesión nueva, inicializa sus fechas y solo devuelve la cookie después de confirmar. La prueba previa se elimina del navegador y nunca se trata como sesión autenticada.
3. **Cerrar.** ID-04 revoca la sesión presentada y elimina la cookie con el mismo alcance. Un cierre repetido desde el origen autorizado devuelve `204` cuando ya no queda una sesión válida que revocar. Si existe una sesión que revocar, debe pasar CSRF.

**Contraseñas.** `cuenta.credencial_protegida` conserva la representación de Argon2id, con sal individual y parámetros gestionados por una biblioteca establecida. OWASP propone como punto de partida **19 MiB, 2 iteraciones y paralelismo 1**; el coste definitivo se fija con mediciones de memoria, latencia y concurrencia en el entorno elegido. Se acepta una contraseña larga y única, pegado y gestores de contraseñas, sin recortarla o normalizarla silenciosamente. No se registran contraseñas ni sus verificadores.

**Administrador inicial.** Aprovisionar mediante una operación restringida del despliegue: crear la cuenta, establecer su credencial y asignación autorizada, y activarla solo cuando estén completas. Introducir el secreto por un canal autorizado y sin eco; no usar argumentos visibles, datos de ejemplo ni credenciales predefinidas. Separar los privilegios de aprovisionamiento de la identidad habitual de la aplicación. En V1.0, cualquier cambio de contraseña o recuperación excepcional es un procedimiento operativo autorizado, con verificación de identidad y revocación; no añade una pantalla ni un endpoint.

**Perfil del administrador central (ARQ-10, I-02).** La asignación inicial tiene alcance global implícito y concede las capacidades existentes de V1.0: `publicaciones.leer`, `publicaciones.crear`, `publicaciones.editar`, `publicaciones.priorizar`, `publicaciones.asignar_responsable`, `publicaciones.publicar`, `publicaciones.archivar`, `publicaciones.retirar`; `catalogos.leer`, `catalogos.gestionar`; `documentos.leer`, `documentos.cargar`, `documentos.editar`, `documentos.descargar` y `documentos.vincular`. Estos permisos no sustituyen las verificaciones por recurso. Una capacidad no concedida se deniega; no se persiste alcance por unidad.

**Límites.** El ingreso HTTPS limita volumen por origen de red y BE-01 aplica un presupuesto adicional por identificador canónico, existe o no la cuenta, y limita verificaciones Argon2id simultáneas. Usar ventanas y demoras acotadas; si se supera el presupuesto, responder `429` con `Retry-After` cuando se conozca. No usar un bloqueo permanente que impida el acceso al único administrador. Antes de operar con varios procesos o réplicas, validar el límite total; un contador local por proceso no acredita protección global. Cualquier servicio adicional de coordinación requiere aprobación.

## 4. Gestión de sesiones y CSRF

| Control | Diseño |
|---|---|
| **Token opaco** | Generar 32 bytes aleatorios con un generador criptográfico. Guardar solo el verificador SHA-256 en `sesion.verificador_sesion`; el `sesion_id` no autentica. SHA-256 se aplica al token aleatorio, no a la contraseña. Nunca enviar el token por URL, JSON, logs o almacenamiento persistente del navegador. |
| **Cookie** | Nombre propuesto `__Host-fce-sesion`, `Secure`, `HttpOnly`, `SameSite=Lax`, `Path=/` y sin `Domain`. El plazo del navegador no supera el límite absoluto; una cookie presente no acredita vigencia. Un login nuevo emite un token nuevo, independiente de cualquier prueba previa. |
| **Vencimiento absoluto** | Valor inicial **8 horas** desde `creada_en`, persistido en `expira_en` e inmutable durante la sesión. Cubre una jornada editorial sin permitir que el uso continuo prolongue indefinidamente una sesión. |
| **Vencimiento por inactividad** | Valor inicial **30 minutos** desde `ultima_actividad_en`. Limita la exposición de una sesión abandonada y deja margen para redactar. Validar ambos plazos con usuarios y con mediciones de carga; 8 h y 30 min son valores iniciales, no resultados medidos. |
| **Límite efectivo** | El servidor acepta la sesión solo mientras su reloj UTC sea estrictamente anterior al menor de `expira_en` y `ultima_actividad_en` más el plazo de inactividad. En el instante de cualquiera de los dos límites se rechaza. React no determina la vigencia. Si un cambio de configuración puede extender la vida de sesiones existentes, revocarlas antes de aplicar la política nueva. |
| **Actividad válida** | Registrar operaciones editoriales, de catálogos o de repositorio autorizadas y exitosas. La consulta de sesión ID-03, la emisión de CSRF ID-01, las rutas públicas, sondeos, precargas y solicitudes fallidas no renuevan la actividad. El panel no ejecuta en segundo plano las operaciones que sí renuevan. |
| **Orden y concurrencia** | Usar el orden de ARQ-04: cuenta → sesión → recurso. Releer vigencia, revocación y permisos con datos confirmados y reloj actual, después de esperar los bloqueos. La actividad no retrocede ni supera el límite absoluto y no revive sesiones vencidas. Una escritura autorizada actualiza actividad al confirmar. En DO-05, confirmar la actividad en la transacción breve de autorización y terminarla antes de abrir S3; si falla, no iniciar la descarga. En una carga, revalidar al confirmar el registro sin sostener bloqueos durante la transferencia. |
| **Revocación** | Cerrar revoca la sesión presentada. Desactivar, cambiar una contraseña o aumentar privilegios revoca todas las sesiones anteriores de las cuentas afectadas, incluidas las vencidas que sigan almacenadas y no estén revocadas. Se conserva la fecha de las ya revocadas. Para cambios en MySQL, confirmar cambio y revocación en la misma transacción bajo bloqueo de cuenta. Reactivar no limpia revocaciones; un incremento exige otro login. |

Si una versión de la política del backend concede nuevas capacidades a un rol, identificar las cuentas afectadas y revocar sus sesiones en un despliegue coordinado **antes de admitir tráfico con la política ampliada**. No operar simultáneamente instancias con políticas inconsistentes. La autorización consulta datos vigentes sin confiar en una caché o réplica atrasada.

**CSRF.** Las mutaciones administrativas verifican el origen exacto y `X-CSRF-Token`. La prueba previa al login se liga a una cookie breve; la autenticada se liga a la sesión, con propósitos y vencimientos separados mediante una biblioteca establecida. No es otra credencial de sesión ni exige campos adicionales en MySQL. El token autenticado no puede durar más que el límite efectivo de la sesión y su renovación no amplía la actividad. Se rechazan orígenes inesperados o `null`. En ID-01, un `GET` puede no incluir `Origin`: se aceptarán únicamente señales de navegador coherentes con el origen esperado, verificadas en los navegadores objetivo. `SameSite` es una defensa adicional; se mantienen pendientes biblioteca, vida de la prueba y compatibilidad comprobada.

## 5. Autorización y matriz de las 24 operaciones

BE-01 resuelve el actor y sus capacidades actuales a partir de `cuenta`, `rol` y `asignacion_rol` más la política del backend. Una cuenta sin asignación, un rol desconocido, una capacidad ausente o un contexto no acreditado se **deniegan por defecto**. El alcance institucional global del administrador no convierte el alcance editorial de una publicación en permiso.

Las rutas se muestran sin `/api/v1`. Las mutaciones administrativas aplican los controles de origen y CSRF de ARQ-05. ED-04, CA-04, DO-04 y DO-07 exigen una etiqueta fuerte de su propia representación y la revalidan bajo bloqueo; no se acepta el comodín. La etiqueta no concede acceso.

| Operación | Permiso | Verificación por recurso o contexto |
|---|---|---|
| **PU-01 · `GET /publico/portada`** | Anónimo | Bloques públicos elegibles; la cookie no amplía la proyección. |
| **PU-02 · `GET /publico/publicaciones`** | Anónimo | Vigentes e históricas antes de contar, ordenar o paginar. |
| **PU-03 · `GET /publico/publicaciones/{enlace}`** | Anónimo | Detalle públicamente accesible; `404` uniforme en otro caso. |
| **PU-04 · `GET /publico/publicaciones/{enlace}/documentos/{documento_id}/contenido`** | Anónimo, sujeto al contexto | Publicación elegible, vínculo existente y documento público. Una fuente o designación principal no concede acceso por sí sola. |
| **PU-05 · `GET /publico/filtros`** | Anónimo | Referencias de publicaciones elegibles, sin recuentos privados. |
| **ID-01 · `GET /admin/sesion/csrf`** | Origen autorizado; sesión opcional | Emitir prueba previa o autenticada según contexto comprobado. No concede capacidades ni renueva actividad. |
| **ID-02 · `POST /admin/sesion`** | Prueba previa, sin sesión requerida | Origen, límites, credenciales, cuenta activa y rol habilitado. |
| **ID-03 · `GET /admin/sesion`** | Sesión válida | Solo identidad y capacidades actuales del propio actor. No renueva actividad. |
| **ID-04 · `DELETE /admin/sesion`** | Origen permitido y CSRF si existe sesión revocable | Revocar solo la sesión presentada. |
| **ED-01 · `GET /admin/publicaciones`** | `publicaciones.leer` | Lista dentro del alcance autorizado. |
| **ED-02 · `POST /admin/publicaciones`** | `publicaciones.crear` | Si el responsable no es el actor, `publicaciones.asignar_responsable`. Las fuentes documentales requieren permiso de consulta. |
| **ED-03 · `GET /admin/publicaciones/{publicacion_id}`** | `publicaciones.leer` | Comprobar el recurso antes de entregar datos internos. |
| **ED-04 · `PATCH /admin/publicaciones/{publicacion_id}`** | `publicaciones.editar` o `publicaciones.publicar`, `publicaciones.archivar` o `publicaciones.retirar` según variante | Autorizar recurso y estado. Exigir `publicaciones.priorizar` o `publicaciones.asignar_responsable` cuando corresponda y `publicaciones.archivar` si la edición cambia efectivamente el vencimiento de una vigente. Comprobar fuentes. |
| **CA-01 · `GET /admin/catalogos/{catalogo}`** | `catalogos.leer` | Solo los cuatro catálogos del contrato. |
| **CA-02 · `POST /admin/catalogos/{catalogo}`** | `catalogos.gestionar` | Catálogo permitido y alta válida. |
| **CA-03 · `GET /admin/catalogos/{catalogo}/{elemento_id}`** | `catalogos.leer` | Elemento del catálogo indicado. |
| **CA-04 · `PATCH /admin/catalogos/{catalogo}/{elemento_id}`** | `catalogos.gestionar` | Elemento autorizado y conservación de referencias históricas. |
| **DO-01 · `GET /admin/documentos`** | `documentos.leer` | Proyección de repositorio autorizada, sin procedencia ni claves de objetos. |
| **DO-02 · `POST /admin/documentos`** | `documentos.cargar` | Validar archivo y metadatos; privado por defecto. Visibilidad pública solo con selección explícita. |
| **DO-03 · `GET /admin/documentos/{documento_id}`** | `documentos.leer` | Autorizar el documento antes de devolver metadatos internos. |
| **DO-04 · `PATCH /admin/documentos/{documento_id}`** | `documentos.editar` | Autorizar documento y cambio de visibilidad; no reemplaza el binario. |
| **DO-05 · `GET /admin/documentos/{documento_id}/contenido`** | `documentos.descargar` | Autorizar el documento en el repositorio administrativo central. |
| **DO-06 · `GET /admin/publicaciones/{publicacion_id}/documentos`** | `publicaciones.leer` y `documentos.leer` | Verificar publicación y contexto documental. |
| **DO-07 · `PUT /admin/publicaciones/{publicacion_id}/documentos`** | `publicaciones.editar` y `documentos.vincular` | Autorizar los documentos afectados, validar el conjunto completo y la imagen principal bajo bloqueo. |

**Vigencia en ED-04.** Con la publicación bloqueada, comparar el `vence_en` actual y el solicitado. Fijar, adelantar, posponer o quitar el vencimiento de una publicación **efectivamente vigente** requiere `publicaciones.archivar`, además de `publicaciones.editar`, aunque la fecha propuesta sea futura. Omitir el campo o enviar el mismo valor no cambia el vencimiento. Preparar vigencia de un borrador no requiere la capacidad adicional. Si falta una capacidad exigida, `403` y ninguna escritura. El archivado automático sigue siendo una operación interna de sistema.

**Decisiones de acceso.** `401` para credencial o sesión inválida; `403` para permiso o CSRF insuficiente; `404` para inexistencia o cuando no deba revelarse el recurso. PU-03 y PU-04 mantienen respuestas públicas indistinguibles. Los módulos propietarios suministran a BE-01 los hechos de recurso que necesita, sin dependencias inversas. Para una futura administración por unidad, los alcances se resolverán desde datos del servidor; los cambios sobre documentos reutilizados deberán considerar los contextos afectados. No se activa delegación en V1.0.

## 6. Protección de la aplicación por capa

| Capa | Controles |
|---|---|
| **React / Next.js** | Mostrar capacidades sin tratarlas como autorización. Escapar títulos, fechas, etiquetas y errores; renderizar solo el `cuerpo` público sanitizado según ARQ-05. No insertar Markdown sin procesar ni persistir datos sensibles. El panel admite pegar contraseñas y usar gestores. |
| **FastAPI** | Resolver la sesión, verificar CSRF y autorización por operación y recurso. Validar tipos de contenido, tamaños, IDs, campos permitidos, enumeraciones y referencias. Sanitizar el HTML de Markdown con listas permitidas de elementos, atributos y esquemas de enlace. No visitar localizadores de fuentes. Parametrizar valores SQL y resolver columnas, catálogos y órdenes por listas cerradas. |
| **MySQL** | Restringir accesos e integridad relacional. Usar `READ COMMITTED`, lecturas y orden de bloqueo de ARQ-04 para cambios sensibles. Mantener credenciales de aplicación sin permisos de cambio de esquema; MySQL no decide quién puede editar o descargar. |
| **S3** | Impedir lecturas anónimas. Limitar la identidad de servicio al espacio y operaciones aprobadas. Separar limpieza y borrado de la identidad normal de carga y lectura. No expone enlaces directos al navegador. |
| **Infraestructura** | HTTPS, límites de tráfico y solicitud, secretos aislados y confianza limitada en encabezados reenviados por el proxy. MySQL y el almacenamiento no se exponen como rutas públicas del portal. |

El origen común no requiere CORS con credenciales para sitios externos ni reflejar orígenes arbitrarios. Probar HSTS tras validar el dominio, CSP restrictiva compatible con Next.js, `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff` y una política de referencia que no divulgue rutas administrativas. Las descargas y proyecciones dependientes de visibilidad usan `no-store`; las representaciones con ETag mantienen `no-transform`. La selección de bibliotecas de sanitización y la aplicación efectiva de CSP se verifican durante la implementación.

## 7. Seguridad documental y criterios antes de producción

1. **Antes de aceptar:** comprobar sesión, permiso y CSRF; acotar el cuerpo y el número de partes, validar el tamaño real durante la transferencia y rechazar cargas excedidas, truncadas o inconsistentes. El nombre de archivo solo es texto descriptivo; la clave S3 es interna, generada y no se puede elegir ni sobrescribir desde la API.
2. **Inspección antes de habilitar:** lista de formatos por finalidad; contrastar extensión admitida con tipo detectado y estructura del archivo, sin confiar en el MIME declarado. Procesar con bibliotecas mantenidas y límites de memoria, dimensiones, tiempo y expansión, sin ejecutar el contenido. Rechazar tipos activos no autorizados, archivos cifrados no inspeccionables y formatos con estructura inválida. Solo las imágenes de formatos aprobados y verificados pueden mostrarse en línea. Evaluar reencodificación y retirada de metadatos innecesarios de imágenes antes de publicarlas.
3. **Aislar mientras no se confirme:** mantener la carga en espacio privado de trabajo y no registrarla como utilizable ni ofrecerla a descarga hasta superar inspección y confirmar S3 y MySQL. No hace falta una tabla de cuarentena. Una inspección requerida que falla o no está disponible no autoriza el archivo. Si vence la sesión durante la carga, revalidar antes de confirmar y reconciliar el objeto sin registro en caso de denegación.
4. **Descargar con contexto:** PU-04 comprueba elegibilidad efectiva, vínculo existente y visibilidad pública en una sola lectura consistente en el MySQL primario con un único instante UTC. DO-05 comprueba la autorización administrativa en la transacción breve de la sección 4. Finalizar la lectura o transacción antes de abrir S3. Una descarga previamente autorizada puede completarse después de una revocación; cada nueva solicitud, incluso un reintento, comprueba nuevamente los permisos. Entregar con tipo validado y nombre seguro; los archivos no aptos para mostrarse en línea se sirven como adjuntos. Retirar una publicación corta nuevas autorizaciones por ese contexto, sin invalidar otros vínculos válidos.
5. **Preservar confidencialidad:** una fuente sola no es un adjunto. La API pública no proyecta filas de fuentes, identificadores internos de cuenta, procedencia sensible ni claves S3. Una cita o atribución expresamente autorizada se incorpora al cuerpo público revisado, sin publicar el registro original.

**Imágenes principales (ARQ-10, I-05).** Usar archivos preparados para web antes de la carga. BE-04 comprueba peso, dimensiones, formato real y estructura antes de habilitar la designación. Si un original apto como adjunto no cumple esos límites, puede cargarse aparte una versión liviana autorizada y validada por el mismo flujo. PU-04 sirve la imagen con `no-store`, sin optimizador de Next.js, CDN editorial ni variantes generadas en consulta.

**Criterios pendientes antes de producción:** aprobar formatos, límites reales y política de inspección antimalware por tipo; validar con archivos sintéticos adecuados el rechazo de archivos inconsistentes o activos y la actuación ante inspección indisponible. Evaluar el escaneo o tratamiento adicional de formatos de riesgo sin introducir un servicio nuevo sin aprobación. Si un formato no puede inspeccionarse según la política aprobada, no se habilita. Demostrar bloqueo de lectura anónima en el proveedor S3, aislamiento de objetos no confirmados y recuperación tras carga parcial, retiro o cambio de visibilidad.

## 8. Auditoría, secretos y entornos

**AU-01** registra, según relevancia, cambios operativos de cuenta, credencial o permisos; revocaciones; transiciones editoriales; cambios de contenido, catálogos, vínculos y visibilidad documental. El actor procede de la sesión o se identifica como sistema, y se conserva acción, recurso, instante UTC y contexto mínimo. El caso de uso coordinador registra la acción compuesta una vez, en la misma transacción cuando se requiere atomicidad. Un cambio de contraseña se registra sin la contraseña ni su representación.

Los eventos técnicos —intentos fallidos, límites, denegaciones y fallos de inspección— se distinguen de la auditoría editorial. No se registran contraseñas, verificadores, cookies, tokens, encabezados CSRF, archivos, fuentes, datos sensibles ni claves S3. Restringir lectura de registros y conceder a la aplicación solo inserción en la tabla de auditoría, sin actualización o borrado ordinario. Retención, anonimización y responsables de revisión quedan por fijar.

| Entorno o actividad | Control |
|---|---|
| **Desarrollo y pruebas** | Datos y cuentas ficticios; secretos y espacios de almacenamiento propios. No usar credenciales reales ni datos personales de producción. |
| **Staging** | Credenciales, base, S3 y secreto CSRF independientes. Probar proxy, cookies, vencimientos, límites y recuperación en condiciones representativas. |
| **Producción** | Inyectar secretos mediante configuración segura del proveedor. Separar identidades de aplicación, despliegue y respaldo. No exponer valores en Git, compilación de Next.js, logs ni artefactos de CI. |
| **Rotación y restauración** | Separar la clave CSRF de credenciales MySQL y S3. Aplicar [ARQ-09 §7](infrastructure-design.md#7-copias-de-seguridad-y-restauración): verificar objetos y estado autorizado, revocar todas las sesiones recuperadas e invalidar pruebas CSRF antes de reabrir. Conservar evidencia independiente de cambios de autorización e identificadores. Si falta evidencia suficiente, mantener bloqueado el alcance afectado. |

## 9. Verificación prevista y criterios de aceptación

| Escenario | Resultado comprobable |
|---|---|
| **Autorización de las 24 operaciones** | Probar actores anónimos, sin capacidad, autorizados y con sesión revocada o vencida según la operación. Las capacidades del panel y la cookie no amplían la vista pública. |
| **Inicio y cierre** | Respuesta genérica ante errores equivalentes, `429` al superar límites, propiedades de cookie correctas, token nuevo al entrar y ninguna emisión si la transacción falla. Cierre repetible. |
| **Límites de sesión** | Usar reloj controlado para verificar que en el instante absoluto o de inactividad se deniega. Actividad válida mueve solo el límite por inactividad. ID-01, ID-03 y tráfico público no lo mueven. No se requiere un proceso de purga para hacer efectiva la expiración. |
| **Revocación concurrente** | Login o actividad simultáneos con desactivación, cambio de contraseña o aumento de privilegios: ninguna sesión anterior autoriza otra operación tras confirmar. Reactivar no reanima sesiones. Restaurar una copia no vuelve a habilitarlas. |
| **CSRF y cambios editoriales** | Denegar origen o prueba incorrectos; las pruebas previa y autenticada no son intercambiables. ED-04 sin `publicaciones.archivar` no cambia `vence_en` de una vigente; no excluir un cambio válido de borrador. Verificar `If-Match` fuerte bajo bloqueo y ningún efecto secundario si se deniega. |
| **Validación de entradas y archivos** | Rechazar entradas fuera de esquema y formatos, tamaños y estructuras no admitidos. Comprobar que contenido activo no llega al DOM, fallos de inspección no publican archivos y no aparecen referencias a objetos no confirmados. |
| **Acceso documental** | Probar documento privado, fuente sin vínculo y consulta pública independiente, con `404` uniforme. Verificar revocaciones antes y después del punto de autorización, incluida la nueva comprobación al reintentar. Un vínculo diferente y aún autorizado sigue funcionando. |
| **Auditoría, configuración y redacción** | Un fallo de auditoría atómica revierte la mutación. Comprobar actor y recurso, exclusión de secretos, privilegios de MySQL/S3, separación por entorno y eficacia de la restauración. |

## 10. Trazabilidad y decisiones operativas pendientes

| Frente | Requisitos y reglas |
|---|---|
| Acceso, revocación y permisos | RF-001–002; RN-002–007 según incremento; RNF-001–006; DEC-008, DEC-016. La desactivación segura no convierte RF-007 (*Should*) en una funcionalidad de panel. |
| Integridad, vigencia y visibilidad editorial | RF-008–010, RF-012, RF-014–022, RF-024–025, RF-027, RF-042–045, RF-048–049 y RF-053–060; RN-009–018, RN-021–029, RN-031–037 y RN-052–053; RNF-004–005. |
| Documentos y privacidad | RF-024, RF-034–039, RF-041; RN-012, RN-038–042 y RN-044–046; RNF-007–009, RNF-048 y RNF-050–052. RF-040 y RN-043 no se activan por la inspección de seguridad de cargas. |
| Auditoría y operación | RF-078; RNF-009–010, RNF-018–022, RNF-036–043 y RNF-050–055; AU-01 permanece interno. |

**Pendientes de validación:** 8 h de expiración absoluta y 30 min de inactividad en el entorno real; valor Argon2id definitivo; parámetros CSRF y límites de intentos coordinados; formatos, límites e inspección documental; proveedor, HTTPS, CSP y políticas de acceso a copias; lista exacta de metadatos, citas y atribuciones públicas y retención de auditoría. Los permisos administrativos fuera del contexto editorial para futuros roles requieren otro incremento. El acceso público independiente queda denegado, no pendiente.

**Referencias:** [ARQ-01](architecture.md), [ARQ-02](module-design.md), [ARQ-03](data-model.md), [ARQ-04](data-dictionary.md), [ARQ-05](api-design.md), [ARQ-06](ui-ux-design.md), [alcance](mvp-scope.md), [reglas de negocio](business-rules.md), [requisitos funcionales](functional-requirements.md), [requisitos no funcionales](non-functional-requirements.md) y [decisiones](decision-log.md). Guías OWASP de [contraseñas](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [sesiones](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html), [autorización](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html), [CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [carga de archivos](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) y [registro de eventos](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html). Son referencias de diseño, no una declaración de conformidad.
