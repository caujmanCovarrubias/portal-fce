# ARQ-03 — Modelo entidad–relación del portal FCE–UMSS

**Estado:** modelo conceptual y lógico de V1.0 aprobado. Los detalles técnicos pendientes se identifican en la sección 9.

## 1. Decisiones aprobadas

- [ARQ-01](architecture.md) y DEC-013, DEC-017 y DEC-018: un monolito modular con MySQL como fuente de verdad transaccional y almacenamiento compatible con S3 para los binarios. MySQL conserva metadatos y referencias; los archivos no se almacenan en la base de datos.
- [ARQ-02](module-design.md): BE-01 controla identidad y autorización; BE-02, contenido y visibilidad editorial; BE-03, catálogos; BE-04, acceso y vínculos documentales; BE-05, consultas públicas; y BE-06, auditoría. La propiedad de los datos y las dependencias entre módulos se mantienen.
- La [matriz corregida por REQ-08](mvp-scope.md#matriz-de-alcance) delimita V1.0 a 45 Must, 9 Should, 1 Could y 36 Won’t. V1.0 tiene administración centralizada, edición manual, consulta pública sin cuenta y navegación fija.
- ARQ-03 adopta **19 entidades**, las reglas de cardinalidad por alcance de la sección 4, la validación del resultado completo al publicar y editar una vigente, y la privacidad por defecto de fuentes y datos internos.
- Los roles se asignan con alcance global implícito en V1.0; los permisos se definen en una política versionada del backend (DEC-008 y DEC-016). Una imagen principal se designa a través de un vínculo documental existente. Auditoría conserva una referencia lógica al recurso y una FK al actor humano.
- **Ajuste originado en la revisión de seguridad ARQ-07:** se incorpora `SESION.ultima_actividad_en` como atributo obligatorio para controlar el vencimiento por inactividad desde el servidor. Se conservan las 19 entidades y sus relaciones. Véase el [diseño de seguridad](security-design.md).

## 2. Modelo conceptual

| Área | Conceptos y responsabilidades |
|---|---|
| **Identidad y autorización** | Una cuenta administrativa recibe roles y puede mantener sesiones revocables. El backend consulta el estado actual de la cuenta y sus permisos. La consulta pública no crea cuentas ni sesiones administrativas. |
| **Publicaciones** | Cada publicación tiene responsable, enlace permanente, estado y prioridad. Para publicar debe tener tipo, alcance y al menos una fuente. Puede vincularse a carreras, categorías, públicos destinatarios y palabras clave. |
| **Catálogos** | Carreras, tipos, categorías y públicos se administran por separado. Desactivarlos impide nuevas asignaciones y conserva las referencias existentes. |
| **Documentos** | Cada documento conserva su procedencia y visibilidad. Puede reutilizarse en varias publicaciones como adjunto, como respaldo de una fuente o en ambos usos. Una publicación puede designar como imagen principal uno de sus vínculos documentales. |
| **Consultas públicas** | Portada, detalle, archivo y búsqueda se calculan con datos de los módulos propietarios. BE-05 no posee entidades transaccionales ni mantiene otra copia del estado editorial. |
| **Auditoría** | Registra la acción administrativa, el actor, el instante y el recurso. Conserva evidencia de operaciones relevantes sin exigir un historial completo de versiones editoriales. |

## 3. Modelo lógico: entidades, atributos y claves

`PK` = clave primaria; `FK` = clave foránea; `UQ` = unicidad adicional a la PK. Las PK compuestas identifican una combinación única. Las FK son obligatorias salvo donde se indica lo contrario. La tabla define atributos y restricciones lógicas; los tipos físicos, longitudes e índices quedan fuera de ARQ-03.

| Entidad | Módulo y finalidad | Atributos principales | PK | FK | UQ y restricciones adicionales |
|---|---|---|---|---|---|
| `CUENTA` | BE-01 · Identidad administrativa y del responsable editorial. | `cuenta_id`, `identificador_acceso`, `nombre_identificativo`, `credencial_protegida`, `estado_cuenta`. La credencial se protege con Argon2id (RNF-002). | `cuenta_id` | — | UQ `identificador_acceso`. La inactivación conserva las referencias. |
| `SESION` | BE-01 · Sesión de servidor revocable. | `sesion_id`, `cuenta_id`, `verificador_sesion`, `creada_en`, `ultima_actividad_en` obligatoria, `expira_en` absoluta y `revocada_en` opcional. La última actividad comienza en la creación y se actualiza desde el servidor. Se guarda un verificador, no el valor de la cookie en claro. | `sesion_id` | `cuenta_id` → `CUENTA` | UQ `verificador_sesion`. |
| `ROL` | BE-01 · Perfil de autorización estable. | `rol_id`, `codigo`, `nombre`. El conjunto de permisos corresponde a una política versionada del backend. | `rol_id` | — | UQ `codigo`. Solo se reconocen códigos con una política definida. |
| `ASIGNACION_ROL` | BE-01 · Relaciona cuentas y roles. | `cuenta_id`, `rol_id`. El alcance en V1.0 es global e implícito. | (`cuenta_id`, `rol_id`) | `cuenta_id` → `CUENTA`; `rol_id` → `ROL` | La PK impide repetir la asignación. |
| `PUBLICACION` | BE-02 · Contenido, clasificación básica y ciclo editorial. | `publicacion_id`, `titulo`, `resumen`, `cuerpo`, `enlace_permanente`, `estado_editorial`, `prioridad`, `alcance`, `responsable_id`, `tipo_id`, `creada_en`, `primera_publicacion_en`, `vence_en`, `ultima_modificacion_en`. Tipo y alcance pueden faltar en borrador; la primera publicación se fija al publicar y el vencimiento es opcional. | `publicacion_id` | `responsable_id` → `CUENTA`; `tipo_id` → `TIPO_PUBLICACION`, opcional en borrador | UQ `enlace_permanente` desde su asignación. Un solo estado y una sola prioridad; prioridad inicial normal. |
| `FUENTE_INFORMACION` | BE-02 · Respaldo de una publicación. | `fuente_id`, `publicacion_id`, `descripcion_fuente`, `localizador`, `documento_id`. Al menos una descripción identificable, un localizador o un documento confirmado. | `fuente_id` | `publicacion_id` → `PUBLICACION`; `documento_id` → `DOCUMENTO`, opcional | Se exige al menos una fuente válida para publicar o editar una vigente. No se duplica la procedencia propia del documento. |
| `PALABRA_CLAVE` | BE-02 · Término editorial reutilizable. | `palabra_clave_id`, `termino`. | `palabra_clave_id` | — | UQ `termino` según la regla de comparación pendiente. |
| `PUBLICACION_CARRERA` | BE-02 · Asigna carreras específicas. | `publicacion_id`, `carrera_id`. | (`publicacion_id`, `carrera_id`) | `publicacion_id` → `PUBLICACION`; `carrera_id` → `CARRERA` | Par único por PK. Cardinalidad condicionada por `alcance`. |
| `PUBLICACION_CATEGORIA` | BE-02 · Asigna categorías temáticas. | `publicacion_id`, `categoria_id`. | (`publicacion_id`, `categoria_id`) | `publicacion_id` → `PUBLICACION`; `categoria_id` → `CATEGORIA` | Par único por PK. |
| `PUBLICACION_DESTINATARIO` | BE-02 · Asigna públicos destinatarios. | `publicacion_id`, `destinatario_id`. | (`publicacion_id`, `destinatario_id`) | `publicacion_id` → `PUBLICACION`; `destinatario_id` → `DESTINATARIO` | Par único por PK. |
| `PUBLICACION_PALABRA_CLAVE` | BE-02 · Asocia términos editoriales sin listas embebidas. | `publicacion_id`, `palabra_clave_id`. | (`publicacion_id`, `palabra_clave_id`) | `publicacion_id` → `PUBLICACION`; `palabra_clave_id` → `PALABRA_CLAVE` | Par único por PK. |
| `CARRERA` | BE-03 · Catálogo de carreras. | `carrera_id`, `nombre`, `activo`. | `carrera_id` | — | Identidad única por PK; no se presume unicidad del nombre. |
| `TIPO_PUBLICACION` | BE-03 · Catálogo de tipos editoriales. | `tipo_id`, `nombre`, `activo`. | `tipo_id` | — | Identidad única por PK. La desactivación conserva referencias. |
| `CATEGORIA` | BE-03 · Catálogo temático. | `categoria_id`, `nombre`, `activo`. | `categoria_id` | — | Identidad única por PK. La desactivación conserva referencias. |
| `DESTINATARIO` | BE-03 · Catálogo de públicos destinatarios. | `destinatario_id`, `nombre`, `activo`. | `destinatario_id` | — | Identidad única por PK. La desactivación conserva referencias. |
| `DOCUMENTO` | BE-04 · Metadatos de un objeto confirmado en S3. | `documento_id`, `clave_objeto`, `nombre_original`, `descripcion`, `formato_validado`, `tamano`, `procedencia`, `visibilidad`, `registrado_en`. | `documento_id` | — | UQ `clave_objeto` en el espacio S3 configurado para el entorno. Visibilidad obligatoria: pública o privada. |
| `PUBLICACION_DOCUMENTO` | BE-04 · Vínculo de adjunto reutilizable. | `publicacion_id`, `documento_id`. | (`publicacion_id`, `documento_id`) | `publicacion_id` → `PUBLICACION`; `documento_id` → `DOCUMENTO` | Par único por PK. BE-04 escribe el vínculo; BE-02 coordina su uso editorial. |
| `IMAGEN_PRINCIPAL` | BE-04 · Designación de un vínculo existente como imagen principal. | `publicacion_id`, `documento_id`. | `publicacion_id` | (`publicacion_id`, `documento_id`) → `PUBLICACION_DOCUMENTO`, FK compuesta | Cero o una designación por publicación. BE-04 valida el formato de imagen. Quitar la designación puede conservar el adjunto. |
| `ACCION_ADMINISTRATIVA` | BE-06 · Evidencia atribuible de una operación relevante. | `accion_id`, `accion`, `ocurrida_en`, `tipo_actor`, `actor_id`, `tipo_recurso`, `recurso_id`, `contexto_minimo`. | `accion_id` | `actor_id` → `CUENTA`, obligatorio para actor humano y ausente para acción del sistema | `tipo_recurso` y `recurso_id` forman una referencia histórica lógica, sin FK. |

## 4. Relaciones y cardinalidades

| Relación | Cardinalidades mínimas y máximas |
|---|---|
| **Cuenta — Sesión** | Una cuenta tiene `0..N` sesiones; cada sesión pertenece a `1` cuenta. |
| **Cuenta — Rol** | `0..N` en ambos sentidos mediante `ASIGNACION_ROL`. La falta de un rol autorizado impide el acceso editorial. |
| **Cuenta — Publicación** | Una cuenta responde por `0..N` publicaciones; cada publicación identifica a `1` responsable. El actor de una edición puede ser distinto del responsable editorial. |
| **Tipo — Publicación** | Un tipo clasifica `0..N` publicaciones. Cada publicación tiene `0..1` tipo en borrador y `1` al publicarse y mientras esté vigente. |
| **Publicación — Fuente — Documento** | Cada fuente pertenece a `1` publicación. Una publicación tiene `0..N` fuentes en borrador y `1..N` al publicarse y mientras esté vigente. Una fuente puede referenciar `0..1` documento; cada documento respalda `0..N` fuentes. |
| **Publicación — Carrera** | `0..N` en ambos sentidos mediante `PUBLICACION_CARRERA`, con restricciones según el alcance indicadas abajo. |
| **Publicación — Categoría, Destinatario o Palabra clave** | Cada relación es `0..N` en ambos sentidos mediante su entidad asociativa. No hay un mínimo general por publicación. |
| **Publicación — Documento** | `0..N` en ambos sentidos mediante `PUBLICACION_DOCUMENTO`. El documento puede existir en el repositorio sin estar adjunto. Usarlo como fuente no crea un adjunto. |
| **Vínculo documental — Imagen principal** | Un vínculo admite `0..1` designación; cada designación exige `1` vínculo. La PK limita a `0..1` imagen principal por publicación. El mismo documento puede designarse en distintas publicaciones. |
| **Cuenta — Acción administrativa** | Una cuenta origina `0..N` registros. Cada acción tiene `1` actor humano o `0` cuentas si se registra como acción del sistema. |

Cada fila asociativa de una relación muchos a muchos exige exactamente un padre válido en cada extremo. Su PK compuesta impide repetir la asociación.

### Carreras por alcance editorial

Estas reglas se verifican al publicar y editar una vigente. Un borrador puede estar incompleto. El alcance editorial describe la publicación y no concede permisos administrativos.

| Alcance | Carreras permitidas | Interpretación |
|---|---:|---|
| **Universitario** | `0` | Información de interés universitario general, sin selección de carreras. |
| **Facultativo** | `0..N` | Cero para interés general de la Facultad; una puede ser destinataria específica sin cambiar el alcance del contenido. Dos o más exigen alcance facultativo y conservar todas las referencias (RN-016). |
| **Carrera** | `1` | Se identifica la carrera correspondiente. Si se dirige a varias, se clasifica con alcance facultativo (RN-015–016). |

## 5. Diagrama entidad–relación

Cada arista representa una FK del inventario; la FK compuesta de `IMAGEN_PRINCIPAL` se representa como una sola relación. Las cardinalidades del diagrama son estructurales; los mínimos que dependen del estado se indican en las secciones 4 y 6. La referencia lógica al recurso auditado no se representa como FK.

```mermaid
erDiagram
    CUENTA ||..o{ SESION : mantiene
    CUENTA ||--o{ ASIGNACION_ROL : recibe
    ROL ||--o{ ASIGNACION_ROL : se_asigna
    CUENTA ||..o{ PUBLICACION : responde_por
    CUENTA |o..o{ ACCION_ADMINISTRATIVA : ejecuta
    TIPO_PUBLICACION |o..o{ PUBLICACION : tipifica
    PUBLICACION ||..o{ FUENTE_INFORMACION : cita
    DOCUMENTO |o..o{ FUENTE_INFORMACION : respalda
    PUBLICACION ||--o{ PUBLICACION_CARRERA : selecciona
    CARRERA ||--o{ PUBLICACION_CARRERA : se_asocia
    PUBLICACION ||--o{ PUBLICACION_CATEGORIA : clasifica
    CATEGORIA ||--o{ PUBLICACION_CATEGORIA : se_asocia
    PUBLICACION ||--o{ PUBLICACION_DESTINATARIO : se_dirige
    DESTINATARIO ||--o{ PUBLICACION_DESTINATARIO : se_asocia
    PUBLICACION ||--o{ PUBLICACION_PALABRA_CLAVE : etiqueta
    PALABRA_CLAVE ||--o{ PUBLICACION_PALABRA_CLAVE : se_reutiliza
    PUBLICACION ||--o{ PUBLICACION_DOCUMENTO : adjunta
    DOCUMENTO ||--o{ PUBLICACION_DOCUMENTO : se_reutiliza
    PUBLICACION_DOCUMENTO ||..o| IMAGEN_PRINCIPAL : designa
```

## 6. Integridad, ciclo de vida y normalización

- **Identidad y sesiones.** BE-01 comprueba estado activo, vencimiento absoluto y por inactividad, ausencia de revocación y permisos actuales. El cierre revoca la sesión presentada; la desactivación, un cambio de contraseña o un incremento de privilegios revocan las sesiones anteriores. Reactivar no las recupera. Las sesiones no duplican permisos y la inactivación no borra al responsable ni al actor histórico.
- **Borrador, publicación y edición.** El borrador conserva título, responsable y enlace único, aunque su clasificación esté incompleta. Al publicar o editar una vigente, BE-02 valida el resultado completo: título, resumen, cuerpo, responsable, tipo, alcance, combinación de carreras y al menos una fuente identificable. Las categorías, destinatarios, palabras clave e imagen principal son opcionales por publicación. Cambios concurrentes no pueden confirmar una vigente sin fuente o con alcance inválido. Los cambios relacionados se coordinan en una transacción MySQL, con la auditoría cuando corresponda.
- **Fechas y estado.** Los estados de V1.0 son borrador, vigente, histórica y retirada. Se conserva el enlace permanente y la fecha original; la fecha de última modificación se actualiza con las ediciones posteriores. El vencimiento, si se establece, es posterior a la primera publicación; una edición que fije un vencimiento ya cumplido deja la publicación histórica en la misma operación. Una edición ordinaria no reactiva una publicación vencida. Las fechas se guardan en UTC (RNF-047).
- **Elegibilidad pública.** El estado efectivo se deriva del estado editorial y las fechas. Si se retrasa la persistencia del vencimiento, la publicación ya vencida queda fuera de portada y es consultable como histórica. Borradores y retiradas quedan fuera de las consultas públicas. Las históricas permanecen accesibles por enlace y búsqueda, sin aparecer en los bloques principales.
- **Catálogos y referencias históricas.** Las FK restringen el borrado de elementos en uso. Las nuevas asignaciones requieren elementos activos y deben coordinarse con desactivaciones concurrentes. Las referencias existentes se conservan y siguen resolviéndose, incluida la edición de un campo no relacionado. No se guardan instantáneas de nombres anteriores.
- **Integridad documental.** BE-04 valida formato, tamaño y contenido; solo habilita documentos con carga y registro confirmados. Se impide la eliminación física mientras exista una referencia como adjunto, imagen principal o fuente. MySQL y S3 no comparten transacción: la reconciliación debe respetar los vínculos y contemplar reintentos y fallos parciales.
- **Auditoría.** BE-06 registra acciones relevantes con el mínimo contexto necesario. No duplica registros de una acción compuesta ni conserva credenciales o contenido privado innecesario. La referencia al recurso puede sobrevivir a su disponibilidad; no se borra en cascada por cambios en el recurso. Se confirma junto con la operación MySQL cuando deba existir atomicidad.

**Normalización hasta 3FN.** En 1FN, las asignaciones múltiples son filas separadas; el cuerpo de una publicación es un valor de contenido, y el binario queda en S3. En 2FN, las entidades asociativas dependen del par completo y no almacenan atributos de un extremo. En 3FN, nombres, formato, tamaño, visibilidad y demás datos descriptivos permanecen en su entidad propietaria. Una fuente registra cómo respalda a la publicación; el documento conserva su propia procedencia. La referencia lógica al recurso auditado es una excepción a la integridad referencial declarativa, no a la 3FN. El estado efectivo, las tarjetas y la relevancia de búsqueda se calculan sin duplicar datos maestros.

## 7. Fuentes, responsable editorial y exposición pública

| Dato o referencia | Uso interno | Condición de presentación pública |
|---|---|---|
| **Fuente editorial** | `FUENTE_INFORMACION` conserva el respaldo obligatorio: descripción, localizador o documento de referencia. Se excluye por defecto de la proyección pública. | Solo se presenta una cita o referencia expresamente autorizada para el contenido público. Esto no publica la fila de fuente ni autoriza sus documentos, correos o localizadores internos. |
| **Responsable editorial** | `PUBLICACION.responsable_id` identifica al responsable por una FK obligatoria a `CUENTA`, conservada aunque la cuenta quede inactiva. Es independiente del actor de cada operación. | RF-025 y RN-011 exigen identificar al responsable, pero no obligan a publicar su identidad personal. Solo se muestra una atribución expresamente autorizada; no se proyectan automáticamente el nombre interno, el identificador de acceso, la cuenta ni sus datos de autenticación. |
| **Adjunto o imagen principal** | BE-04 conserva el vínculo, la visibilidad y la referencia S3. Un documento usado solo como fuente no se convierte en adjunto. | BE-05 verifica el contexto editorial con BE-02 y solicita a BE-04 la información autorizada. El backend comprueba de nuevo el permiso en la descarga. Un archivo privado no se devuelve como adjunto, imagen, miniatura ni metadato público. |
| **Metadatos documentales** | MySQL conserva procedencia, formato, tamaño y referencia al objeto. | Se proyectan solo los campos permitidos para un documento público vinculado a una publicación públicamente accesible. Fuera de ese contexto se deniega el acceso público (ARQ-07). Claves S3, procedencia sensible y datos internos de carga quedan excluidos. |

La publicación de contenido no cambia la visibilidad de los documentos vinculados (RN-039–042). Un retiro invalida el acceso por ese contexto sin afectar otros vínculos autorizados. Respuestas públicas, caché, búsqueda, vistas previas públicas y tarjetas deben respetar las mismas restricciones. La revisión editorial de los campos públicos sigue siendo necesaria para evitar que se copie allí información confidencial.

## 8. Trazabilidad individual de los 45 Must

Los números de la última columna llevan el prefijo `RN-`, salvo que se indique otro identificador. La asignación de responsables coincide con ARQ-02; describe cobertura del diseño, no una implementación verificada.

| RF Must | Responsable | Soporte y comprobación | Reglas aplicables |
|---|---|---|---|
| RF-001 | BE-01 | `CUENTA` y `SESION`: autenticar cuenta activa y crear sesión; rol y alcance gobiernan el acceso editorial. | 002–005, 007 |
| RF-002 | BE-01 | `SESION`: revocar al cerrar sesión. | 002, 004; RNF-003 |
| RF-008 | BE-02 | `PUBLICACION`: crear contenido con título, responsable y enlace único. | 009, 011, 017 |
| RF-009 | BE-02 | Validar el resultado completo al editar y conservar la fecha original. | 009–018, 020, 033 |
| RF-010 | BE-02 | Guardar borrador privado, aun con clasificación incompleta. | 021–022 |
| RF-012 | BE-02 | Validar `PUBLICACION` y `FUENTE_INFORMACION` y confirmar publicación inmediata. | 009–012, 015–016, 020–021, 024, 028 |
| RF-014 | BE-02 | Excluir retiradas de todas las consultas públicas. | 027, 029, 037 |
| RF-015 | BE-02 | Archivar en estado histórico, conservando acceso por enlace y búsqueda. | 025–026, 037 |
| RF-016 | BE-02 | Conservar primera publicación y vencimiento opcional; validar orden temporal y archivo automático. | 025, 028; RNF-047 |
| RF-017 | BE-02 | Mantener prioridad única, inicialmente normal y modificable con permiso. | 031–033, 051 |
| RF-018 | BE-02 | Exigir FK al tipo al publicar y limitar nuevas asignaciones a tipos activos. | 010, 020, 048–049 |
| RF-019 | BE-02 | Validar alcance controlado y su combinación con carreras. | 010, 015–016, 051 |
| RF-020 | BE-02 | `PUBLICACION_CARRERA`: asociar carreras sin repetir pares. | 015–016, 048–049 |
| RF-021 | BE-02 | `PUBLICACION_DESTINATARIO`: admitir varios destinatarios. | 013, 048–049 |
| RF-022 | BE-02 | Asociar categorías y términos editoriales reutilizables. | 014, 048–049 para categorías |
| RF-024 | BE-02 | `FUENTE_INFORMACION`: conservar al menos una fuente válida al publicar o editar una vigente. | 012 |
| RF-025 | BE-02 | Identificar al responsable con FK obligatoria a `CUENTA`, aunque se desactive. | 011 |
| RF-027 | BE-02 | Exponer la última modificación editorial, separada de la primera publicación. | 018 |
| RF-029 | BE-03 | `CARRERA`: administrar carreras con identidad estable. | 047–050 |
| RF-030 | BE-03 | `TIPO_PUBLICACION`: administrar tipos conservando las referencias. | 047–050 |
| RF-031 | BE-03 | `CATEGORIA`: administrar categorías conservando las referencias. | 047–050 |
| RF-032 | BE-03 | `DESTINATARIO`: administrar públicos conservando las referencias. | 047–050 |
| RF-033 | BE-03 | Bloquear asignaciones nuevas a elementos inactivos y conservar las históricas. | 048–050 |
| RF-034 | BE-04 | `DOCUMENTO`: registrar carga confirmada y binario validado en S3. | 038, 044; RNF-007 |
| RF-035 | BE-04 | Conservar descripción y procedencia documental. | 046 |
| RF-036 | BE-04 | Mantener visibilidad propia del documento, independiente de sus vínculos. | 039–042 |
| RF-037 | BE-04 | `PUBLICACION_DOCUMENTO`: reutilizar y proteger documentos asociados. | 041, 045 |
| RF-038 | BE-04 | Consultar repositorio y metadatos según autorización. | 039–040, 046 |
| RF-039 | BE-04 | Descargar según visibilidad y contexto comprobado. | 039–042; RNF-008 |
| RF-041 | BE-04 | `IMAGEN_PRINCIPAL`: gestionar una designación opcional por publicación sin elevar visibilidad. | 039–042, 044; REQ-08 |
| RF-042 | BE-05 | Componer urgentes desde prioridad y vigencia; omitir bloque vacío. | 034–037 |
| RF-043 | BE-05 | Componer destacados desde prioridad y vigencia, sin repetir tarjetas. | 031, 035, 037 |
| RF-044 | BE-05 | Componer recientes por fecha y vigencia, sin repetir tarjetas. | 035, 037 |
| RF-045 | BE-05 | Consultar detalle por enlace permanente y proyección autorizada. | 001, 017, 022, 024, 026–027, 040–042 |
| RF-048 | BE-05 | Conservar históricas en búsqueda y detalle, fuera de portada. | 025–026, 037, 052 |
| RF-049 | BE-05 | Compartir por enlace permanente; el destino verifica acceso al consultarse. | 017, 022, 024, 026–027 |
| RF-053 | BE-05 | Buscar en contenido público y palabras clave. | 052 |
| RF-054 | BE-05 | Filtrar por carrera, incluidas referencias históricas. | 015–016, 049, 052–053 |
| RF-055 | BE-05 | Filtrar por tipo referenciado, incluso si está desactivado. | 049, 052–053 |
| RF-056 | BE-05 | Filtrar por `PUBLICACION_CATEGORIA`. | 014, 049, 052–053 |
| RF-057 | BE-05 | Filtrar por `PUBLICACION_DESTINATARIO`. | 013, 049, 052–053 |
| RF-058 | BE-05 | Filtrar por fechas y estado efectivo, incluido el vencimiento. | 025–028, 052–053 |
| RF-059 | BE-05 | Combinar varios filtros sobre el mismo conjunto público. | 052–053 |
| RF-060 | BE-05 | Ordenar por relevancia calculada o fecha sin persistir un orden paralelo. | 052; DEC-009 |
| RF-078 | BE-06 | `ACCION_ADMINISTRATIVA`: registrar actor, acción, recurso e instante. | RNF-010, RNF-050, RNF-052 |

RN-006 no exige administración descentralizada en V1.0. RN-020 se aplica a los campos exigidos en el incremento; RF-023 sigue siendo *Should*. RN-008, RN-019, RN-023 y RN-030 dependen de contribuciones, detección de duplicados editoriales o programación aplazadas. RN-043 se aplica solo con RF-040. RN-054–070 corresponden a preferencias, calendario, contribuciones o IA y no requieren tablas en el modelo base.

## 9. Riesgos y decisiones técnicas pendientes

| Frente | Riesgo o decisión pendiente |
|---|---|
| **Concurrencia e integridad editorial — RSK-06** | Definir la coordinación transaccional de cambios de alcance, carreras, fuentes y estado. Completar la tabla de transiciones y restauraciones, la edición de históricas y el mecanismo de vencimiento. |
| **Acceso y metadatos — RSK-05, RSK-07** | El acceso público fuera del contexto de una publicación se deniega en V1.0. Quedan por definir el acceso administrativo para futuros roles, los metadatos, citas y atribuciones autorizados y la invalidación de caché tras retiro o cambio de acceso. Se mantiene la exclusión por defecto de información interna. |
| **Consistencia MySQL–S3 — RSK-07, RSK-11** | Detallar formatos y tamaños, tratamiento de fallos parciales, reconciliación de cargas y restauración coordinada. Verificar que la limpieza no elimine objetos usados por adjuntos, imágenes principales o fuentes. |
| **Identidad y unicidad** | Fijar parámetros de sesión y alta inicial, y los criterios de comparación de identificadores de acceso, enlaces y términos. Mantener unicidad y autorización en backend. |
| **Auditoría y privacidad** | Definir el catálogo de acciones, retención y anonimización. Conservar trazabilidad con el menor conjunto de datos personales necesario. |
| **Búsqueda y rendimiento — RSK-14, DEP-10** | Validar relevancia, filtros e índices de MySQL con datos en español, aplicando elegibilidad antes de ordenar y paginar. Los índices no constituyen otra fuente de verdad. |

## 10. Ampliaciones futuras

| Incremento | Extensión sin anticipar entidades en V1.0 |
|---|---|
| **Opcionales de V1.0** | Las imágenes complementarias son opcionales dentro de RF-041 e independientes de RF-040. Si se incorpora RF-040 (*Should*), se añade el soporte de huella de archivos de RN-043. Los campos específicos por tipo (RF-023) y el proveedor identificado como dato separado (RF-026) quedan sujetos a priorización. |
| **V1.1** | Programación editorial con fecha independiente del vencimiento, calendario derivado de publicaciones, búsqueda avanzada y detección de duplicados aplazada. |
| **V1.2** | Unidades y asignaciones por alcance para administración descentralizada, gestión de usuarios y permisos, contribuciones, notificaciones y estadísticas. |
| **V2.0 y posteriores** | IA, OCR, automatización editorial y nuevas áreas institucionales. RF-052 queda fuera de V1.0 y su versión de entrega sigue por refinar. |

**Fuentes:** [arquitectura](architecture.md), [diseño modular](module-design.md), [requisitos funcionales](functional-requirements.md), [reglas de negocio](business-rules.md), [alcance del MVP](mvp-scope.md), [requisitos no funcionales](non-functional-requirements.md), [decisiones](decision-log.md), [línea base](requirements-baseline.md), [visión del producto](product-vision.md) y [riesgos y dependencias](risk-register.md).
