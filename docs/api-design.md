# ARQ-05 — Contrato API REST del portal FCE–UMSS

**Estado:** diseño aprobado para V1.0. Incluye 24 operaciones HTTP (5 públicas y 19 administrativas) y un contrato interno de auditoría. No constituye la especificación OpenAPI definitiva.

## 1. Decisiones aprobadas y convenciones

- [ARQ-01](architecture.md) conserva el frontend Next.js separado, FastAPI como monolito modular, sesiones de servidor, MySQL y S3 privado. [ARQ-02](module-design.md) determina la propiedad de datos y contratos entre módulos. [ARQ-03](data-model.md) y [ARQ-04](data-dictionary.md) fijan el modelo, la privacidad por defecto y la coordinación transaccional. La [matriz corregida por REQ-08](mvp-scope.md#matriz-de-alcance) fija los 45 Must.
- El prefijo `/api/v1` identifica la versión mayor del contrato. Los cambios incompatibles requieren otra versión. Las rutas usan sustantivos en español, minúsculas y sin tildes; JSON y parámetros usan `snake_case`. `/publico` expone proyecciones para visitantes; `/admin` expone casos de uso protegidos del panel. Las tablas no se convierten automáticamente en recursos HTTP.
- JSON usa `application/json`; las cargas, `multipart/form-data`; las descargas, el tipo validado del binario; y los errores, `application/problem+json`. En escrituras se rechazan campos desconocidos o de solo lectura.
- Las respuestas administrativas, descargas y proyecciones públicas dependientes de visibilidad emiten `Cache-Control: no-store`. Las representaciones administrativas con ETag también indican `no-transform`. No se añade caché compartida hasta verificar invalidación y privacidad.

### Autenticación y autorización

La cookie de sesión es opaca, `Secure`, `HttpOnly`, `SameSite=Lax`, sin atributo `Domain`, bajo el origen común propuesto en ARQ-01. El token de sesión no se devuelve en JSON. FastAPI verifica en el servidor que la cuenta siga activa, que la sesión no esté revocada y que el instante actual sea estrictamente anterior tanto al vencimiento absoluto como al vencimiento por inactividad. Una sesión que alcanzó cualquiera de los dos límites no se renueva. FastAPI comprueba también los permisos actuales; los permisos de la interfaz no sustituyen esa comprobación. La desactivación revoca las sesiones existentes y la reactivación no las restaura. Los plazos iniciales y las actividades que renuevan la inactividad se definen en [ARQ-07](security-design.md#4-gestión-de-sesiones-y-csrf); ID-01 e ID-03 no renuevan la actividad.

Las mutaciones administrativas verifican el origen y `X-CSRF-Token`. ID-01 emite una prueba breve para el login, ligada al navegador sin crear una sesión administrativa. Tras el login, el token CSRF queda ligado a la sesión actual. El cierre revoca en servidor y elimina la cookie. Las rutas públicas ignoran las credenciales administrativas al construir sus respuestas.

## 2. Inventario de operaciones HTTP

Las rutas de las tablas se muestran sin `/api/v1`. Los códigos son las respuestas específicas de la operación; también aplican los errores comunes de la sección 7 cuando corresponda. Los nombres de esquemas se desarrollan en la sección 3.

### 2.1 Público — cinco operaciones

| ID · módulo · método y ruta | Propósito y permiso | Entrada → salida | Respuestas específicas | RF |
|---|---|---|---|---|
| **PU-01 · BE-05 · `GET /publico/portada`** | Componer bloques urgentes, destacados y recientes. Anónimo. | Sin parámetros → `PortadaPublica`. | `200`. Omite urgentes si no hay y evita tarjetas repetidas. | RF-042–044 |
| **PU-02 · BE-05 · `GET /publico/publicaciones`** | Buscar, filtrar y consultar el archivo. Anónimo. | `BusquedaPublica` → `Pagina<TarjetaPublica>`. | `200`, incluso sin resultados; `422` por filtros inválidos. | RF-048, RF-053–060 |
| **PU-03 · BE-05 · `GET /publico/publicaciones/{enlace}`** | Entregar detalle y URL canónica para compartir. Anónimo. | Enlace permanente → `DetallePublico`. | `200`; `404` si no existe o no es visible. | RF-045, RF-048–049 |
| **PU-04 · BE-04 con contexto de BE-05 · `GET /publico/publicaciones/{enlace}/documentos/{documento_id}/contenido`** | Entregar un archivo público vinculado a una publicación elegible. Anónimo, sujeto al contexto verificado. | Enlace e ID de documento → `Descarga`. | `200`; `404` uniforme para inexistencia o falta de acceso; `503` por indisponibilidad antes de la entrega autorizada. | RF-039, soporte a RF-041 y RF-045 |
| **PU-05 · BE-05 · `GET /publico/filtros`** | Entregar opciones de clasificación presentes en publicaciones elegibles. Anónimo. | Sin parámetros → `FiltrosPublicos`. | `200`, con listas vacías cuando corresponda. | RF-054–057, RF-059 |

### 2.2 Administrativo — identidad y autorización (BE-01)

| ID · método y ruta | Propósito y permiso | Entrada → salida | Respuestas específicas | RF |
|---|---|---|---|---|
| **ID-01 · `GET /admin/sesion/csrf`** | Emitir una prueba CSRF previa al login o ligada a la sesión actual. Origen autorizado; no concede permisos. | Cookie opcional → `PruebaCsrf` y, antes del login, cookie breve de prueba cuando corresponda. | `200`, `403`, `429`. | Soporte a RF-001–002 |
| **ID-02 · `POST /admin/sesion`** | Autenticar al administrador central y emitir una sesión nueva. Prueba CSRF previa válida. | `Credenciales` → `SesionIniciada` y cookie de sesión. | `200`, `401` genérico para credenciales inválidas o cuenta no habilitada, `403`, `422`, `429`. | RF-001 |
| **ID-03 · `GET /admin/sesion`** | Recuperar la identidad y capacidades vigentes para el panel. Sesión válida. | Cookie → `SesionVista`. | `200`, `401`. | Soporte a RF-001 |
| **ID-04 · `DELETE /admin/sesion`** | Revocar la sesión y limpiar la cookie. Origen autorizado; CSRF si hay una sesión que revocar. | Cookie y prueba aplicable → sin cuerpo. | `204`, también si ya no hay sesión válida; `403` si falla el control aplicable. | RF-002 |

### 2.3 Administrativo — publicaciones (BE-02)

| ID · método y ruta | Propósito y permiso | Entrada → salida | Respuestas específicas | RF |
|---|---|---|---|---|
| **ED-01 · `GET /admin/publicaciones`** | Listar publicaciones para trabajo editorial. `publicaciones.leer`. | Paginación y `estado?` efectivo → `Pagina<FilaEditorial>`, por última modificación e ID descendentes. | `200`, `422`. | Soporte a RF-008–010, RF-014–015 |
| **ED-02 · `POST /admin/publicaciones`** | Crear borrador con enlace generado por el backend. `publicaciones.crear`; si el responsable no es el actor, exigir además `publicaciones.asignar_responsable`. Una fuente documental requiere permiso de consulta. | `BorradorNuevo` → `PublicacionAdmin`, `Location` y `ETag` de ED-03. | `201`, `409` para conflicto no resuelto, `422`. | RF-008, RF-010, RF-016, RF-018–022, RF-024–025 |
| **ED-03 · `GET /admin/publicaciones/{publicacion_id}`** | Leer datos estructurados para editar. `publicaciones.leer` sobre el recurso. | ID → `PublicacionAdmin` y `ETag`. | `200`, `404`. | Soporte a RF-009, RF-025, RF-027 |
| **ED-04 · `PATCH /admin/publicaciones/{publicacion_id}`** | Editar o transicionar de forma condicional. Permiso según variante; cambiar el vencimiento de una vigente requiere además `publicaciones.archivar`. | ID, `If-Match`, `EdicionEditorial` o `TransicionEditorial` → `PublicacionAdmin` y `ETag`. | `200`, `403`, `404`, `409`, `412`, `422`, `428`. | RF-009–010, RF-012, RF-014–022, RF-024–025, RF-027 |

`editar` requiere `publicaciones.editar` y, si cambia la prioridad, `publicaciones.priorizar`. Cambiar el responsable a otra cuenta requiere `publicaciones.asignar_responsable`. Referenciar un documento como fuente requiere permiso para consultarlo. Las transiciones exigen `publicaciones.publicar`, `publicaciones.archivar` o `publicaciones.retirar`, respectivamente. ED-03 no habilita previsualización pública de borradores (RF-011, *Should*).

En la variante `editar`, FastAPI compara el `vence_en` solicitado con el actual y comprueba el estado efectivo bajo el bloqueo de la publicación. Fijar, adelantar, posponer o quitar el vencimiento de una publicación vigente exige `publicaciones.archivar` además de `publicaciones.editar`, aunque la fecha propuesta sea futura. Omitir `vence_en`, enviar el mismo valor o preparar la vigencia de un borrador no exige ese permiso adicional. Si falta el permiso requerido, ED-04 devuelve `403` sin aplicar cambios. El vencimiento automático sigue siendo una operación interna.

### 2.4 Administrativo — catálogos (BE-03)

`{catalogo}` es obligatorio y cerrado: `carreras`, `tipos-publicacion`, `categorias` o `destinatarios`. Un nombre fuera de este conjunto no identifica un recurso de la API.

| ID · método y ruta | Propósito y permiso | Entrada → salida | Respuestas específicas | RF |
|---|---|---|---|---|
| **CA-01 · `GET /admin/catalogos/{catalogo}`** | Listar elementos. `catalogos.leer`. | Catálogo, paginación, `activo?` booleano → `Pagina<ElementoCatalogo>`, por nombre ascendente e ID como desempate. | `200`, `404`, `422`. | RF-029–033 |
| **CA-02 · `POST /admin/catalogos/{catalogo}`** | Crear un elemento activo. `catalogos.gestionar`. | Catálogo, `CatalogoNuevo` → `ElementoCatalogo`, `Location` y `ETag` de CA-03. | `201`, `404`, `422`. | RF-029–032 |
| **CA-03 · `GET /admin/catalogos/{catalogo}/{elemento_id}`** | Leer un elemento y su versión. `catalogos.leer`. | Catálogo e ID → `ElementoCatalogo` y `ETag`. | `200`, `404`. | RF-029–033 |
| **CA-04 · `PATCH /admin/catalogos/{catalogo}/{elemento_id}`** | Editar nombre, activar o desactivar. `catalogos.gestionar`. | Catálogo, ID, `If-Match`, `CatalogoEdicion` → `ElementoCatalogo` y `ETag`. | `200`, `404`, `412`, `422`, `428`. | RF-029–033 |

Desactivar impide nuevas asignaciones y conserva las previas. El contrato no incluye un borrado de catálogos.

### 2.5 Administrativo — gestión documental (BE-04)

| ID · método y ruta | Propósito y permiso | Entrada → salida | Respuestas específicas | RF |
|---|---|---|---|---|
| **DO-01 · `GET /admin/documentos`** | Listar el repositorio autorizado. `documentos.leer`. | Paginación y `visibilidad?` → `Pagina<FilaDocumento>`, por fecha de registro e ID descendentes. | `200`, `422`. | RF-038 |
| **DO-02 · `POST /admin/documentos`** | Cargar un archivo y confirmar su registro. `documentos.cargar`. | `CargaDocumento` multipart → `DocumentoAdmin`, `Location` y `ETag` de DO-03. | `201`, `413`, `415`, `422`, `503`. | RF-034–036 |
| **DO-03 · `GET /admin/documentos/{documento_id}`** | Leer metadatos administrativos. `documentos.leer` sobre el documento. | ID → `DocumentoAdmin` y `ETag`. | `200`, `404`. | RF-038 |
| **DO-04 · `PATCH /admin/documentos/{documento_id}`** | Cambiar metadatos o visibilidad sin reemplazar el binario. `documentos.editar`. | ID, `If-Match`, `DocumentoEdicion` → `DocumentoAdmin` y `ETag`. | `200`, `404`, `412`, `422`, `428`. | RF-035–036 |
| **DO-05 · `GET /admin/documentos/{documento_id}/contenido`** | Descargar desde el repositorio. `documentos.descargar` sobre el archivo. | ID → `Descarga`. | `200`, `404` si no existe o el actor no puede acceder; `503` antes de la entrega autorizada. | RF-039 |
| **DO-06 · `GET /admin/publicaciones/{publicacion_id}/documentos`** | Leer adjuntos e imagen principal. `publicaciones.leer` y `documentos.leer` en el contexto. | ID de publicación → `VinculosDocumento` y `ETag`. | `200`, `404`. | RF-037, RF-041 |
| **DO-07 · `PUT /admin/publicaciones/{publicacion_id}/documentos`** | Reemplazar adjuntos e imagen principal como una unidad. `publicaciones.editar` y `documentos.vincular` en el contexto. | ID, `If-Match`, `VinculosDocumento` completo → `VinculosDocumento` y `ETag`. | `200`, `404`, `409`, `412`, `422`, `428`. | RF-037, RF-041; efecto sobre RF-027 |

El adaptador web solo adapta HTTP. En DO-07, BE-02 coordina la transacción y BE-04 es el único escritor de los vínculos y de la designación de imagen principal. BE-04 no llama de vuelta a BE-02. DO-05 cubre al administrador central; no habilita acceso público fuera del contexto de una publicación ni define la política para futuros roles.

### 2.6 Contrato interno — auditoría (BE-06)

**AU-01 · `registrar_accion_relevante`**, sin ruta ni respuesta HTTP. Entrada: `accion` y `tipo_recurso` como códigos controlados, `recurso_id: ID`, `ocurrida_en: Instante`, `tipo_actor: humano | sistema`, `actor_id: ID` obligatorio para humano y `null` para sistema, y `contexto_minimo?: objeto` con campos permitidos. Resultado interno: registro confirmado como parte de la operación que lo requiere, o error que impide confirmar esa transacción. El caso de uso coordinador registra una acción compuesta una vez. No se guardan credenciales, tokens, binarios o copias completas de fuentes. **RF-078, RNF-010.**

## 3. Esquemas de entrada y salida

### 3.1 Tipos y reglas de presencia

| Tipo | Definición |
|---|---|
| `ID` | Cadena decimal positiva sin ceros iniciales, dentro del rango `BIGINT UNSIGNED`; los valores de ruta son obligatorios. No se usan números JSON para IDs. |
| `Enlace` | Cadena canónica de enlace permanente, en minúsculas y sin espacios, dentro de la longitud de ARQ-04. Para nuevas publicaciones, el backend genera un segmento legible con un sufijo derivado del ID. Los enlaces emitidos se conservan. `{enlace}` es obligatorio. |
| `Instante` / `Dia` | Cadena RFC 3339 con zona explícita / cadena de fecha civil `AAAA-MM-DD`. Las respuestas de instantes usan UTC. |
| `Estado` | `borrador`, `vigente`, `historica`, `retirada`. Estado público filtrable: solo `vigente`, `historica`. |
| `Prioridad` | `normal`, `destacada`, `urgente`. |
| `Alcance` | `universitario`, `facultativo`, `carrera`. |
| `Visibilidad` | `publica`, `privada`. |
| `Texto`, `URL`, `booleano`, `entero` | Cadena textual, cadena de URL, booleano JSON e entero JSON, respectivamente. Las URL de navegación públicas son HTTPS en producción; las de descarga pueden ser rutas de origen relativo. |

En los esquemas, `?` significa **se puede omitir** y `| null` significa **admite nulo**. El resto de los campos es obligatorio y no nulo; en respuestas se emite incluso un campo obligatorio y nulo. `T[]` es una lista de valores `T`, sin elementos nulos salvo indicación expresa; acepta lista vacía donde no se establezca un mínimo. Las longitudes de cadenas corresponden a ARQ-04, sujetas a validación experimental. Los objetos no admiten propiedades de escritura adicionales.

### 3.2 Identidad, editoriales y catálogos

| Esquema | Campos tipados |
|---|---|
| `Credenciales` | `identificador_acceso: Texto`; `contrasena: Texto`, no vacía. Ambos son solo de entrada. |
| `PruebaCsrf` | `token_csrf: Texto` opaco; `expira_en: Instante`. |
| `SesionVista` | `actor: {id: ID, nombre: Texto}`; `expira_en: Instante`; `capacidades: Capacidad[]`, sin repetidos. `expira_en` es el límite absoluto de la sesión; no garantiza que siga válida hasta ese instante, ya que puede invalidarse antes por inactividad, revocación o desactivación de la cuenta. `Capacidad` es uno de los permisos concretos enumerados en la sección 2. |
| `SesionIniciada` | Campos de `SesionVista` y `csrf: PruebaCsrf`, ligado a la sesión nueva. |
| `FuenteNueva` | `descripcion_fuente?: Texto | null`; `localizador?: Texto | null`; `documento_id?: ID | null`. Al menos uno debe respaldar una fuente identificable y autorizada. El servidor no visita el localizador para registrarlo. |
| `FuenteEdicion` / `FuenteVista` | Edición: `FuenteNueva` más `fuente_id?: ID` de la misma publicación. Vista: `fuente_id: ID`; `descripcion_fuente: Texto | null`; `localizador: Texto | null`; `documento_id: ID | null`. |
| `BorradorNuevo` | `titulo: Texto` no vacío; `resumen?: Texto | null`; `cuerpo?: Texto | null` (Markdown); `alcance?: Alcance | null`; `tipo_id?: ID | null`; `responsable_id?: ID`; `carrera_ids?: ID[]`; `categoria_ids?: ID[]`; `destinatario_ids?: ID[]`; `palabras_clave?: Texto[]`; `fuentes?: FuenteNueva[]`; `vence_en?: Instante | null`. Las listas omitidas comienzan vacías y el responsable omitido es el actor. No se aceptan estado, prioridad inicial, enlace ni fechas de sistema. |
| `EdicionEditorial` | `operacion: editar`; al menos uno de los campos de `BorradorNuevo`, todos opcionales en esta variante, con `fuentes?: FuenteEdicion[]`, o `prioridad?: Prioridad`. Omitir conserva el valor. Enviar una lista reemplaza la colección, no agrega implícitamente; en `fuentes`, una entrada con ID se actualiza, sin ID se crea y un ID anterior ausente de la lista enviada se quita. Se rechazan IDs ajenos o repetidos. |
| `TransicionEditorial` | `operacion: transicionar`; `estado_destino: vigente | historica | retirada`. No admite cambios simultáneos de contenido. Las dos variantes de ED-04 son excluyentes. |
| `FilaEditorial` | `id: ID`; `titulo: Texto`; `estado_efectivo: Estado`; `prioridad: Prioridad`; `ultima_modificacion_en: Instante`. |
| `PublicacionAdmin` | Campos de `FilaEditorial` más `enlace: Enlace`; `resumen: Texto | null`; `cuerpo: Texto | null` (Markdown); `estado_editorial: Estado`; `alcance: Alcance | null`; `responsable_id: ID`; `tipo_id: ID | null`; `carrera_ids: ID[]`; `categoria_ids: ID[]`; `destinatario_ids: ID[]`; `palabras_clave: Texto[]`; `fuentes: FuenteVista[]`; `creada_en: Instante`; `primera_publicacion_en: Instante | null`; `vence_en: Instante | null`. |
| `CatalogoNuevo`, `CatalogoEdicion` | Alta: `nombre: Texto`. Edición: `nombre?: Texto`, `activo?: booleano`, con al menos un campo. Nombre no vacío; no se presume único. |
| `ElementoCatalogo` | `id: ID`; `nombre: Texto`; `activo: booleano`. |

### 3.3 Documentales y públicos

| Esquema | Campos tipados |
|---|---|
| `CargaDocumento` | Multipart: `archivo` como una única parte binaria obligatoria, `procedencia: Texto`, `descripcion?: Texto`, `visibilidad?: Visibilidad` (por defecto `privada`). Los campos de texto deben ir como partes de texto; su ausencia no se sustituye por la cadena `null`. |
| `DocumentoEdicion` | `descripcion?: Texto | null`; `procedencia?: Texto`; `visibilidad?: Visibilidad`; al menos uno. No admite otro archivo, tipo MIME ni clave de objeto. |
| `FilaDocumento` | `id: ID`; `nombre_original: Texto`; `descripcion: Texto | null`; `formato_validado: Texto` (MIME); `tamano: entero` positivo en bytes, dentro del límite operativo y del rango exacto de números JSON; `visibilidad: Visibilidad`; `registrado_en: Instante`. |
| `DocumentoAdmin` | Campos de `FilaDocumento` más `procedencia: Texto`. La clave S3 no forma parte del contrato, ni siquiera en administración. |
| `VinculosDocumento` | `documento_ids: ID[]` sin duplicados; `imagen_principal_id: ID | null`. En `PUT` ambos son obligatorios y, si hay imagen, debe pertenecer a la lista. |
| `Descarga` | Flujo binario, no JSON. Encabezados: `Content-Type` validado, `Content-Disposition` seguro, `X-Content-Type-Options: nosniff` y `Content-Length` cuando se conozca. |
| `ReferenciaPublica` | `id: ID`; `nombre: Texto` publicable del catálogo. |
| `ArchivoPublico` | `id: ID` del documento autorizado; `etiqueta: Texto` permitida o neutra; `url_contenido: URL` a PU-04 en el contexto actual. |
| `TarjetaPublica` | `titulo: Texto`; `resumen: Texto`; `enlace: Enlace`; `url_canonica: URL` de Next.js; `primera_publicacion_en: Instante`; `ultima_actualizacion_en: Instante | null` (nulo si no hay modificación posterior a publicar); `imagen_principal: ArchivoPublico | null`. |
| `PortadaPublica` | `urgentes?: TarjetaPublica[]`, omitir si no hay; `destacadas: TarjetaPublica[]`; `recientes: TarjetaPublica[]`. |
| `DetallePublico` | Campos de `TarjetaPublica` más `cuerpo: Texto` (HTML sanitizado de la sección 5); `clasificacion: {alcance: Alcance, tipo: ReferenciaPublica, carreras: ReferenciaPublica[], categorias: ReferenciaPublica[], destinatarios: ReferenciaPublica[]}`; `adjuntos: ArchivoPublico[]`. |
| `FiltrosPublicos` | `carreras: ReferenciaPublica[]`; `tipos: ReferenciaPublica[]`; `categorias: ReferenciaPublica[]`; `destinatarios: ReferenciaPublica[]`. Solo referencias de publicaciones elegibles, incluidas las históricas. |
| `Pagina<T>` | `items: T[]`; `pagina: entero` positivo; `tamano: entero` positivo; `total: entero` no negativo sobre el conjunto visible y filtrado. Una página sin elementos devuelve `200` con lista vacía. |

### 3.4 Ejemplos JSON representativos

Datos ficticios. **ID-02**, respuesta; la cookie de sesión viaja por separado, mediante `Set-Cookie`:

```json
{
  "actor": {"id": "7", "nombre": "Administración editorial"},
  "expira_en": "2026-12-22T18:30:00Z",
  "capacidades": ["publicaciones.leer", "publicaciones.editar"],
  "csrf": {"token_csrf": "token-opaco-de-ejemplo", "expira_en": "2026-12-22T18:30:00Z"}
}
```

**ED-02**, entrada:

```json
{
  "titulo": "Taller de orientación académica",
  "resumen": "Sesión informativa de la Facultad.",
  "cuerpo": "## Información\n\nLa sesión es **gratuita**.",
  "alcance": "facultativo",
  "tipo_id": "3",
  "carrera_ids": ["8", "9"],
  "fuentes": [{"descripcion_fuente": "Comunicado interno de la Oficina Educativa"}]
}
```

**ED-04**, entrada de transición; el ETag de ED-03 va en `If-Match`, no en el cuerpo:

```json
{"operacion": "transicionar", "estado_destino": "vigente"}
```

**DO-07**, entrada y representación confirmada; el ETag de DO-06 va en `If-Match`:

```json
{"documento_ids": ["42", "43"], "imagen_principal_id": "42"}
```

**DO-03**, salida administrativa con procedencia de un archivo privado:

```json
{
  "id": "43",
  "nombre_original": "respaldo-interno.pdf",
  "descripcion": null,
  "formato_validado": "application/pdf",
  "tamano": 184320,
  "visibilidad": "privada",
  "registrado_en": "2026-12-22T14:50:00Z",
  "procedencia": "Archivo interno de la Oficina Educativa"
}
```

**PU-03**, detalle público. La fuente interna del ejemplo de alta no aparece en la respuesta:

```json
{
  "titulo": "Taller de orientación académica",
  "resumen": "Sesión informativa de la Facultad.",
  "enlace": "taller-orientacion-academica-17",
  "url_canonica": "https://portal.example/publicaciones/taller-orientacion-academica-17",
  "primera_publicacion_en": "2026-12-22T15:00:00Z",
  "ultima_actualizacion_en": "2026-12-22T15:30:00Z",
  "imagen_principal": {
    "id": "42",
    "etiqueta": "Imagen del taller",
    "url_contenido": "/api/v1/publico/publicaciones/taller-orientacion-academica-17/documentos/42/contenido"
  },
  "cuerpo": "<h2>Información</h2><p>La sesión es <strong>gratuita</strong>.</p>",
  "clasificacion": {
    "alcance": "facultativo",
    "tipo": {"id": "3", "nombre": "Aviso"},
    "carreras": [{"id": "8", "nombre": "Economía"}, {"id": "9", "nombre": "Ingeniería Comercial"}],
    "categorias": [],
    "destinatarios": []
  },
  "adjuntos": [
    {
      "id": "42",
      "etiqueta": "Imagen del taller",
      "url_contenido": "/api/v1/publico/publicaciones/taller-orientacion-academica-17/documentos/42/contenido"
    }
  ]
}
```

## 4. Paginación, filtros y fechas

`pagina?: entero` empieza en `1`; `tamano?: entero` tiene valor inicial `20` y máximo propuesto `100`. Estos parámetros son comunes a los listados paginados. Los booleanos de consulta se envían como `true` o `false`; solo los parámetros marcados como repetibles admiten más de un valor. Los filtros de fecha y búsqueda pública se aplican antes de contar, ordenar y paginar. Los filtros de catálogo incluyen elementos históricos si siguen referenciados por publicaciones elegibles.

| Parámetro de `BusquedaPublica` | Tipo y comportamiento |
|---|---|
| `q` | Texto opcional no nulo; se recortan espacios y se rechaza si resulta vacío. Se usa `FULLTEXT` y coincidencia de palabras clave según ARQ-04. |
| `carrera`, `tipo`, `categoria`, `destinatario` | ID repetible, opcional. OR dentro de una dimensión; AND entre dimensiones. No usar valores JSON nulos ni listas separadas por comas. |
| `estado` | Opcional; `vigente` o `historica` según estado efectivo. Ausente incluye ambos. |
| `desde`, `hasta` | `Dia` opcional, no nulo. Filtran `primera_publicacion_en` con **inicio inclusivo y fin exclusivo**. |
| `orden` | `fecha` o `relevancia`; relevancia requiere `q`. Por defecto: relevancia con texto, fecha sin texto. Para fecha: primera publicación e ID descendentes; para relevancia: puntuación de coincidencias públicas y desempate por fecha e ID. |

La API interpreta `desde` como medianoche local de ese día en `America/La_Paz` y `hasta` como medianoche local del día indicado, **excluida**. Convierte ambos límites a UTC antes de consultar. Se permite un solo límite; si vienen ambos, `desde` debe ser anterior a `hasta` o se responde `422`. Una publicación exactamente en el inicio entra; exactamente en el fin queda fuera.

Si el frontend presenta un selector de fecha final **incluida**, envía en `hasta` el **siguiente día civil** a la fecha elegida. Para buscar solo el 22 de diciembre de 2026, envía `desde=2026-12-22&hasta=2026-12-23`, que representa `[2026-12-22T04:00:00Z, 2026-12-23T04:00:00Z)`. La conversión se hace por día de calendario, sin sumar un número fijo de horas en la zona del navegador. Los instantes de respuesta se muestran en la zona institucional.

## 5. Contenido enriquecido, privacidad y archivos

### Formato admitido y prevención de XSS

- **Entrada editorial:** el `cuerpo` administrativo es Markdown restringido: párrafos, encabezados, listas, citas, énfasis, código como texto y enlaces. Se excluyen HTML crudo, imágenes embebidas, iframes, contenido activo y extensiones que inserten etiquetas o atributos arbitrarios. Los archivos e imágenes se gestionan por DO-02/07 y PU-04. Títulos, resúmenes, etiquetas y nombres son texto plano y se escapan según el contexto de salida.
- **Salida pública:** renderizar el Markdown en servidor y sanitizar **el HTML resultante** con lista permitida, antes de devolver `cuerpo`. Elementos permitidos: `p`, `h2`, `h3`, `ul`, `ol`, `li`, `blockquote`, `strong`, `em`, `code`, `pre`, `br` y `a`. Los únicos atributos admitidos son los de enlace expresamente controlados. Los enlaces admiten HTTPS, HTTP cuando se autorice o rutas internas válidas; se rechazan esquemas activos, URL relativas al protocolo, atributos de evento, estilos y destinos ofuscados no autorizados.
- **Frontera de confianza:** ni el Markdown original ni otro campo de la API se insertan como HTML arbitrario en el navegador. El frontend renderiza datos de texto con escape normal y solo el campo `cuerpo` de la proyección pública como contenido enriquecido ya sanitizado. Validación de enlaces, sanitización y una política de contenido restrictiva son controles complementarios. Queda pendiente elegir y probar bibliotecas específicas para interpretar y sanitizar Markdown/HTML.

### Proyección pública, citas y responsable

Una cita o atribución expresamente autorizada puede incorporarse al cuerpo público. La autorización de esa cita no serializa la fila de `FUENTE_INFORMACION`, sus localizadores ni su documentación. `responsable_id` identifica al responsable editorial para RF-025 y RN-011 en el contrato administrativo; el nombre de la cuenta o su identificador de acceso no se proyectan automáticamente. Las atribuciones personales requieren autorización expresa.

Se excluyen también procedencia sensible, claves S3, credenciales, verificadores y metadatos de adjuntos privados. La imagen principal privada se representa como `null`, igual que si no hubiera imagen publicable. Un documento usado solo como fuente no se lista como adjunto ni adquiere un enlace público. Búsqueda, filtros, caché y errores usan la misma frontera de visibilidad.

### Carga y descarga

- DO-02 verifica tamaño, tipo real y contenido antes de registrar el archivo. No basta el MIME declarado por el cliente. Devuelve `201` solamente después de confirmar el objeto en S3 privado y su registro en MySQL. Las cargas parciales se tratan según ARQ-04; no se mantienen transacciones MySQL abiertas durante la transferencia.
- **PU-04:** BE-05 coordina una sola lectura consistente en el MySQL primario, con un mismo instante UTC para comprobar elegibilidad efectiva, vínculo existente y documento público. No se combinan resultados de lecturas independientes. Un archivo privado, inexistente o usado solo como fuente produce el mismo `404` público.
- **DO-05:** comprobar cuenta, sesión, capacidades vigentes y acceso al documento en una transacción breve con el orden de bloqueo de ARQ-04. Confirmar la actividad de sesión al autorizar el inicio; si falla la transacción, no se inicia la descarga.
- **Transferencia (ARQ-10, C-01):** finalizar la lectura o transacción antes de abrir S3. La autorización vale solo para esa solicitud y la clave exacta del objeto. Si el cambio de acceso se confirmó antes de la decisión, la solicitud se deniega. Una descarga previamente autorizada puede completarse después de una revocación, aunque aún no haya abierto S3. Toda nueva solicitud, incluidos reintentos y reconexiones, comprueba nuevamente los permisos. Si falla S3 se aplica la respuesta de la sección 7 según se hayan enviado bytes. El contrato inicial no exige `Range` ni devuelve URL directas a S3.
- Usar nombre seguro en `Content-Disposition`; admitir presentación en línea solo para imágenes de formatos aprobados y servir los demás documentos como adjuntos. La imagen principal usa una versión preparada para web y validada según ARQ-07, servida por PU-04 con `no-store`. Quitar la designación elimina la imagen de la proyección, pero puede conservar un adjunto autorizado. Desvincular o retirar invalida el acceso en ese contexto; privatizar corta las nuevas descargas públicas del documento en todos sus contextos.

## 6. Ciclo editorial, ETag y solicitudes repetidas

### Reglas editoriales y modificación

| Origen efectivo | Destino | Operación |
|---|---|---|
| Borrador | Vigente | ED-04 publica tras validar el agregado y fija la primera publicación. |
| Vigente | Histórica | ED-04 archiva; el proceso interno hace lo mismo al vencer. Una edición que fija un vencimiento ya cumplido, pero posterior a la primera publicación, confirma como histórica en esa operación. |
| Vigente o histórica | Retirada | ED-04 retira; se excluye de consultas y se invalida la descarga por ese contexto. |

Al publicar o editar una vigente se valida el resultado completo: título, resumen, cuerpo, responsable, tipo, alcance, carreras y al menos una fuente válida. Universitario admite cero carreras; facultativo, cero o más; carrera, exactamente una. Varias carreras exigen alcance facultativo. Las asignaciones nuevas deben estar activas y las existentes mantienen sus referencias. La fecha original y el enlace son inmutables. Un vencimiento sin persistir todavía no mantiene la tarjeta en portada. La edición ordinaria y los vínculos se cambian en borrador y vigente; edición de históricas, restauración y programación no forman parte de estas operaciones.

**Cambios de adjuntos o imagen principal.** BE-02 coordina DO-07: comprueba permisos, estado y ETag bajo bloqueo y compara el conjunto normalizado con el vigente. BE-04 es el único escritor de los vínculos y la designación. Ante un cambio efectivo, BE-02 **actualiza `ultima_modificacion_en` y coordina AU-01 en la misma transacción**. Usa el instante UTC de la edición; si coincide con el anterior a la precisión de `DATETIME(6)` o el reloj retrocede, avanza el valor anterior en un microsegundo. La nueva fecha se refleja en ED-03 y, si procede, en PU-03, sin cambiar la primera publicación. Un cambio de orden o una designación repetida no cambia la fecha, no escribe auditoría y conserva el ETag si el contexto sigue igual. DO-04 no constituye una edición de los vínculos de las publicaciones que usan el documento.

### Generación y validación de ETag fuertes

1. **Generación.** Serializar la representación administrativa completa como JSON canónico UTF-8: propiedades, colecciones sin orden semántico y representación de valores normalizadas. Servir esos mismos bytes, sin recodificación de la representación en el origen o proxy para estas rutas. Generar un token opaco con SHA-256 sobre entradas delimitadas: versión del esquema, recurso/URI canónica, bytes de respuesta y, cuando corresponda, la versión contextual. Devolverlo entre comillas, sin prefijo `W/`. ED-03 incorpora la última modificación y el estado efectivo en su representación; DO-06 añade al cálculo la última modificación y el estado efectivo de la publicación. CA-03 y DO-03 versionan su propia representación. No se añaden columnas de versión ni se incluye información confidencial en claro en el encabezado.
2. **Alcance.** ED-04 usa el ETag de ED-03; CA-04, el de CA-03; DO-04, el de DO-03; DO-07, el de DO-06. Cada par opera sobre la misma URI. Un ETag de otra URI no autoriza la escritura. Las altas devuelven la etiqueta de la representación de su `Location`.
3. **Sintaxis.** Estas mutaciones requieren **exactamente una etiqueta fuerte** emitida por la API. Ausencia de `If-Match`: `428 PRECONDICION_REQUERIDA`. Comodín `*`, etiqueta débil, lista de etiquetas o sintaxis no admitida: `400 PRECONDICION_INVALIDA`. Etiqueta válida pero distinta de la versión actual: `412 VERSION_OBSOLETA`.
4. **Validación transaccional.** Tras autenticar y autorizar, adquirir los bloqueos en el orden de ARQ-04, releer la representación y sus dependencias con datos vigentes y recalcular la etiqueta **bajo el bloqueo correspondiente**. No se aprueba una escritura comparando solo la etiqueta leída antes de bloquear. ED-04 y DO-07 serializan cambios sobre la misma fila de publicación; CA-04 y DO-04 bloquean su propia entidad. Se comprueban de nuevo estado y permisos y se conserva el bloqueo hasta confirmar. La nueva etiqueta de la respuesta representa el resultado confirmado; si la transacción falla, no se emite como resultado exitoso.

### Solicitudes repetidas

- DO-07 expresa un conjunto completo. Con ETag vigente, repetir el mismo conjunto y designación es un cambio nulo. Las demás mutaciones aplican el mismo criterio para un estado ya idéntico cuando la operación sea válida. No se audita dos veces una transición ni se reabre una publicación vencida.
- Tras perder la respuesta de una mutación condicional, releer antes de repetir: el ETag anterior puede producir `412`. La comparación permite detectar el estado ya confirmado.
- ID-04 es seguro de repetir. Los `POST` de alta y carga no se reintentan automáticamente ante una respuesta ambigua; primero se consulta el recurso o listado correspondiente. No se promete deduplicación general de `POST` ni de archivos. Los reintentos de transacciones por interbloqueo siguen ARQ-04 y no repiten una transferencia S3 confirmada.

## 7. Errores y documentación OpenAPI

### `Problema` — `application/problem+json`

Campos obligatorios: `type: URL` que identifica el tipo de problema, `title: Texto`, `status: entero`, `detail: Texto`, `codigo: Texto` estable e `id_solicitud: Texto` opaco. Campo opcional: `errores?: {campo: Texto, codigo: Texto, mensaje: Texto}[]`, no nulo si está presente. Los errores usan [Problem Details](https://www.rfc-editor.org/rfc/rfc9457) y no reproducen credenciales, tokens, valores confidenciales, rutas internas, trazas ni respuestas de S3.

| Estado | Uso |
|---|---|
| `400` | Petición mal formada, JSON ilegible o `If-Match` presente pero no admitido. |
| `401` / `403` | Credenciales o sesión inválidas / permiso insuficiente o fallo CSRF. Las rutas públicas no exigen sesión. |
| `404` | Recurso inexistente o cuya existencia no puede revelarse. Misma respuesta pública en ambos casos. |
| `409` | El estado de negocio no permite el cambio, por ejemplo publicar una retirada. |
| `412` / `428` | Versión obsoleta / falta `If-Match` donde es obligatorio. |
| `413` / `415` / `422` | Tamaño excesivo / formato o tipo no admitido / esquema o valores inválidos. |
| `429` | Límite de solicitudes o intentos. `Retry-After` si se puede determinar. |
| `500` / `503` | Fallo interno genérico / dependencia temporalmente indisponible. Si falla una descarga ya iniciada, se interrumpe el flujo y no se inserta JSON en el binario. |

Ejemplo ante una edición con una versión obsoleta:

```json
{
  "type": "https://portal.example/problemas/version-obsoleta",
  "title": "Versión obsoleta",
  "status": 412,
  "detail": "Vuelve a consultar el recurso antes de actualizarlo.",
  "codigo": "VERSION_OBSOLETA",
  "id_solicitud": "solicitud-ejemplo-001"
}
```

La futura especificación **OpenAPI 3.1** de FastAPI documentará IDs de operación, esquemas públicos y administrativos separados, la unión discriminada de ED-04, consultas repetibles, cookie de sesión, CSRF, `ETag` e `If-Match`, multipart, salida binaria y errores uniformes. Las excepciones de FastAPI se ajustarán a este contrato. AU-01 se documenta como interfaz interna y no aparece como ruta. La exposición de documentación administrativa se decidirá por entorno.

## 8. Trazabilidad individual de los 45 Must

Los responsables coinciden con [ARQ-02](module-design.md#5-matriz-de-trazabilidad-de-los-45-must) y [ARQ-03](data-model.md#8-trazabilidad-individual-de-los-45-must). Una operación de otro módulo puede colaborar sin asumir la responsabilidad primaria.

| RF | Responsable | Operaciones y cobertura |
|---|---|---|
| RF-001 | BE-01 | ID-02: iniciar sesión; ID-01 prepara CSRF. |
| RF-002 | BE-01 | ID-04: revocar y cerrar sesión. |
| RF-008 | BE-02 | ED-02: crear publicación. |
| RF-009 | BE-02 | ED-03 y ED-04: leer y editar. |
| RF-010 | BE-02 | ED-02 y ED-04: crear y guardar borrador. |
| RF-012 | BE-02 | ED-04: publicación inmediata. |
| RF-014 | BE-02 | ED-04: retirar. |
| RF-015 | BE-02 | ED-04: archivar. |
| RF-016 | BE-02 | ED-02 y ED-04: fecha de vigencia y vencimiento interno. |
| RF-017 | BE-02 | ED-04: prioridad autorizada. |
| RF-018 | BE-02 | ED-02 y ED-04: tipo de publicación. |
| RF-019 | BE-02 | ED-02 y ED-04: alcance institucional. |
| RF-020 | BE-02 | ED-02 y ED-04: carreras asociadas. |
| RF-021 | BE-02 | ED-02 y ED-04: destinatarios asociados. |
| RF-022 | BE-02 | ED-02 y ED-04: categorías y palabras clave. |
| RF-024 | BE-02 | ED-02 y ED-04: fuentes y su validación. |
| RF-025 | BE-02 | ED-02, ED-03 y ED-04: responsable identificado. |
| RF-027 | BE-02 | ED-04, DO-07 y PU-03: actualizar y presentar la última modificación. |
| RF-029 | BE-03 | CA-01, CA-02, CA-03 y CA-04: carreras. |
| RF-030 | BE-03 | CA-01, CA-02, CA-03 y CA-04: tipos. |
| RF-031 | BE-03 | CA-01, CA-02, CA-03 y CA-04: categorías. |
| RF-032 | BE-03 | CA-01, CA-02, CA-03 y CA-04: destinatarios. |
| RF-033 | BE-03 | CA-04: activar o desactivar sin borrar referencias. |
| RF-034 | BE-04 | DO-02: carga de documentos e imágenes. |
| RF-035 | BE-04 | DO-02 y DO-04: descripción y procedencia. |
| RF-036 | BE-04 | DO-02 y DO-04: visibilidad. |
| RF-037 | BE-04 | DO-06 y DO-07: vínculo y reutilización documental. |
| RF-038 | BE-04 | DO-01 y DO-03: consulta de documentos almacenados. |
| RF-039 | BE-04 | DO-05 y PU-04: descargas autorizadas. |
| RF-041 | BE-04 | DO-06 y DO-07: gestión de imagen principal. |
| RF-042 | BE-05 | PU-01: urgentes. |
| RF-043 | BE-05 | PU-01: destacados. |
| RF-044 | BE-05 | PU-01: recientes. |
| RF-045 | BE-05 | PU-03: detalle autorizado. |
| RF-048 | BE-05 | PU-02 y PU-03: archivo y acceso histórico. |
| RF-049 | BE-05 | PU-03: URL canónica que el frontend usa para compartir. |
| RF-053 | BE-05 | PU-02: búsqueda por palabras clave. |
| RF-054 | BE-05 | PU-02 y PU-05: filtro de carrera. |
| RF-055 | BE-05 | PU-02 y PU-05: filtro de tipo. |
| RF-056 | BE-05 | PU-02 y PU-05: filtro de categoría. |
| RF-057 | BE-05 | PU-02 y PU-05: filtro de destinatario. |
| RF-058 | BE-05 | PU-02: filtro de fechas y vigencia. |
| RF-059 | BE-05 | PU-02: combinar filtros. |
| RF-060 | BE-05 | PU-02: ordenar por relevancia o fecha. |
| RF-078 | BE-06 | AU-01: registrar acciones relevantes. |

Este contrato no incorpora programación, previsualización pública, navegación administrable, tolerancia ortográfica ni administración descentralizada. La gestión de imagen principal es obligatoria, pero cada publicación puede prescindir de ella. Las imágenes complementarias son opcionales e independientes de RF-040.

## 9. Escenarios de prueba y pendientes

| Escenario | Comprobación |
|---|---|
| **Identidad y acceso** | Login y cierre; credenciales inválidas indistinguibles; CSRF inválido rechazado; permiso insuficiente. Con reloj controlado, comprobar `401` al alcanzar el límite absoluto o el de inactividad; la actividad válida solo desplaza el de inactividad, mientras que ID-01 e ID-03 no lo desplazan. `expira_en` permanece fijo y un valor futuro no evita el rechazo por inactividad, revocación o desactivación. Una sesión anterior sigue inválida después de reactivar la cuenta. |
| **Edición y vigencia** | Borrador incompleto privado; publicación inválida o edición que elimina la última fuente rechazadas. Con `publicaciones.editar` pero sin `publicaciones.archivar`, fijar, cambiar o quitar el vencimiento de una vigente devuelve `403` sin escrituras. Con ambas capacidades y ETag vigente se acepta el cambio si cumple las demás reglas. Omitir o conservar `vence_en`, o editarlo en un borrador, no requiere la capacidad adicional. Al vencer, la publicación sale de portada y sigue en histórico; al retirarla, pierde detalle y descarga contextual. |
| **ETag y bloqueo** | Dos solicitudes con un ETag: una confirma y la otra recibe `412`; lectura de versión bajo bloqueo; rechazo de `*`, etiquetas débiles, listas y cruces de recurso; `428` si falta el encabezado. Un fallo revierte actualización y auditoría. |
| **Cambio documental y fecha** | Añadir o quitar un adjunto o cambiar la imagen eleva la fecha editorial sin tocar la original. Reordenar la entrada o repetir una designación no cambia fecha, auditoría ni etiqueta si el contexto sigue igual. |
| **Markdown y privacidad** | HTML crudo, esquemas de enlace activos y atributos no permitidos no llegan al DOM como contenido ejecutable. El público no ve fuentes internas, procedencia, identidad de cuenta, metadatos privados ni claves S3; una cookie administrativa no cambia esa proyección. |
| **Archivos** | Multipart correcto e inválido, archivo demasiado grande, MIME no admitido, objeto S3 indisponible, vínculo ajeno e imagen privada. Reutilizar el mismo documento en otra publicación elegible conserva ese acceso. |
| **Autorización de descarga** | Retiro, desvinculación, privatización o revocación aplicable antes y después del punto de decisión. La transferencia ya autorizada puede completar; un nuevo intento vuelve a comprobar permisos. Quitar solo la designación conserva la descarga si el vínculo sigue autorizado. |
| **Fechas y búsqueda** | Instante igual a `desde` incluido; igual a `hasta` excluido. Selección de un solo día en el frontend produce el intervalo local apropiado. Probar límites de calendario, total filtrado, relevancia, términos cortos y filtros combinados. |
| **Contrato OpenAPI** | Comprobar que tipos, nulabilidad, uniones, esquemas de error, códigos y encabezados coincidan con el comportamiento de FastAPI cuando se implemente. |

**Pendientes para implementación y validación:** bibliotecas de Markdown y sanitización; parámetros de sesión y CSRF; límites de paginación, contenido e imágenes; rendimiento de búsqueda; metadatos y atribuciones publicables; comprobación de revocación y `no-store`. El acceso público independiente se deniega. Los escenarios anteriores se trasladan a la planificación Scrum según [ARQ-10 §6](architecture-review.md#6-pruebas-y-criterios-trasladados-al-product-backlog); todavía no se han ejecutado.

**Fuentes:** [arquitectura](architecture.md), [módulos](module-design.md), [modelo de datos](data-model.md), [diccionario de datos](data-dictionary.md), [visión](product-vision.md), [decisiones](decision-log.md), [requisitos funcionales](functional-requirements.md), [requisitos no funcionales](non-functional-requirements.md), [reglas de negocio](business-rules.md), [alcance](mvp-scope.md), [línea base](requirements-baseline.md) y [riesgos](risk-register.md).
