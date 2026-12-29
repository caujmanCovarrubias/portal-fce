# ARQ-04 — Diccionario de datos físico del portal FCE–UMSS

**Estado:** diseño físico aprobado para V1.0, con parámetros sujetos a validación experimental durante la implementación. El diccionario conserva las **19 tablas y 19 claves foráneas** del [modelo aprobado en ARQ-03](data-model.md).

## 1. Decisiones aprobadas y alcance

- [ARQ-01](architecture.md) mantiene MySQL como fuente de verdad transaccional y S3 como almacenamiento de archivos. Se adopta **MySQL 8.4 LTS con InnoDB** como referencia del diseño físico; se verificará la disponibilidad y configuración del proveedor.
- Se mantienen la propiedad de los datos y las dependencias de [ARQ-02](module-design.md). BE-05 consulta los datos mediante los contratos de los módulos propietarios y no tiene tablas transaccionales.
- Se mantienen las entidades, atributos lógicos, cardinalidades y reglas de privacidad de ARQ-03. No se incorporan tablas para funcionalidades aplazadas ni columnas para duplicar el estado efectivo, el contenido de los documentos o las puntuaciones de búsqueda.
- Desactivar una cuenta revoca sus sesiones existentes; reactivarla no recupera esas sesiones. Se adopta `READ COMMITTED` con bloqueos explícitos para las operaciones que deben coordinar cambios concurrentes.
- **Ajuste originado en la revisión de seguridad ARQ-07:** se añade `sesion.ultima_actividad_en`, `DATETIME(6)` obligatorio, para controlar el vencimiento por inactividad además del absoluto. Se mantienen las 19 tablas y las 19 claves foráneas. Véase el [diseño de seguridad](security-design.md).
- Se usa un único índice compuesto `FULLTEXT` para el contenido editorial, junto al índice único existente de palabras clave. La sección 8 define la recuperación, la relevancia y los filtros.
- Las longitudes propuestas, intercalaciones, rendimiento de índices, parámetros de sesión y límites de archivos **siguen pendientes de validación experimental**. La sección 10 identifica qué debe comprobarse.

## 2. Convenciones físicas

| Tema | Convención |
|---|---|
| **Nombres** | Tablas en singular y columnas en `snake_case`, sin tildes. Sufijos `_id` para identificadores y `_en` para instantes. Prefijos `fk_`, `uq_`, `ck_`, `ix_` y `ft_` para restricciones e índices, con tabla y finalidad; la PK conserva el nombre `PRIMARY` de MySQL. |
| **Identificadores** | Las PK simples autónomas usan `BIGINT UNSIGNED` y `AUTO_INCREMENT`. Las FK coinciden en tipo y signo con la clave referenciada. Las asociaciones usan PK compuestas; `imagen_principal` reutiliza `publicacion_id` como PK. Las claves emitidas son inmutables y no se reutilizan. Tras restaurar, ajustar cada contador por encima del mayor ID emitido acreditado para su tabla, incluidos los ausentes de la copia. Conservar la evidencia fuera del estado restaurado. Si no se puede acreditar el límite, bloquear las altas afectadas según [ARQ-09 §7](infrastructure-design.md#7-copias-de-seguridad-y-restauración). Los IDs de la API se representan como cadenas sin pérdida de precisión. |
| **Texto humano** | Esquema y conexiones en `utf8mb4`. Intercalación propuesta: `utf8mb4_es_0900_ai_ci` para texto editorial y palabras clave. Se probarán mayúsculas, tildes, `ñ`, Unicode compuesto y espacios. Los nombres de catálogos no son únicos. |
| **Códigos y claves** | Intercalación propuesta `utf8mb4_0900_bin` para códigos, identificador de acceso, enlace permanente y credencial codificada. El backend aplica un formato canónico en minúsculas a identificadores y enlaces y rechaza espacios o variantes inválidas. Las claves S3 se comparan por bytes. |
| **Fechas** | `DATETIME(6)` en UTC y conexiones en UTC. El backend proporciona los instantes explícitamente; no hay actualización automática de fechas. La presentación institucional usa `America/La_Paz`. Los días civiles se traducen a intervalos UTC con inicio inclusivo y fin exclusivo. |
| **Referencias y bajas** | Las 19 FK restringen el borrado y el cambio de la clave referenciada. No hay cascadas. Las bajas funcionales usan desactivación, retiro o revocación; los vínculos que se deban quitar se eliminan explícitamente. Se mantiene modo estricto de MySQL. |
| **Índices** | BTREE salvo indicación de `FULLTEXT`. La PK y cada restricción única ya aportan su índice. No se duplican índices de FK cubiertos por el prefijo de otro índice. El orden mostrado de cada índice compuesto es significativo. |

**Notación:** `ID` = `BIGINT UNSIGNED`; `DT` = `DATETIME(6)`; `BOOL` = `TINYINT UNSIGNED` limitado a `0/1`; `V(n)` = `VARCHAR(n)` en caracteres. **NN** = obligatorio; **N** = permite `NULL`. NN no tiene defecto salvo indicación expresa; N tiene defecto `NULL`. **AI** = `AUTO_INCREMENT`. `binaria` en un `VARCHAR` indica intercalación, no tipo de almacenamiento binario.

## 3. Identidad y autorización — BE-01

### `cuenta` — Identidad administrativa y editorial

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `cuenta_id` | ID | NN / AI | Identidad estable de la cuenta. |
| `identificador_acceso` | V(128), binaria | NN | Identificador canónico de inicio de sesión. |
| `nombre_identificativo` | V(160) | NN | Identificación interna del responsable o actor. |
| `credencial_protegida` | V(255), binaria | NN | Representación codificada del verificador Argon2id. |
| `estado_cuenta` | V(12), binaria | NN / `inactiva` | `activa` o `inactiva`. |

- **MySQL e índices:** PK `cuenta_id`; UQ `identificador_acceso`, que soporta la búsqueda de inicio de sesión; `CHECK` de estado. Sin índice aislado de estado.
- **Backend, actualización y baja:** alta inicial controlada; activar solo tras establecer credencial y asignación autorizada. Desactivar y revocar sesiones existentes en una transacción (sección 9). La reactivación habilita un nuevo inicio de sesión, sin recuperar sesiones anteriores. Se conserva la cuenta para referencias editoriales y de auditoría; no hay borrado ordinario.
- **Trazabilidad:** RF-001, RF-025, RF-078; RN-002–005, RN-011; RNF-002–004.

### `sesion` — Sesión de servidor revocable

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `sesion_id` | ID | NN / AI | Identidad interna, distinta del secreto de la cookie. |
| `cuenta_id` | ID | NN | Cuenta titular. |
| `verificador_sesion` | `BINARY(32)` | NN | Verificador de 32 bytes de un token aleatorio de alta entropía. |
| `creada_en` | DT | NN | Emisión de la sesión. |
| `ultima_actividad_en` | DT | NN | Última actividad autorizada registrada por BE-01. Se inicializa con `creada_en` al emitir la sesión; sin valor predeterminado en MySQL. |
| `expira_en` | DT | NN | Límite absoluto de vigencia, inmutable desde la emisión. |
| `revocada_en` | DT | N | Instante de cierre o revocación. Una revocación no se borra. |

- **MySQL e índices:** PK `sesion_id`; FK `cuenta_id` → `cuenta`; UQ `verificador_sesion` para resolver el token. Índices `(cuenta_id, revocada_en, expira_en)` para la FK y la revocación por cuenta, y `(expira_en, sesion_id)` para limpieza por lotes. `CHECK` de fechas según la sección 7.
- **Backend, actualización y baja:** comprobar cuenta activa, vencimiento absoluto y por inactividad, ausencia de revocación y permisos actuales. Actualizar `ultima_actividad_en` únicamente en actividad autorizada que califique según ARQ-07, de forma no decreciente y sin extender `expira_en`. La desactivación, el cambio de contraseña y el incremento de privilegios revocan las sesiones anteriores aún no revocadas, incluidas las vencidas almacenadas. Se conserva la fecha de las ya revocadas. El cierre revoca la sesión actual. No se añade un índice sobre actividad: la vigencia se comprueba al resolver el verificador y se conserva el índice de expiración absoluta para la purga por lotes.
- **Trazabilidad:** RF-001–002; RN-002, RN-004–005; RNF-003–006.

### `rol` — Perfil de autorización estable

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `rol_id` | ID | NN / AI | Identidad persistente del rol. |
| `codigo` | V(48), binaria | NN | Código de una política versionada en el backend. |
| `nombre` | V(100) | NN | Etiqueta interna. |

- **MySQL e índices:** PK `rol_id`; UQ `codigo` para resolver el rol. Sin índices adicionales.
- **Backend, actualización y baja:** roles provisionados sin panel de gestión en V1.0. El código es estable; uno desconocido no concede permisos. Puede corregirse la etiqueta; no se elimina un rol en uso.
- **Trazabilidad:** soporte de RF-001; RN-002, RN-005, RN-007; DEC-008. RF-004–006 siguen fuera del alcance de V1.0.

### `asignacion_rol` — Asignación de cuentas a roles

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `cuenta_id` | ID | NN | Cuenta que recibe el rol. |
| `rol_id` | ID | NN | Rol asignado con alcance global implícito en V1.0. |

- **MySQL e índices:** PK compuesta `(cuenta_id, rol_id)`; FK `cuenta_id` → `cuenta`; FK `rol_id` → `rol`. La PK cubre la búsqueda por cuenta; `(rol_id, cuenta_id)` cubre la FK y la consulta inversa. El par no se repite.
- **Backend, actualización y baja:** alta o baja explícita del par; no se actualizan sus claves. Evaluar permisos vigentes sin copiarlos en sesiones y auditar los cambios relevantes. Coordinar las escrituras con la cuenta titular.
- **Trazabilidad:** soporte de RF-001 y RF-078; RN-002, RN-005, RN-007.

**Tratamiento de credenciales.** BE-01 utiliza una biblioteca establecida de Argon2id y almacena la representación codificada, incluida la sal y los parámetros de la biblioteca. Para sesiones, el backend genera un token opaco con un generador criptográfico y conserva en MySQL un verificador SHA-256; la cookie guarda el token, nunca el `sesion_id` como credencial. No se registran credenciales ni tokens en logs. HTTPS, atributos de cookie, CSRF y límites de intentos son responsabilidad del backend.

## 4. Publicaciones y clasificación — BE-02

### `publicacion` — Contenido y ciclo editorial

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `publicacion_id` | ID | NN / AI | Identidad estable de la publicación. |
| `titulo` | V(240) | NN | Título, incluido en borrador. |
| `resumen` | V(600) | N | Texto de tarjetas; requerido al publicar y al editar una vigente. |
| `cuerpo` | `MEDIUMTEXT` | N | Contenido ampliado, requerido al publicar y al editar una vigente; el backend aplica un límite operativo por validar. |
| `enlace_permanente` | V(200), binaria | NN | Segmento estable, asignado al crear el borrador. En nuevas publicaciones combina un segmento legible con un sufijo derivado del ID, dentro de la longitud permitida. Se conservan los enlaces ya emitidos. |
| `estado_editorial` | V(12), binaria | NN / `borrador` | `borrador`, `vigente`, `historica` o `retirada`. |
| `prioridad` | V(12), binaria | NN / `normal` | `normal`, `destacada` o `urgente`. |
| `alcance` | V(16), binaria | N | `universitario`, `facultativo` o `carrera`; puede faltar en borrador. |
| `responsable_id` | ID | NN | Responsable editorial, distinto del actor de una operación cuando corresponda. |
| `tipo_id` | ID | N | Tipo editorial; puede faltar en borrador. |
| `creada_en` | DT | NN | Creación del registro. |
| `primera_publicacion_en` | DT | N | Primera publicación efectiva, inmutable una vez asignada. |
| `vence_en` | DT | N | Límite opcional de vigencia. |
| `ultima_modificacion_en` | DT | NN | Última modificación editorial; se inicializa al crear. Un vencimiento automático no se presenta por sí solo como edición de contenido. |

- **MySQL e integridad:** PK `publicacion_id`; FK `responsable_id` → `cuenta`; FK opcional `tipo_id` → `tipo_publicacion`; UQ `enlace_permanente`. Los `CHECK` cubren dominios, título, fechas y campos exigibles en estados posteriores al borrador según la sección 7.
- **Backend, actualización y baja:** validar el resultado completo al publicar y al editar una vigente: texto, tipo, responsable, alcance, clasificación y al menos una fuente válida. Universitario admite cero carreras; facultativo, cero o más; carrera, exactamente una. Varias carreras exigen alcance facultativo. Conservar enlace y primera publicación. Derivar el estado efectivo; si una edición fija un vencimiento ya cumplido, confirmar como histórica en la misma operación. El retiro sustituye el borrado ordinario. Una edición normal no reactiva una publicación vencida o retirada.
- **Índices:**

  | Índice | Finalidad |
  |---|---|
  | UQ `(enlace_permanente)` | Detalle y enlace compartido. |
  | `(responsable_id)` | FK y consulta por responsable. |
  | `(tipo_id, primera_publicacion_en, publicacion_id)` | FK y filtro combinado de tipo y fecha. |
  | `(estado_editorial, primera_publicacion_en, publicacion_id)` | Portada reciente, archivo y recorridos por fecha. |
  | `(estado_editorial, prioridad, primera_publicacion_en, publicacion_id)` | Bloques urgentes y destacados. |
  | `(estado_editorial, vence_en, publicacion_id)` | Localizar vigentes con vencimiento por aplicar. |
  | `FULLTEXT (titulo, resumen, cuerpo)` | Recuperar candidatos de búsqueda; las tres columnas comparten codificación e intercalación. |

- **Trazabilidad:** RF-008–010, RF-012, RF-014–022, RF-024–025 y RF-027; soporte a RF-042–045, RF-048–049 y RF-053–060. RN-009–018, RN-020–022, RN-024–029, RN-031–037 y RN-051–053 según la operación; RNF-047.

### `fuente_informacion` — Respaldo editorial de una publicación

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `fuente_id` | ID | NN / AI | Identidad de la fuente. |
| `publicacion_id` | ID | NN | Publicación respaldada. |
| `descripcion_fuente` | V(1000) | N | Identificación o descripción interna. |
| `localizador` | V(2048) | N | Referencia interna o enlace. |
| `documento_id` | ID | N | Documento confirmado que respalda la fuente. |

- **MySQL e índices:** PK `fuente_id`; FK `publicacion_id` → `publicacion`; FK opcional `documento_id` → `documento`. Índices `(publicacion_id, fuente_id)` para listar fuentes y `(documento_id)` para la FK y comprobar uso. Sin UQ sobre descripciones o localizadores.
- **Backend, actualización y baja:** exigir una descripción identificable, un localizador válido o un documento confirmado. Quitar o editar fuentes bajo el mismo bloqueo y validación que la publicación; una vigente conserva al menos una fuente válida. La referencia no convierte el documento en adjunto. Las filas son internas por defecto; una cita autorizada puede presentarse por separado, sin revelar el registro ni sus documentos o datos confidenciales.
- **Trazabilidad:** RF-009, RF-012 y RF-024; RN-012, RN-040, RN-042, RN-045–046; RNF-050.

### `palabra_clave` — Término editorial reutilizable

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `palabra_clave_id` | ID | NN / AI | Identidad del término. |
| `termino` | V(100), intercalación española | NN | Texto de la palabra clave. |

- **MySQL e índices:** PK `palabra_clave_id`; UQ `termino` para reutilización y búsqueda exacta con su intercalación; `CHECK` de término no vacío.
- **Backend, actualización y baja:** normalizar espacios y Unicode antes de reutilizar. Cambiar una etiqueta de una publicación reasignando su vínculo, sin renombrar globalmente por implicación. No borrar términos referenciados.
- **Trazabilidad:** RF-022 y RF-053; RN-052–053 para la consulta pública.

### Asociaciones de clasificación

En las cuatro tablas, todas las columnas son **ID, NN y sin defecto**. La PK compuesta hace único el par; el primer componente cubre el acceso por publicación. El componente que identifica un catálogo o término refiere su PK.

| Tabla y finalidad | Columnas, PK y FK | Índice adicional | Actualización, baja y trazabilidad |
|---|---|---|---|
| `publicacion_carrera` · Vincula carreras. | `publicacion_id` → `publicacion`; `carrera_id` → `carrera`. PK `(publicacion_id, carrera_id)`. | `(carrera_id, publicacion_id)`: FK y filtro por carrera. | Alta o baja explícita bajo validación de alcance y actividad; preservar asociaciones históricas. RF-019–020, RF-054; RN-015–016 y RN-048–049. |
| `publicacion_categoria` · Clasifica temáticamente. | `publicacion_id` → `publicacion`; `categoria_id` → `categoria`. PK `(publicacion_id, categoria_id)`. | `(categoria_id, publicacion_id)`: FK y filtro temático. | Alta o baja del par; impedir nuevas asociaciones a categorías inactivas. RF-022, RF-056; RN-014 y RN-048–049. |
| `publicacion_destinatario` · Vincula públicos destinatarios. | `publicacion_id` → `publicacion`; `destinatario_id` → `destinatario`. PK `(publicacion_id, destinatario_id)`. | `(destinatario_id, publicacion_id)`: FK y filtro por público. | Alta o baja del par; conservar relaciones previas al desactivar un público. RF-021, RF-057; RN-013 y RN-048–049. |
| `publicacion_palabra_clave` · Vincula términos editoriales. | `publicacion_id` → `publicacion`; `palabra_clave_id` → `palabra_clave`. PK `(publicacion_id, palabra_clave_id)`. | `(palabra_clave_id, publicacion_id)`: FK y búsqueda por término. | Alta o baja del par durante la edición. RF-022, RF-053; RN-052–053 para resultados públicos. |

## 5. Catálogos — BE-03

Las cuatro tablas tienen un identificador **ID, NN/AI**, `nombre` **V(160), NN** y `activo` **BOOL, NN, defecto `1`**. El nombre describe el elemento y no es único. MySQL garantiza la PK, nombre no vacío y dominio de actividad `0/1`. La PK cubre los accesos por referencia. No se añade un índice aislado sobre `activo`; el listado se medirá con el volumen real.

| Tabla y finalidad | Columnas y claves | Actualización, baja y trazabilidad |
|---|---|---|
| `carrera` · Carreras institucionales. | `carrera_id` (PK), `nombre`, `activo`; sin FK propias. | Editar etiqueta o actividad sin borrar en uso. RF-029, RF-033 y soporte a RF-020, RF-054; RN-047–050. |
| `tipo_publicacion` · Tipos editoriales. | `tipo_id` (PK), `nombre`, `activo`; sin FK propias. | Desactivar sin alterar tipos históricos. RF-030, RF-033 y soporte a RF-018, RF-055; RN-047–050. |
| `categoria` · Categorías temáticas. | `categoria_id` (PK), `nombre`, `activo`; sin FK propias. | Desactivar sin borrar asociaciones. RF-031, RF-033 y soporte a RF-022, RF-056; RN-047–050. |
| `destinatario` · Públicos objetivo. | `destinatario_id` (PK), `nombre`, `activo`; sin FK propias. | Desactivar sin borrar asociaciones. RF-032, RF-033 y soporte a RF-021, RF-057; RN-047–050. |

MySQL impide el borrado de elementos referenciados. BE-03 gestiona su desactivación; BE-02 comprueba actividad al crear o sustituir asignaciones. Los elementos desactivados siguen siendo resolubles en registros históricos y filtros públicos.

## 6. Gestión documental y auditoría — BE-04 y BE-06

### `documento` — Metadatos de un objeto confirmado en S3 (BE-04)

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `documento_id` | ID | NN / AI | Identidad estable del documento. |
| `clave_objeto` | `VARBINARY(1024)` | NN | Clave interna exacta del objeto en el espacio S3 del entorno. |
| `nombre_original` | V(255) | NN | Nombre recibido, conservado internamente. |
| `descripcion` | V(1000) | N | Información descriptiva. |
| `formato_validado` | V(127), binaria | NN | Tipo MIME determinado durante la validación. |
| `tamano` | `BIGINT UNSIGNED` | NN | Tamaño confirmado en bytes. |
| `procedencia` | V(1000) | NN | Origen del archivo; puede incluir información interna. |
| `visibilidad` | V(8), binaria | NN / `privada` | `publica` o `privada`, independiente de los vínculos. |
| `registrado_en` | DT | NN | Confirmación del registro de metadatos. |

- **MySQL e índices:** PK `documento_id`; UQ `clave_objeto` dentro del espacio configurado; `CHECK` de visibilidad y tamaño positivo. Índice `(registrado_en, documento_id)` para listar el repositorio por fecha. UQ no significa detección de archivos con contenido idéntico.
- **Backend, actualización y baja:** confirmar objeto, validar contenido, tamaño y formato, y registrar procedencia antes de habilitarlo. El servicio genera la clave, sin derivarla del nombre original, y no sobrescribe el archivo existente. Actualizar metadatos o visibilidad solo mediante operaciones autorizadas. No hay borrado físico ordinario. Una limpieza controlada contempla usos como fuente, adjunto, imagen y cargas en curso.
- **Trazabilidad:** RF-034–039 y RF-041; RN-038–042 y RN-044–046; RNF-007–009, RNF-048. RF-040 y RN-043 no se incorporan al diseño base.

### `publicacion_documento` — Adjunto reutilizable (BE-04)

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `publicacion_id` | ID | NN | Publicación que utiliza el documento. |
| `documento_id` | ID | NN | Documento vinculado. |

- **MySQL e índices:** PK compuesta `(publicacion_id, documento_id)`; FK `publicacion_id` → `publicacion`; FK `documento_id` → `documento`. La PK cubre el listado por publicación; `(documento_id, publicacion_id)` cubre la FK y la comprobación de reutilización.
- **Backend, actualización y baja:** BE-04 añade o quita vínculos explícitamente. Si el vínculo es la imagen principal, quitar o cambiar la designación primero, dentro de la misma transacción. Desvincular no elimina el documento ni altera su visibilidad.
- **Trazabilidad:** RF-037, RF-039, RF-041; RN-040–042 y RN-045.

### `imagen_principal` — Designación de un adjunto existente (BE-04)

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `publicacion_id` | ID | NN | Publicación que realiza la designación. |
| `documento_id` | ID | NN | Documento elegido entre sus adjuntos. |

- **MySQL e índices:** PK `publicacion_id`, máximo de una designación por publicación; FK compuesta `(publicacion_id, documento_id)` → `publicacion_documento`, con índice del mismo orden para soportarla. No se añaden FK directas redundantes.
- **Backend, actualización y baja:** verificar formato de imagen y acceso documental; sustituir por otro vínculo existente o quitar la designación sin quitar necesariamente el adjunto. Si la imagen es privada, se omiten la imagen, la miniatura y sus metadatos públicos. Gestionar esta designación es obligatorio; tener una en cada publicación no lo es. Las imágenes complementarias son opcionales e independientes de RF-040.
- **Trazabilidad:** RF-041; RN-039–042, RN-044; REQ-08.

### `accion_administrativa` — Registro atribuible de una operación (BE-06)

| Columna | Tipo | Obligación / defecto | Descripción |
|---|---|---|---|
| `accion_id` | ID | NN / AI | Identidad del registro. |
| `accion` | V(48), binaria | NN | Código de la operación. |
| `ocurrida_en` | DT | NN | Instante del hecho en UTC. |
| `tipo_actor` | V(8), binaria | NN | `humano` o `sistema`. |
| `actor_id` | ID | N | Cuenta exigida para actor humano y ausente para el sistema. |
| `tipo_recurso` | V(48), binaria | NN | Tipo controlado del recurso. |
| `recurso_id` | ID | NN | Identificador lógico del recurso o de la entidad principal de una operación sobre una asociación. |
| `contexto_minimo` | `JSON` | N | Contexto estructurado con una lista de campos permitidos. |

- **MySQL e índices:** PK `accion_id`; FK opcional `actor_id` → `cuenta`; `CHECK` del dominio de `tipo_actor`. Índices `(actor_id, ocurrida_en, accion_id)` para FK y cronología por actor, `(tipo_recurso, recurso_id, ocurrida_en, accion_id)` para historial del recurso, y `(ocurrida_en, accion_id)` para recorrido temporal y retención. El recurso se referencia lógicamente, sin FK.
- **Backend, actualización y baja:** comprobar coherencia de actor, códigos y recurso aportado por el propietario. Registrar una acción compuesta una sola vez, en la transacción de negocio cuando se requiera atomicidad. Excluir credenciales, tokens, binarios y copias completas de contenido interno. La aplicación solo añade registros en operación normal; retención y anonimización quedan por concretar.
- **Trazabilidad:** RF-078; RNF-010, RNF-050, RNF-052–053; DEC-011.

## 7. Verificación de `CHECK`, `NULL` y claves foráneas

El [manual de MySQL 8.4](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html) establece que un `CHECK` acepta tanto verdadero como desconocido (`NULL`); solo rechaza falso. También limita las expresiones a la propia fila y prohíbe subconsultas, funciones no deterministas, columnas autoincrementales y columnas usadas en acciones referenciales. El diseño mantiene los `CHECK` separados de las columnas FK y no delega en ellos reglas entre tablas.

| Tabla | Restricción declarativa y tratamiento de `NULL` |
|---|---|
| `cuenta` | `estado_cuenta` es NN y pertenece al dominio activa/inactiva. |
| `sesion` | Creación, última actividad y expiración absoluta son NN. La expiración es posterior a la creación; la última actividad es igual o posterior a la creación y estrictamente anterior a la expiración absoluta. Revocación ausente es válida; si está presente, no puede ser anterior a creación. El backend aplica ambos vencimientos con el reloj del servidor. |
| `publicacion` | Estado y prioridad son NN y de dominio cerrado; el título debe contener texto tras recortar espacios. El alcance ausente solo es admisible en borrador; si está presente, debe pertenecer al dominio aprobado. Borrador exige ausencia de primera publicación; los demás estados exigen primera publicación, alcance, resumen y cuerpo presentes, con resumen y cuerpo no vacíos. La primera publicación no precede a la creación, la última modificación no precede a la creación y el vencimiento, si existe junto con primera publicación, es posterior a ella. Las ramas que exigen presencia rechazan explícitamente `NULL`. |
| `palabra_clave` | Término NN y no vacío tras recortar espacios. |
| `carrera`, `tipo_publicacion`, `categoria`, `destinatario` | `nombre` NN y no vacío tras recortar espacios; `activo` NN y limitado a `0/1`. |
| `documento` | Visibilidad NN y de dominio cerrado; tamaño NN y mayor que cero. |
| `accion_administrativa` | `tipo_actor` NN y de dominio humano/sistema. La condición sobre la presencia de `actor_id` queda en el backend. |

El resto de tablas no requiere `CHECK` adicional. Una FK opcional permite `NULL`, pero si recibe un valor debe referenciar una fila existente. Los dos componentes de la FK de `imagen_principal` son NN, por lo que no puede quedar una referencia parcial. **FastAPI** verifica el tipo obligatorio al publicar, la presencia de actor humano, las alternativas válidas de una fuente, el mínimo de fuentes y las carreras requeridas. MySQL garantiza la referencia cuando existe; no decide si el estado o el caso de uso exige que exista. El backend también verifica texto Unicode significativo cuando el control local de espacios no basta.

La compatibilidad se revisó contra las reglas documentadas de 8.4. La ejecución efectiva de las restricciones y los casos límite se comprobará en el motor del entorno elegido, incluidos valores nulos, dominios inválidos, fechas límite y FK ausentes, inexistentes o en uso.

## 8. Búsqueda, filtros y exposición pública — BE-05

1. **Recuperación textual.** Usar `MATCH`/`AGAINST` en modo de lenguaje natural, con parámetros y exactamente las columnas `titulo`, `resumen`, `cuerpo` del único `FULLTEXT`. Complementar con coincidencias de términos editoriales mediante la UQ de `palabra_clave` y su asociación existente. Unir candidatos sin duplicar publicaciones. No se añaden índices `FULLTEXT` por campo ni un índice de texto para fuentes, archivos o auditoría.
2. **Elegibilidad y filtros.** Aplicar, antes de contar, ordenar o paginar, el estado efectivo vigente o histórico y los filtros combinados de carrera, tipo, categoría, destinatario, fechas y vigencia. Usar comprobaciones de pertenencia que no multipliquen filas al combinar asociaciones. Resolver las referencias históricas aunque estén inactivas. El índice interno puede incluir borradores y retiradas; nunca autoriza su exposición.
3. **Relevancia.** El índice recupera candidatos; el orden público se calcula sobre las coincidencias de cada resultado elegible. Propuesta inicial: coincidencia en título y palabras clave pesa más que en resumen o cuerpo. Este cálculo no requiere índices de texto por campo ni persistir resultados, y no expone la puntuación del corpus completo. Desempatar por primera publicación e identificador. En orden por fecha usar primera publicación e identificador directamente.
4. **Casos límite.** Probar términos frecuentes, palabras excluidas por el motor, siglas, palabras cortas, acentos y `ñ`. Para términos que el analizador no recupere, validar primero las coincidencias exactas de palabras clave y, si se necesita, un respaldo textual parametrizado sobre el conjunto elegible y filtrado. Medir su coste antes de adoptarlo. No se añade tolerancia ortográfica en V1.0.

La estrategia respeta las [restricciones `FULLTEXT` de MySQL 8.4](https://dev.mysql.com/doc/refman/8.4/en/fulltext-restrictions.html): mismo juego de caracteres e intercalación y misma lista de columnas en el índice y en la búsqueda.

**Privacidad.** BE-05 aplica los contratos de BE-02 y BE-04. Cada solicitud PU-04 comprueba conjuntamente elegibilidad, vínculo y visibilidad según la sección 9. La publicación o su enlace no autorizan el acceso a archivos privados ni a las fuentes internas. Se exponen solo metadatos, citas y atribuciones expresamente autorizados. RF-025 y RN-011 se satisfacen conservando la FK al responsable editorial; esto no expone automáticamente su cuenta o identidad personal. No se devuelven claves S3, credenciales o procedencia sensible. El acceso público fuera del contexto de una publicación se deniega; DO-05 se rige por la autorización administrativa de ARQ-07.

## 9. Transacciones, concurrencia y conservación

### Aislamiento y orden de bloqueos

Se adopta **`READ COMMITTED`** para los casos de escritura. Las lecturas ordinarias no sustituyen a los bloqueos: una decisión entre varias filas se comprueba con datos actualizados **después** de adquirir los bloqueos y antes de confirmar. Las lecturas con bloqueo exclusivo se usan para filas que se van a cambiar; las compartidas, para referencias que deben mantenerse estables mientras se valida, como un catálogo activo. Las consultas públicas ordinarias no toman estos bloqueos.

| Orden | Filas y regla |
|---|---|
| **1. Identidad** | Cuando intervenga, bloquear primero las cuentas necesarias en orden ascendente de ID, luego sesiones y asignaciones asociadas. Para login, desactivación, reactivación y cambios de permisos, usar la cuenta como punto común de coordinación. En una escritura protegida, revalidar el actor antes de cambiar el recurso. |
| **2. Publicaciones** | Bloquear la publicación antes de modificar contenido, fuentes, clasificaciones, adjuntos o estado. Si una operación afecta varias, por ID ascendente. El proceso de vencimiento adquiere el mismo bloqueo y vuelve a comprobar estado y fechas. |
| **3. Referencias** | Bloquear solo las referencias necesarias, en orden estable: `tipo_publicacion`, `carrera`, `categoria`, `destinatario`, `palabra_clave`, `documento`; dentro de cada tabla, por ID ascendente. Las nuevas asignaciones validan la actividad después de bloquear el catálogo. Las palabras clave nuevas se resuelven bajo su UQ y en orden canónico si hay varias. |
| **4. Hijos y auditoría** | Leer o modificar fuentes, asociaciones y la designación dentro de la transacción de su agregado. Confirmar cambios y auditoría juntos cuando se requiera atomicidad. |

Una operación que ya bloqueó una referencia no adquiere después una publicación. Si una lectura preliminar omitió una cuenta o recurso que debe bloquearse antes, se revierte y se reintenta en el orden correcto. La creación concurrente de pares, términos o enlaces se resuelve con sus restricciones únicas, no con bloqueos supuestos sobre filas inexistentes. Los interbloqueos todavía son posibles: reintentar el caso completo tras una reversión, con límites, y sin repetir efectos externos ya confirmados.

### Flujos críticos

- **Desactivación, credenciales y sesión.** Bajo bloqueo de cuenta, confirmar la desactivación, el cambio de contraseña o el incremento de privilegios junto con la revocación de todas sus sesiones anteriores no revocadas. El inicio de sesión vuelve a comprobar estado y credencial bajo el mismo bloqueo antes de emitir otra sesión. Si Argon2id se calculó antes, la credencial verificada debe seguir siendo la actual. Para actualizar la actividad, bloquear cuenta y sesión en ese orden y comprobar ambos vencimientos con datos vigentes. Reactivar cambia solo el estado de cuenta; no borra revocaciones. El acceso no depende de una caché o réplica atrasada.
- **Edición concurrente.** Con la publicación bloqueada, releer fuentes y clasificaciones actuales, aplicar el cambio y comprobar otra vez el agregado. Se impide que dos ediciones eliminen fuentes distintas y dejen una vigente sin respaldo, o que alcance y carreras cambien por separado a una combinación inválida. El retiro y el vencimiento comparten el mismo control de estado.
- **Histórico y auditoría.** Conservar publicaciones históricas y retiradas y sus referencias, aun si se desactivan los catálogos o el responsable. La base impide borrar filas referenciadas; el backend controla retención, preserva referencias, y no modifica auditoría en operación ordinaria. Distinguir retención de datos y auditoría de retención de copias de seguridad.
- **Punto de autorización de descarga (ARQ-10, C-01).** Para PU-04, una única lectura consistente en el MySQL primario comprueba la elegibilidad efectiva, el vínculo y la visibilidad con un solo instante UTC. Para DO-05, una transacción breve comprueba cuenta, sesión, capacidades y acceso al documento con el orden de bloqueos anterior y confirma la actividad de sesión al autorizar el inicio. La lectura o transacción termina antes de abrir S3. Una descarga ya autorizada puede terminar después de una revocación; cada nueva solicitud, incluidos los reintentos, vuelve a comprobar los permisos.
- **MySQL y S3.** Validar y confirmar el objeto en S3 privado antes de confirmar y habilitar su registro en MySQL. La transferencia no mantiene abierta una transacción MySQL. Una clave S3 no se sustituye ni se reutiliza para otro documento. Los reintentos y la limpieza deben distinguir objetos sin registro de cargas todavía en curso. No habilitar el borrado automático mientras no se pueda coordinar la limpieza con el registro concurrente y descartar referencias como fuente, adjunto o imagen. Probar respaldos y restauración coordinados de archivos y metadatos.

**Límite de garantías:** MySQL garantiza tipos, nulabilidad, unicidad, FK, validaciones locales y atomicidad de las escrituras MySQL. FastAPI garantiza autorización, estado efectivo, transiciones, reglas entre filas, privacidad, vigencia de sesiones y existencia del objeto S3. Una FK no comprueba S3 y una transacción MySQL no incluye la transferencia ni la eliminación del objeto.

## 10. Trazabilidad y validaciones pendientes

| Módulo | Requisitos Must sustentados | Total |
|---|---|---:|
| BE-01 | RF-001–002 | 2 |
| BE-02 | RF-008–010, RF-012, RF-014–022, RF-024–025, RF-027 | 16 |
| BE-03 | RF-029–033 | 5 |
| BE-04 | RF-034–039, RF-041 | 7 |
| BE-05 | RF-042–045, RF-048–049, RF-053–060; consulta las tablas existentes | 14 |
| BE-06 | RF-078 | 1 |
| **Total** | | **45** |

La asignación conserva la [trazabilidad individual de ARQ-03](data-model.md#8-trazabilidad-individual-de-los-45-must), los responsables de ARQ-02 y la [matriz corregida de alcance](mvp-scope.md#matriz-de-alcance). No activa RF-006, RF-013, RF-040, RF-052, RF-061 ni otras funcionalidades fuera de la entrega imprescindible.

| Pendiente de validación durante la implementación | Evidencia requerida |
|---|---|
| **Proveedor, tipos y longitudes** | Verificar MySQL 8.4 LTS/InnoDB, tipos y límites con datos representativos, incluidos texto editorial, nombres y localizadores largos. Probar `CHECK`, modos estrictos, `NULL` y FK en el servidor elegido. |
| **Intercalaciones** | Comprobar unicidad canónica de accesos y enlaces, comparación de términos en español y límites físicos de índices con `utf8mb4`. |
| **Rendimiento y búsqueda** | Medir planes, latencia y coste de escritura de los índices con portada, vencimiento, histórico y filtros combinados. Validar relevancia, siglas, términos cortos y palabras excluidas antes de fijar el ajuste final. |
| **Sesiones e identidad** | Validar los plazos iniciales de ARQ-07 para vencimiento absoluto e inactividad, los parámetros Argon2id, la retención y los límites de autenticación. Probar ambos vencimientos, actividad concurrente, revocación por desactivación, cambio de contraseña e incremento de privilegios, reactivación sin recuperación y purga de sesiones terminales. |
| **Archivos y recuperación** | Validar tipos MIME, límites de tamaño y carga, manejo de errores, reconciliación y restauración MySQL–S3. |
| **Privacidad y operación** | Concretar metadatos, citas y atribuciones publicables y políticas de retención y anonimización. Verificar `no-store`, la denegación pública fuera de contexto, la autorización consistente de descargas y la recuperación de ARQ-09. El acceso para futuros roles y las restauraciones editoriales no forman parte de V1.0. |

**Fuentes:** [arquitectura](architecture.md), [módulos](module-design.md), [modelo de datos](data-model.md), [visión](product-vision.md), [decisiones](decision-log.md), [requisitos funcionales](functional-requirements.md), [requisitos no funcionales](non-functional-requirements.md), [reglas de negocio](business-rules.md), [alcance del MVP](mvp-scope.md), [línea base](requirements-baseline.md) y [riesgos y dependencias](risk-register.md).
