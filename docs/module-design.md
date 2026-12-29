# ARQ-02 — Definición de módulos y responsabilidades

**Estado:** diseño modular aprobado. Los detalles técnicos indicados como pendientes requieren refinamiento.

El monolito FastAPI de [ARQ-01](architecture.md) se organiza en seis módulos: tres de negocio, uno de lectura pública y dos transversales. Los **45 requisitos Must de V1.0 tienen exactamente un módulo responsable**. Los identificadores `BE-*` identifican módulos técnicos del backend; `MOD-*`, `RF-*`, `RN-*`, `RNF-*` y `DEC-*` conservan su significado en la línea base.

## 1. Decisiones aprobadas

- Se mantienen el monolito modular, la separación entre frontend y backend, Next.js/React/TypeScript, Python/FastAPI, MySQL, almacenamiento compatible con S3 y las sesiones de servidor con cookies seguras (DEC-013–018).
- V1.0 mantiene administración centralizada, edición manual, navegación fija y consulta pública sin cuenta. La [matriz MoSCoW corregida por REQ-08](mvp-scope.md#matriz-de-alcance) prevalece: 45 Must, 9 Should, 1 Could y 36 Won’t.
- Se aprueban las seis fronteras de este documento, la propiedad lógica de los datos y la dirección de las dependencias internas. **BE-02 define la visibilidad editorial, BE-04 controla el acceso documental y BE-05 compone las consultas públicas.** Cada módulo escribe sus propios datos y consume los contratos de los demás.
- Las entidades de este documento son conceptos bajo responsabilidad de un módulo. Las operaciones describen interfaces internas; las tablas, los contratos detallados y los endpoints permanecen fuera del alcance de ARQ-02.

## 2. Módulos del backend

### BE-01 — Identidad y autorización · Transversal

- **Objetivo y límites.** Identificar al actor y decidir si puede ejecutar una acción para un alcance institucional dado. El módulo propietario aporta el alcance del recurso; Identidad no consulta publicaciones, documentos ni catálogos para reconstruirlo.
- **MVP y trazabilidad.** Inicio y cierre de sesión del administrador central (RF-001–002). Aplica sesiones de servidor, cookies seguras y autorización en backend (DEC-008, DEC-016; RN-001–007; RNF-001–006). El alta inicial del administrador es una necesidad operativa. Preparar el alcance por unidad no convierte RF-006 en Must ni exige un panel de usuarios o roles.
- **Entidades propias.** Cuenta, credencial de autenticación, sesión, rol y asignación de rol. En V1.0 el alcance del administrador central es global e implícito; no se persiste una asignación por unidad.
- **Dependencias e interfaces.** Usa BE-06 para registrar una acción administrativa relevante. Expone *iniciar sesión*, *cerrar y revocar sesión*, *resolver actor autenticado* y *autorizar acción para actor y alcance*.
- **Pruebas necesarias.** Credenciales válidas e inválidas, límites de intentos, revocación efectiva al salir, rechazo de sesiones vencidas o cuentas inactivas, protección CSRF en integración con el adaptador web y denegación cuando falte permiso o el alcance no corresponda.
- **Ampliación.** Cambio y recuperación de contraseña y gestión de desactivación (RF-003 y RF-007, *Should*); administración de usuarios, roles y delegación por unidad en el incremento correspondiente (RF-004–006).

### BE-02 — Publicaciones · Negocio

- **Objetivo y límites.** Controlar el contenido y el ciclo editorial. Define el estado efectivo y la elegibilidad para consulta pública y portada. Asigna la prioridad; BE-05 la usa para distribuir las tarjetas.
- **MVP y trazabilidad.** Crear, editar, guardar borradores, publicar inmediatamente, retirar, archivar, aplicar vencimiento automático, clasificar, asignar prioridad, conservar fuente y responsable y registrar la última actualización (RF-008–010, RF-012, RF-014–022, RF-024–025 y RF-027; RN-009–018, RN-020–029 y RN-031–033, según el incremento). El enlace permanente es único y se conserva la fecha original. El vencimiento automático es independiente de la programación futura.
- **Entidades propias.** Publicación, estado y fechas editoriales, prioridad, enlace permanente, referencia al responsable, fuentes editoriales, palabras clave y asignaciones de carrera, destinatario y categoría. Una fuente que remite a un archivo referencia un documento de BE-04 sin replicar sus metadatos ni su política de acceso.
- **Dependencias e interfaces.** BE-01 autoriza, BE-03 valida clasificaciones, BE-04 gestiona vínculos documentales y BE-06 registra operaciones relevantes. Expone *guardar borrador*, *editar*, *publicar*, *retirar*, *archivar*, *aplicar vencimientos* y un *contrato de lectura editorial* con criterios de elegibilidad y campos publicables. BE-05 usa ese contrato para acceder a los datos editoriales.
- **Pruebas necesarias.** Transiciones válidas e inválidas, condiciones de publicación, prioridad autorizada, alcance de carrera o facultativo para varias carreras, enlace único, conservación de la fecha original y registro de última modificación. Verificar el instante de vencimiento incluso si se retrasa la actualización persistida del estado.
- **Coordinación de DO-07 (ARQ-10, I-01).** BE-02 comprueba permisos, estado y ETag y coordina una sola transacción. BE-04 escribe los vínculos y la designación. Si el cambio es efectivo, BE-02 actualiza la fecha editorial y coordina AU-01.
- **Ampliación.** Previsualización, campos particulares por tipo e identificación separada del proveedor de la información (RF-011, RF-023 y RF-026, *Should*); programación y advertencias de posibles duplicados según V1.1 (RF-013 y RF-028; RN-019, RN-023 y RN-030).

### BE-03 — Catálogos · Negocio

- **Objetivo y límites.** Mantener el vocabulario administrable del portal: carreras, tipos, categorías y públicos destinatarios. Determina qué valores existen y pueden asignarse; BE-02 decide cómo se aplican a una publicación. Los estados editoriales, prioridades y niveles de alcance son valores controlados por el sistema.
- **MVP y trazabilidad.** Administrar los cuatro catálogos y activar o desactivar elementos (RF-029–033; DEC-004; RN-047–051). Desactivar impide nuevas asignaciones y conserva las existentes. La desactivación es la vía de baja en V1.0; no se eliminan elementos en uso.
- **Entidades propias.** Carrera, tipo de publicación, categoría temática y público destinatario. Las asignaciones a publicaciones pertenecen a BE-02.
- **Dependencias e interfaces.** Usa BE-01 para autorizar y BE-06 para auditar cambios. Expone *crear o actualizar elemento*, *activar o desactivar*, *listar opciones asignables* y *resolver referencias históricas*, aunque el elemento esté inactivo.
- **Pruebas necesarias.** Identificadores únicos, administración autorizada, rechazo de nuevas asignaciones de elementos inactivos y conservación de etiquetas y asociaciones históricas. Verificar el contrato desde BE-02 y BE-05.
- **Ampliación.** Refinar catálogos conforme crezcan las áreas institucionales, preservando las referencias históricas. Los campos particulares por tipo siguen siendo responsabilidad de BE-02.

### BE-04 — Gestión documental · Negocio

- **Objetivo y límites.** Gestionar metadatos, procedencia, visibilidad, vínculos y acceso a los binarios en S3. Decide qué archivo y metadatos pueden exponerse en el contexto verificado, sin consultar de vuelta a BE-02. El acceso público independiente está denegado. DO-05 permite la descarga administrativa del repositorio con autorización vigente según ARQ-07.
- **MVP y trazabilidad.** Cargar documentos e imágenes, registrar descripción y procedencia, fijar visibilidad, reutilizar documentos en varias publicaciones, consultar el repositorio, descargar con autorización y gestionar la imagen principal (RF-034–039 y RF-041; DEC-005, DEC-018; RN-038–042 y RN-044–046). Gestionar la imagen principal es obligatorio; incluirla en cada publicación no lo es. Un adjunto privado sigue siendo privado aunque se vincule a una publicación pública.
- **Entidades propias.** Documento, metadatos y procedencia documental, referencia al objeto S3 y vínculo documento–publicación con su función, como adjunto o imagen principal. BE-02 coordina el cambio editorial; BE-04 es el único que escribe el vínculo.
- **Dependencias e interfaces.** Usa BE-01 para administración y descargas protegidas, BE-06 para registrar operaciones relevantes y un adaptador de infraestructura para S3. Expone *registrar carga confirmada*, *consultar repositorio*, *asociar o desvincular*, *asignar o quitar imagen principal* y *resolver metadatos y descarga autorizada*. En el flujo público recibe un contexto comprobado dentro del backend; no confía en un indicador de visibilidad remitido por el cliente.
- **Pruebas necesarias.** Límites de carga, validación de contenido, fallos parciales y reintentos entre MySQL y S3, reutilización de archivos, sustitución de imagen principal y prohibición de borrar archivos asociados. Verificar que los enlaces directos, respuestas y metadatos públicos no expongan adjuntos privados. El retiro debe revocar el acceso concedido por el vínculo con esa publicación, sin afectar otros vínculos que sigan autorizados.
- **Ampliación.** Las imágenes complementarias son **opcionales dentro de RF-041 e independientes de RF-040**. RF-040 (*Should*) corresponde únicamente a detección de archivos duplicados; RN-043 aplica solo si se incorpora esa funcionalidad. OCR queda para una fase posterior.

### BE-05 — Consultas públicas · Lectura

- **Objetivo y límites.** Componer portada, detalle, archivo histórico y búsqueda desde contratos de lectura. BE-02 decide la elegibilidad editorial y BE-04 el acceso documental. Next.js presenta los resultados y los enlaces para compartir.
- **MVP y trazabilidad.** Urgentes, destacados, recientes, detalle, histórico y soporte a compartir mediante enlace permanente (RF-042–045, RF-048–049). Búsqueda por palabras clave, filtros combinables por carrera, tipo, categoría, público, fechas y vigencia, y orden por relevancia o fecha (RF-053–060; DEC-003, DEC-009; RN-001, RN-024–027, RN-034–037 y RN-052–053). No repite tarjetas y omite el bloque urgente vacío.
- **Entidades propias.** Ninguna entidad transaccional. Define proyecciones de lectura para tarjetas, detalle, archivo y resultados de búsqueda. Consulta MySQL mediante contratos de lectura, sin mantener una segunda fuente de verdad editorial.
- **Dependencias e interfaces.** BE-02 aporta elegibilidad, campos públicos y enlace permanente; BE-03, etiquetas y referencias de filtros, incluidas las históricas; BE-04, metadatos y archivos autorizados. Expone *componer portada*, *obtener detalle público*, *consultar archivo*, *buscar con filtros* y *resolver un adjunto en el contexto público*. Aplica la elegibilidad antes de ordenar y paginar.
- **Pruebas necesarias.** Portada sin duplicados ni bloque urgente vacío; históricos accesibles por enlace y búsqueda pero ausentes de portada; borradores y retirados ausentes de listados, búsquedas y detalle. Integración con MySQL para relevancia, fechas, filtros y paginación. E2E de consulta, descarga autorizada y enlace compartido.
- **Ampliación.** Búsqueda avanzada y tolerancia ortográfica en V1.1 (RF-061). Información institucional y de carreras (RF-046–047, *Should*) y preferencias anónimas (RF-050, *Could*, RN-054) quedan condicionadas al alcance. Los contenidos relacionados (RF-051) y la navegación dinámica (RF-052) quedan fuera de V1.0.

### BE-06 — Auditoría · Transversal

- **Objetivo y límites.** Registrar acciones administrativas relevantes de forma uniforme y atribuible. El módulo que ejecuta la acción aporta los hechos; Auditoría valida y conserva el registro. Se mantiene separada de los registros técnicos y de las estadísticas de visitas.
- **MVP y trazabilidad.** Registro de acciones administrativas relevantes (RF-078, RNF-010). No tiene un bloque RN propio; registra acciones sujetas a reglas editoriales y de permisos sin reevaluarlas. Minimiza datos personales y evita información sensible en registros de errores (RNF-050 y RNF-052–053).
- **Entidades propias.** Registro de acción administrativa con referencias al actor y al recurso, acción, momento y contexto mínimo necesario.
- **Dependencias e interfaces.** No depende de otro módulo. Expone *registrar acción relevante* con referencias explícitas. Cuando la escritura de negocio y el registro deban ser atómicos, participan en la misma transacción MySQL. En una acción compuesta registra el caso de uso que la coordina, evitando duplicar el registro en cada llamada interna.
- **Pruebas necesarias.** Atribución correcta, ausencia de credenciales o contenido privado innecesario, consistencia ante una reversión transaccional y ausencia de registros duplicados ante reintentos en los flujos que lo requieran.
- **Ampliación.** Consulta administrativa, exportación o retención específica, sujetas a refinamiento. Las estadísticas institucionales y la analítica de visitas (RF-066–072) son una responsabilidad separada para V1.2.

## 3. Frontend y servicios transversales de infraestructura

| Componente o servicio | Responsabilidad y límite |
|---|---|
| **Portal público — Next.js** | Navegación fija, portada, detalle, archivo, filtros y resultados. Presenta tarjetas y enlaces para compartir a partir de las proyecciones públicas. La decisión de acceso corresponde a FastAPI. |
| **Panel editorial — Next.js** | Formularios de autenticación, edición, catálogos y repositorio documental. Presenta estados y errores; FastAPI valida y autoriza cada operación protegida. |
| **Adaptador web — FastAPI** | Traduce solicitudes y respuestas REST/OpenAPI, maneja cookies y aplica controles web como CSRF. Delega las decisiones de negocio a los módulos. |
| **Persistencia y archivos** | Adaptadores de MySQL y S3, migraciones y coordinación transaccional. Las reglas editoriales y de acceso corresponden a los módulos. |
| **Reloj y ejecución periódica** | Proporcionan la referencia temporal y disparan la evaluación de vencimientos según [ARQ-09 §4](infrastructure-design.md#4-arquitectura-de-alojamiento-y-despliegue). BE-02 decide y aplica la transición. |
| **Operación y calidad** | Configuración, secretos, entornos separados, observabilidad, respaldos, CI/CD y pruebas. Atienden los RNF y los criterios generales de entrega. |

## 4. Matriz y diagrama de dependencias

Las filas indican el **módulo consumidor** y las columnas el **proveedor**. Las flechas del diagrama siguen la misma dirección. FastAPI como entrada web, MySQL y S3 son infraestructura y quedan fuera de esta matriz interna.

| Consumidor ↓ / proveedor → | BE-01 Identidad | BE-02 Publicaciones | BE-03 Catálogos | BE-04 Documentos | BE-05 Consultas | BE-06 Auditoría |
|---|---|---|---|---|---|---|
| **BE-01 Identidad** | — | — | — | — | — | Registro relevante |
| **BE-02 Publicaciones** | Permisos | — | Clasificación | Vínculos | — | Acciones editoriales |
| **BE-03 Catálogos** | Permisos | — | — | — | — | Cambios de catálogo |
| **BE-04 Documentos** | Permisos | — | — | — | — | Operaciones documentales |
| **BE-05 Consultas** | — | Lectura editorial | Etiquetas y filtros | Adjuntos públicos | — | — |
| **BE-06 Auditoría** | — | — | — | — | — | — |

```mermaid
flowchart LR
    subgraph FASTAPI["FastAPI · monolito modular"]
        subgraph LECTURA["Lectura pública"]
            Q["BE-05 · Consultas públicas"]
        end
        subgraph NEGOCIO["Módulos de negocio"]
            P["BE-02 · Publicaciones"]
            C["BE-03 · Catálogos"]
            D["BE-04 · Gestión documental"]
        end
        subgraph TRANSVERSAL["Módulos transversales"]
            I["BE-01 · Identidad y autorización"]
            A["BE-06 · Auditoría"]
        end

        Q --> P
        Q --> C
        Q --> D
        P --> I
        P --> C
        P --> D
        P --> A
        C --> I
        C --> A
        D --> I
        D --> A
        I --> A
    end
```

El orden posible de proveedores a consumidores es **BE-06 → BE-01 → {BE-03, BE-04} → BE-02 → BE-05**. Para adjuntar, BE-02 aporta a BE-04 el contexto editorial. En PU-04, BE-05 coordina una sola lectura consistente en el MySQL primario: aplica la elegibilidad de BE-02 y las condiciones de vínculo y visibilidad de BE-04 con un único instante UTC. La lectura termina antes de abrir S3. Una descarga ya autorizada puede completarse después de una revocación; cada nueva solicitud vuelve a comprobar el acceso según [ARQ-05 §5](api-design.md#5-contenido-enriquecido-privacidad-y-archivos). Auditoría recibe el contexto de sus consumidores sin consultarlos.

## 5. Matriz de trazabilidad de los 45 Must

Cada requisito imprescindible de la [matriz de V1.0](mvp-scope.md#matriz-de-alcance) tiene un responsable primario. Por ejemplo, BE-04 responde por RF-039, mientras BE-05 y el frontend integran la descarga pública.

| Módulo responsable | Grupos originales | RF Must asignados | Total |
|---|---|---|---:|
| BE-01 · Identidad y autorización | MOD-01 | RF-001–002 | 2 |
| BE-02 · Publicaciones | MOD-02 | RF-008–010, RF-012, RF-014–022, RF-024–025, RF-027 | 16 |
| BE-03 · Catálogos | MOD-03 | RF-029–033 | 5 |
| BE-04 · Gestión documental | MOD-04 | RF-034–039, RF-041 | 7 |
| BE-05 · Consultas públicas | MOD-05 y MOD-06 | RF-042–045, RF-048–049, RF-053–060 | 14 |
| BE-06 · Auditoría | MOD-09 | RF-078 | 1 |
| **Total** | | | **45** |

**Resultado de la comprobación:** 45 Must asignados, 0 omitidos y 0 duplicados. La asignación verifica la cobertura del diseño; los [criterios de aceptación del MVP](mvp-scope.md#criterios-de-aceptación-generales-de-v10) y los RNF se verifican durante la implementación y la validación.

La validación integrada cubre el recorrido **iniciar sesión → clasificar y guardar borrador → adjuntar archivos público y privado → publicar → buscar y consultar → descargar solo lo autorizado → retirar y volver a comprobar el acceso**. Combina pruebas unitarias de reglas críticas, integración con MySQL y S3 y pruebas E2E en navegador (DEC-020; RNF-037–043). La integración temprana atiende DEP-07–11 y los riesgos de acceso indebido e integración de [REQ-07](risk-register.md).

## 6. Detalles técnicos pendientes

| Frente | Pendiente de definición o validación |
|---|---|
| **Ciclo editorial** | Validar transiciones, vencimiento y caché según ARQ-05, ARQ-08 y ARQ-09. La recuperación operativa no añade una transición editorial. |
| **Acceso documental** | Verificar la decisión consistente de PU-04, la autorización administrativa de DO-05 y la denegación pública fuera de contexto. La política administrativa para futuros roles queda para su incremento. |
| **Identidad y seguridad** | Validar aprovisionamiento, parámetros de sesión y CSRF y límites de autenticación según ARQ-07. |
| **Archivos y auditoría** | Formatos y tamaños exactos, reconciliación de cargas incompletas, catálogo de acciones auditables y detalles de consistencia y retención. |
| **Búsqueda** | Validar relevancia, filtros, índices y paginación sobre MySQL con datos en español, manteniendo los criterios de visibilidad editorial. |

**Fuentes:** [arquitectura general](architecture.md), [visión del producto](product-vision.md), [registro de decisiones](decision-log.md), [requisitos funcionales](functional-requirements.md), [requisitos no funcionales](non-functional-requirements.md), [reglas de negocio](business-rules.md), [alcance del MVP](mvp-scope.md), [riesgos y dependencias](risk-register.md) y [línea base de requisitos](requirements-baseline.md).
