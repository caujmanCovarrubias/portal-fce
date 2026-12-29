# ARQ-06 — Diseño UI/UX del portal FCE–UMSS

**Estado:** diseño UI/UX aprobado para V1.0. La composición minimalista de la portada es definitiva para este alcance; la paleta, tipografía, iconografía, escudo y demás recursos de identidad quedan sujetos a validación institucional.

El diseño conserva [ARQ-01](architecture.md), [ARQ-02](module-design.md), las 19 tablas de [ARQ-03](data-model.md) y [ARQ-04](data-dictionary.md), y las 24 operaciones HTTP y el contrato interno de auditoría de [ARQ-05](api-design.md). La interfaz no requiere nuevas tablas, campos públicos ni operaciones de la API. Rige la [matriz de alcance corregida por REQ-08](mvp-scope.md#matriz-de-alcance).

## 1. Decisiones aprobadas

### Portal público

- **Encabezado compacto:** identificación institucional, Inicio, Publicaciones, Archivo y buscador. En teléfono, la navegación puede plegarse; la búsqueda sigue disponible desde el encabezado. Enviar una búsqueda siempre lleva a Publicaciones.
- **Urgentes:** una franja de comunicados inmediatamente debajo del encabezado, solo si PU-01 entrega publicaciones urgentes. No reserva altura cuando está vacía ni usa desplazamiento automático.
- **Destacadas:** la primera publicación del bloque tiene jerarquía principal, con fotografía opcional, título, resumen, fecha y enlace. Las adicionales usan tarjetas compactas. Se conserva el orden de PU-01; no se añade otro criterio editorial ni se exige una imagen. Si no hay destacadas, se omite el bloque.
- **Últimas publicaciones:** tarjetas de recientes sin repeticiones dentro del bloque ni con urgentes o destacadas. La portada respeta los grupos de PU-01 y no rellena huecos duplicando tarjetas.
- **Retícula de cuatro, dos y una columna** en escritorio, tableta y teléfono. La destacada principal ocupa dos columnas en escritorio y tableta y una en teléfono; puede crecer en ancho, sin una imagen de gran altura. Las tarjetas sin foto aprovechan el espacio para el texto sin incluir rellenos ni huecos.
- **Publicaciones concentra la búsqueda y los filtros** por carrera, tipo, categoría, destinatario, fechas y vigencia. La portada no repite controles de filtro, accesos rápidos ni listados de carreras.
- **Pie sencillo:** identificación institucional y, si se aprueba su información, un texto breve de contacto o referencia institucional. No replica el menú principal ni presenta módulos aplazados. No se incorporan calendario, trámites ni páginas independientes de carreras.

### Panel administrativo

Se mantienen seis vistas: acceso, publicaciones, creación, edición, catálogos y documentos. El editor visual guiado permite redactar, dar formato y gestionar clasificación, prioridad, vigencia, fuentes internas, adjuntos e imagen principal sin exigir que el usuario escriba Markdown. No es una previsualización del portal. Las fuentes y los datos de cuenta son internos; las citas y atribuciones expresamente autorizadas se incorporan al contenido público revisado.

## 2. Arquitectura de información y navegación

### Portal público

La navegación es fija. **Archivo** reutiliza Publicaciones con `estado=historica`. Un enlace compartido puede abrir el detalle directamente, sin cuenta. Cuando el visitante procede de resultados, la vuelta conserva la consulta, los filtros, el orden y la página.

```mermaid
flowchart LR
    IN["Inicio"] -->|"Buscador del encabezado"| LI["Publicaciones"]
    IN -->|"Urgente, destacada o reciente"| DE["Detalle por enlace permanente"]
    IN --> HI["Archivo: listado filtrado"]
    LI --> DE
    HI --> DE
    DE --> DO["Descarga autorizada"]
    DE --> CO["Compartir enlace canónico"]
    DE --> RE["Volver al listado con sus filtros"]
    RE --> LI
```

### Panel administrativo

Después de iniciar sesión se abre **Publicaciones**. Catálogos y Documentos son las otras entradas de navegación. **Cerrar sesión** está disponible desde todo el marco protegido. No hay tablero de estadísticas, administración de cuentas o roles ni pantalla de auditoría.

```mermaid
flowchart LR
    AC["Iniciar sesión"] --> LI["Publicaciones"]
    LI --> NU["Nueva publicación"]
    NU -->|"Guardar borrador"| ED["Editor"]
    LI --> ED
    LI --> CA["Catálogos"]
    LI --> DO["Repositorio documental"]
    ED --> FU["Fuentes internas"]
    ED --> AD["Adjuntos e imagen principal"]
    AD --> SE["Seleccionar o cargar archivo"]
    DO --> ME["Ficha, metadatos y visibilidad"]
    ED --> TR["Publicar, archivar o retirar"]
    TR --> LI
    LI --> SA["Cerrar sesión"]
    CA --> SA
    DO --> SA
    ED --> SA
```

## 3. Inventario de las nueve vistas y correspondencia con ARQ-05

Las rutas son de **Next.js**. Los identificadores de operación remiten a la API aprobada bajo `/api/v1`. Archivo, fichas y selectores son estados de vistas existentes. El marco `/admin` dirige a A1 o A2; no constituye una décima vista.

| Vista | Ruta del frontend | Objetivo y funciones | Operaciones |
|---|---|---|---|
| **P1 · Portada** | `/` | Encontrar avisos urgentes, publicaciones destacadas y últimas publicaciones. El buscador dirige a P2. | PU-01 |
| **P2 · Publicaciones y archivo** | `/publicaciones`; archivo en `/publicaciones?estado=historica` | Buscar, filtrar, ordenar y paginar. Conservar la consulta en la URL; abrir detalle. | PU-02, PU-05 |
| **P3 · Detalle** | `/publicaciones/[enlace]` | Leer contenido, consultar clasificación y fechas, compartir y descargar adjuntos autorizados. | PU-03, PU-04 |
| **A1 · Iniciar sesión** | `/admin/iniciar-sesion` | Autenticar al administrador central con un formulario breve. | ID-01, ID-02 |
| **A2 · Publicaciones** | `/admin/publicaciones` | Consultar lista por estado efectivo, crear o abrir una publicación. | ED-01 |
| **A3 · Nueva publicación** | `/admin/publicaciones/nueva` | Registrar contenido inicial y guardar un borrador. | ED-02, CA-01; DO-01 y DO-03 si se elige una fuente documental. |
| **A4 · Editor** | `/admin/publicaciones/[publicacion_id]/editar` | Editar contenido y clasificación, validar fuentes y vigencia, gestionar adjuntos e imagen principal y ejecutar transiciones. | ED-03, ED-04, CA-01, CA-03, DO-01, DO-02, DO-03, DO-06, DO-07 |
| **A5 · Catálogos** | `/admin/catalogos/[catalogo]` | Listar, crear, editar, activar o desactivar carreras, tipos, categorías y destinatarios. | CA-01, CA-02, CA-03, CA-04 |
| **A6 · Documentos** | `/admin/documentos` | Listar, cargar, consultar, modificar metadatos o visibilidad y descargar. | DO-01, DO-02, DO-03, DO-04, DO-05 |

**Marco compartido de A1–A6:** ID-03 recupera la sesión y sus capacidades, ID-01 obtiene la prueba CSRF cuando corresponde e ID-04 cierra la sesión. La interfaz muestra acciones según capacidades, pero FastAPI decide el acceso. **AU-01** registra acciones relevantes en el backend sin una ruta HTTP ni una vista de auditoría.

A2 usa el filtro por estado, no un buscador editorial. A6 y el selector documental usan visibilidad y paginación, no búsqueda textual. Para nuevas asignaciones se ofrecen catálogos activos; los elementos inactivos ya asignados se conservan y se identifican como tales.

## 4. Wireframes textuales

Los bocetos muestran orden y jerarquía. `│` separa columnas; `→` indica el siguiente bloque en la misma vista. Cambia la disposición, no las funciones.

### Portal público

| Vista | Escritorio | Tableta | Teléfono |
|---|---|---|---|
| **P1 · Portada** | `[FCE–UMSS │ Inicio · Publicaciones · Archivo │ Buscar]` → `[Franja urgente, si existe]` → `[Destacada principal: dos columnas │ Destacadas compactas: una columna cada una]` → `[Últimas publicaciones: cuatro columnas]` → `[Pie institucional breve]`. | `[FCE–UMSS │ Navegación │ Buscar]` → `[Franja urgente, si existe]` → `[Destacada principal: ancho de dos columnas]` → `[Otras destacadas: dos columnas]` → `[Últimas: dos columnas]` → `[Pie]`. | `[FCE–UMSS │ Menú │ Buscar]` → `[Urgentes, si existen]` → `[Destacada principal]` → `[Otras destacadas]` → `[Últimas: una columna]` → `[Pie]`. |
| **P2 · Publicaciones / Archivo** | `[Título · Buscar │ Ordenar]` → `[Filtros │ Total · filtros aplicados · resultados]` → `[Paginación]`. | `[Título · Buscar]` → `[Filtrar │ Ordenar]` → `[Filtros aplicados · resultados]` → `[Paginación]`. | `[Título · Buscar]` → `[Filtrar · n │ Ordenar]` → `[Total · filtros activos]` → `[Resultados]` → `[Anterior │ Siguiente]`. El panel de filtros ofrece **Aplicar**, **Limpiar** y **Cancelar**. |
| **P3 · Detalle** | `[Volver]` → `[Título · fecha original · actualización si existe]` → `[Resumen, imagen opcional y cuerpo │ Clasificación]` → `[Adjuntos │ Compartir]`. | `[Volver]` → `[Título, fechas y clasificación]` → `[Resumen, imagen opcional y cuerpo]` → `[Adjuntos y Compartir]`. | `[Volver]` → `[Título, fechas y resumen]` → `[Imagen opcional]` → `[Cuerpo]` → `[Clasificación]` → `[Adjuntos]` → `[Compartir]`. Sin barras que tapen el contenido. |

**Composición de tarjetas:** título enlazado, resumen, fecha y miniatura opcional. En la destacada principal se amplía la jerarquía del título y la superficie de lectura, no la altura de la fotografía. Si falta imagen, el texto ocupa ese espacio y no aparece un marcador vacío. La urgencia se comunica mediante el bloque, sin deducir atributos que `TarjetaPublica` no entrega. El portal no incrusta afiches completos ni PDF como noticias.

### Panel administrativo

| Vista | Escritorio | Tableta | Teléfono |
|---|---|---|---|
| **A1 · Acceso** | `[Identidad institucional]` → `[Usuario · Contraseña · Mostrar · Iniciar sesión]`, centrado. | Formulario centrado, con margen y el mismo orden. | `[Usuario]` → `[Contraseña · Mostrar]` → `[Iniciar sesión]`; errores por campo y resumen. |
| **A2 · Publicaciones** | `[Menú │ Publicaciones · Nueva publicación]` → `[Estado]` → `[Título │ Estado │ Prioridad │ Actualización │ Abrir]`. | `[Navegación plegable]` → `[Nueva publicación]` → `[Estado]` → `[Lista compacta]`. | `[Menú │ Publicaciones]` → `[Nueva publicación]` → `[Estado]` → `[Título · Estado · Fecha · Abrir]`, sin desplazamiento horizontal. |
| **A3 · Nueva publicación** | `[Volver · Nueva publicación]` → `[Título, resumen y cuerpo │ Clasificación]` → `[Fuentes internas y vigencia]` → `[Guardar borrador]`. | `[Contenido]` → `[Clasificación]` → `[Fuentes y vigencia]` → `[Guardar borrador]`. | `[Título]` → `[Resumen y texto]` → `[Clasificación, fuentes y vigencia opcionales al guardar]` → `[Guardar borrador]`. |
| **A4 · Editor** | `[Título │ Estado · Enlace público si corresponde]` → `[Contenido y fuentes │ Clasificación, prioridad y vigencia]` → `[Guardar cambios]` → `[Adjuntos, imagen principal · Guardar adjuntos]` → `[Acciones editoriales]`. | `[Título y estado]` → `[Contenido · Clasificación · Fuentes]` → `[Guardar cambios]` → `[Adjuntos e imagen]` → `[Acciones editoriales]`. | `[Estado]` → `[Contenido]` → `[Clasificación]` → `[Fuentes internas]` → `[Guardar cambios]` → `[Adjuntos · Guardar adjuntos]` → `[Acciones]`. Si hay un error, se abre la sección afectada. |
| **A5 · Catálogos** | `[Selector de catálogo │ Lista · Nuevo]` → `[Nombre │ Activo │ Editar]`; ficha al lado si hay espacio. | `[Selector]` → `[Actividad · Nuevo]` → `[Lista]` → `[Formulario]`. | `[Catálogo]` → `[Actividad]` → `[Nuevo]` → `[Nombre · Activo/Inactivo · Editar]`; formulario de una columna. |
| **A6 · Documentos** | `[Repositorio · Cargar]` → `[Visibilidad]` → `[Nombre │ Formato │ Tamaño │ Visibilidad │ Fecha]` → `[Ficha y acciones]`. | `[Repositorio · Cargar]` → `[Visibilidad]` → `[Lista]` → `[Ficha o formulario]`. | `[Repositorio]` → `[Cargar]` → `[Visibilidad]` → `[Documento · Visibilidad · Abrir]` → `[Ficha · Descargar · Guardar]`. |

El selector de archivos usado por A3 y A4 muestra los documentos autorizados con paginación y filtro de visibilidad. Puede ser un diálogo en escritorio y una vista de ancho completo en teléfono. Al cerrarlo, el foco vuelve a la acción que lo abrió. Las subidas no requieren arrastrar y soltar.

## 5. Flujos de usuario

### Visitar, buscar y compartir

1. **Leer:** abrir una tarjeta → consultar detalle, clasificación y adjuntos. Mostrar **Publicado el** y, si se devuelve una fecha posterior, **Actualizado el**.
2. **Buscar:** introducir texto en el encabezado o en Publicaciones → aplicar filtros y ordenar → abrir un resultado. Los valores de una dimensión son alternativas; las dimensiones se combinan. Al cambiar la consulta se vuelve a la primera página. Atrás y la URL conservan el contexto.
3. **Consultar archivo:** abrir Archivo → resultados históricos → detalle con su enlace permanente. La etiqueta de archivo pertenece al listado; el detalle no afirma un estado histórico si ARQ-05 no se lo proporciona.
4. **Compartir y descargar:** usar la URL canónica de Next.js para la opción de compartir y **Copiar enlace** como alternativa. El archivo se descarga desde PU-04, nunca desde un enlace directo a S3. Si deja de estar disponible, se muestra el mismo mensaje público sin revelar si existe o es privado.

La selección visual **Desde/Hasta** usa fechas civiles inclusivas. P2 envía como `hasta` el día civil siguiente a la fecha final elegida, porque PU-02 usa fin exclusivo. Se interpreta en `America/La_Paz` y sobre la primera publicación, no la última modificación. Un filtro de un solo día envía el mismo día como inicio y el siguiente como fin.

### Crear, editar, publicar, archivar y retirar

| Paso | Comportamiento |
|---|---|
| **Crear borrador** | En A3, introducir el título y lo que ya se conozca. El flujo central deriva el responsable de la sesión. **Guardar borrador** confirma ED-02 y abre A4. No se pide un enlace permanente ni completar todos los campos para guardar. |
| **Editar** | Usar **Título**, **Resumen**, **Texto**, **Clasificación**, **Fuentes internas** y **Vigencia**. Una barra de formato presenta énfasis, listas y enlaces compatibles con ARQ-05. No permite HTML arbitrario, contenido activo ni imágenes incrustadas en el cuerpo. |
| **Guardar** | **Guardar cambios** confirma contenido con ED-04; **Guardar adjuntos** confirma vínculos e imagen mediante DO-07. Son operaciones distintas. Si una falla, indicar cuál se guardó y cuál sigue pendiente. Tras cambios documentales efectivos, releer la fecha editorial mediante ED-03 sin sobrescribir la edición local no guardada. |
| **Publicar** | Si hay cambios pendientes, pedir guardarlos o descartarlos. **Publicar ahora** confirma título, alcance y exposición pública inmediata. FastAPI verifica ETag, permisos y requisitos. Mostrar **Publicación vigente** y **Ver publicación** al confirmar. |
| **Actualizar una vigente** | Informar que guardar cambia la versión pública y conserva la fecha original. Un vencimiento ya cumplido y válido lleva a histórica en la misma operación. La vigencia no se presenta como programación futura. |
| **Archivar** | Explicar que desaparece de portada y sigue disponible por enlace y búsqueda. En V1.0 se consulta como histórica, sin edición ordinaria; puede retirarse con permiso. El vencimiento también puede producir este estado automáticamente. |
| **Retirar** | Confirmar que se ocultará el detalle público y cesarán las descargas autorizadas por ese contexto. Se conserva el registro. No se presenta como borrado ni se ofrece restauración. |

### Separación de fuentes, citas y documentos

- **Fuente interna:** descripción, enlace o documento autorizado que respalda la publicación. Un documento elegido como fuente no se adjunta automáticamente. El panel indica que las filas de fuentes y la identificación de cuenta no se publican.
- **Cita o atribución pública:** se añade al cuerpo revisado solo con autorización expresa. El editor distingue claramente el texto público de las fuentes internas; no lleva al portal nombres de cuenta, localizadores internos, procedencia sensible ni claves S3.
- **Adjunto:** elegir uno existente o cargarlo con archivo y procedencia. **Privado** es el valor inicial. Las etiquetas **Público** y **Privado** se muestran con texto. **Quitar de esta publicación** modifica el vínculo y conserva el archivo del repositorio.
- **Imagen principal:** seleccionar entre los adjuntos una imagen preparada para web que cumpla los límites de formato, peso y dimensiones, o elegir **Sin imagen principal**. Quitar solo la designación deja el adjunto y su descarga si el contexto sigue autorizado. Quitar el vínculo también elimina la designación en el mismo guardado. Una imagen privada no se muestra en el portal. Si un original apto como adjunto excede los límites de imagen principal, se puede cargar una versión liviana autorizada por el mismo flujo. No se usa un PDF o afiche completo como imagen principal.
- **Visibilidad global:** al cambiarla en A6, explicar que puede afectar a otras publicaciones que usan el archivo. No mostrar un recuento de usos que la API no entrega.

## 6. Validación, estados y conflictos

| Situación | Respuesta de la interfaz |
|---|---|
| **Borrador incompleto** | Título no vacío y responsable identificado. Permitir guardar aunque falten datos para publicar. Indicar los campos requeridos en la etapa correspondiente. |
| **Publicación o edición de vigente** | Validar título, resumen, cuerpo, tipo, responsable, alcance, carreras y al menos una fuente válida. Universitario: cero carreras; facultativo: cero o más; carrera: exactamente una. Conservar las referencias históricas y no permitir nuevas asignaciones a elementos inactivos. FastAPI valida el agregado completo. |
| **Cargar archivo** | Mostrar formatos y tamaños validados para el entorno y los límites de peso y dimensiones para la imagen principal. Exigir archivo y procedencia, y explicar rechazos `413` o `415`. No asumir que el tipo declarado por el navegador garantiza el contenido real. |
| **Carga y guardado** | Mantener estructura y anunciar el estado sin desplazar el foco; prevenir clics duplicados. Mostrar progreso si se conoce y, si no, un mensaje de carga sin porcentaje ficticio. |
| **Éxito** | Mensajes contextualizados: **Borrador guardado**, **Publicación vigente**, **Adjuntos guardados** o **Documento registrado**. Mantener la tarea en curso. |
| **Vacío** | Distinguir falta inicial de datos de falta de coincidencias. Ofrecer **Nueva publicación**, **Limpiar filtros** o **Ver publicaciones** según contexto; ausencia de adjuntos no es error. |
| **`422`, `409`** | `422`: resumen enlazado a campos, sin perder entradas válidas. `409`: volver a consultar el estado y ofrecer solo acciones permitidas. |
| **`401`, `403`, `404`, `503`** | Solicitar reautenticación ante `401` y no dejar visible el editor protegido; explicar falta de permiso ante `403`; mostrar indisponibilidad uniforme ante `404` público. Permitir reintentar lecturas ante indisponibilidad. Ante un alta o carga ambigua no repetir el `POST` automáticamente: consultar primero el listado. |
| **Confirmación** | Publicar, archivar, retirar, desactivar catálogo y cambiar visibilidad documental muestran el efecto y botones **Cancelar** y la acción explícita. Advertir antes de salir con cambios no guardados. |

**Edición concurrente (`412`).** Conservar localmente lo no guardado en memoria y releer la representación. Mostrar **Versión actual** y **Mis cambios** para que el usuario revise y reaplique; no forzar el guardado con `If-Match: *` ni cambiar la etiqueta silenciosamente. Para adjuntos se comparan el conjunto y la imagen principal. ED-03 y DO-06 tienen etiquetas distintas: guardar contenido o adjuntos puede cambiar el contexto de la otra operación; releer y comparar antes de enviar cambios pendientes. Confirmar de nuevo una transición tras conflicto. Si falta el encabezado requerido (`428`), recargar la versión de edición antes de permitir otro intento. No guardar credenciales ni contenido sensible en almacenamiento persistente del navegador.

## 7. Componentes React reutilizables

| Familia | Componentes propuestos |
|---|---|
| **Marcos y navegación** | `MarcoPublico`, `MarcoAdmin`, `MenuResponsivo`, `EnlaceSaltarContenido`, `VolverAResultados`. |
| **Portada y detalle** | `EncabezadoPublico`, `FranjaUrgentes`, `BloqueEditorial`, `TarjetaPublicacion`, `DestacadaPrincipal`, `FechasPublicacion`, `ContenidoEditorial`, `AdjuntosPublicos`, `CompartirPublicacion`, `PieInstitucional`. Reciben proyecciones públicas. La destacada principal reutiliza el contenido básico de la tarjeta. |
| **Búsqueda** | `BuscadorPublico` en encabezado y P2; `PanelFiltros`, `FiltrosAplicados`, `SelectorOrden`, `Paginador` en P2. |
| **Administración** | `TablaOLista`, `EtiquetaEstado`, `FormularioPublicacion`, `EditorTextoGuiado`, `ListaFuentes`, `SelectorDocumentos`, `SelectorImagenPrincipal`, `FormularioDocumento`, `FormularioCatalogo`. |
| **Interacción** | `ResumenErrores`, `ErrorCampo`, `EstadoVacio`, `AvisoEstado`, `DialogoConfirmacion`, `ComparacionVersiones`. |

Los componentes de presentación no deciden permisos ni reproducen reglas editoriales de FastAPI. Los componentes públicos no reciben datos administrativos para ocultarlos en el navegador.

## 8. Sistema visual minimalista, responsivo y accesible

| Aspecto | Propuesta provisional |
|---|---|
| **Color** | Azul profundo `#12304A` para encabezados; verde petróleo `#0B5D57` para acción principal y enlaces; superficies `#FFFFFF` y `#F4F7FA`, texto `#1F2937`. Urgencia y error: `#B42318` sobre `#FFF1F0`; atención: `#854D0E` sobre `#FFF8E6`. No son colores oficiales. |
| **Tipografía** | Sans serif de sistema. Título de página de referencia: 36 px en escritorio y 28 px en teléfono; subtítulos de 20–24 px; cuerpo de 16 px; etiquetas y fechas de 14 px. La jerarquía usa tamaño, peso y espaciado, sin depender solo del color. |
| **Espaciado y fotografía** | Escala de 4, 8, 12, 16, 24 y 32 px. Contenido de lectura de ancho moderado, tarjetas compactas e imágenes contenidas. Reservar proporción solo si hay fotografía. No cortar títulos o resúmenes imprescindibles al ampliar texto. |
| **Iconografía** | Iconos lineales y consistentes, con nombre accesible cuando no haya texto visible. Las acciones editoriales conservan sus etiquetas visibles. |
| **Adaptación** | Referencia inicial: teléfono por debajo de 640 px, tableta entre 640 y 1023 px y escritorio desde 1024 px. Portada de 1/2/4 columnas, respectivamente. Las listas administrativas se reorganizan sin quitar funciones ni imponer desplazamiento horizontal. |

### Objetivo WCAG 2.2 AA

- **Teclado, foco y navegación:** acceso sin ratón; salto al contenido; orden lógico; indicador de foco visible y sin cubrir; retorno del foco al cerrar paneles y diálogos. El estado activo y el estado editorial se identifican por texto, no solo por color.
- **Formularios y anuncios:** etiquetas visibles, instrucciones donde se necesitan, errores vinculados a controles y aviso comprensible de carga o resultado. Inicio de sesión compatible con pegar credenciales y usar gestores de contraseñas.
- **Contraste, zoom y reflujo:** validar mínimo aplicable a texto, controles e indicador de foco. Comprobar lectura con ampliación y reflujo desde 320 px. Objetivo táctil de diseño de 44 × 44 px. Pares de color de referencia: azul/blanco 13,57:1; acción primaria/blanco 7,73:1; error 5,98:1; atención 6,47:1. Las comprobaciones de color no acreditan conformidad de la interfaz completa.
- **Imágenes y archivos:** miniaturas redundantes con el título pueden tratarse como decorativas. La información esencial permanece en el texto; una etiqueta genérica del archivo no se usa como sustituto de una descripción significativa. Los adjuntos tienen enlaces comprensibles. Un PDF escaneado no reemplaza el resumen accesible.
- **Contenido seguro:** títulos, resúmenes y etiquetas se muestran como texto. El detalle enriquece solo el `cuerpo` público sanitizado conforme a ARQ-05. No se presenta texto administrativo como HTML arbitrario.

## 9. Trazabilidad de los 45 Must

| Must | Cobertura de interfaz y contrato |
|---|---|
| RF-001–002 | A1 y marco administrativo: iniciar sesión, consultar la sesión vigente y sus capacidades, y cerrar sesión (ID-01–04). |
| RF-008–010 | A3/A4: crear, editar y guardar borrador (ED-02–04). |
| RF-012, RF-014–016 | A4: publicar, retirar, archivar y fijar vigencia (ED-04; ED-02 permite preparar el vencimiento). |
| RF-017–022 | A3/A4: tipo, alcance, carreras, públicos, categorías y palabras clave (ED-02/04 y catálogos). ED-02 crea con prioridad `normal`; cambiarla corresponde a A4 mediante ED-04. |
| RF-024–025, RF-027 | A3/A4: fuentes y responsable; A4/P3: fecha de actualización (ED-02–04, DO-07 y PU-03). |
| RF-029–033 | A5: cuatro catálogos y activación o desactivación (CA-01–04). |
| RF-034–039, RF-041 | A4/A6: carga, metadatos, visibilidad, reutilización, consulta e imagen principal; A6/P3: descargas autorizadas (DO-01–07, PU-04). |
| RF-042–045, RF-048–049 | P1: bloques de portada; P2/P3: histórico, detalle y compartir (PU-01–03). |
| RF-053–060 | P2: búsqueda, filtros simples y combinados, fechas, vigencia y orden (PU-02, PU-05). |
| RF-078 | Las acciones relevantes disparan AU-01. Sin pantalla de auditoría. |

La cobertura incluye los 45 Must, con los responsables originales de ARQ-02 y ARQ-05. Identifica superficies de usuario y sus contratos; no equivale a una implementación ni a una prueba de aceptación superada.

## 10. Validaciones pendientes y ampliaciones fuera de V1.0

**Validar en implementación:** identidad oficial y recursos gráficos autorizados; vocabulario del editor con personas sin perfil técnico; maquetación y foco en los tres tamaños; reflujo y contraste de componentes completos; parámetros de carga y paginación del entorno. Probar el recorrido editorial en teléfono —crear, añadir una fuente privada y adjuntos con distinta visibilidad, publicar, buscar, compartir, archivar y retirar— y el manejo de conflictos sin perder cambios ni exponer datos internos. Las pruebas no requieren ampliar ARQ-05.

**Fuera de la entrega imprescindible:** páginas independientes institucionales o de carreras, previsualización, imágenes complementarias, navegación administrable y trámites. Las imágenes complementarias son opcionales e independientes de RF-040. Programación, calendario y búsqueda avanzada corresponden a V1.1; estadísticas, contribuciones, notificaciones y administración descentralizada a V1.2; IA y OCR a V2.0. No se reservan accesos vacíos para esas ampliaciones en la portada.

**Fuentes:** [alcance](mvp-scope.md), [arquitectura](architecture.md), [diseño modular](module-design.md), [modelo de datos](data-model.md), [diccionario de datos](data-dictionary.md), [contrato API](api-design.md), [visión](product-vision.md), [decisiones](decision-log.md), [requisitos funcionales](functional-requirements.md), [requisitos no funcionales](non-functional-requirements.md), [reglas de negocio](business-rules.md), [línea base](requirements-baseline.md) y [riesgos](risk-register.md).
