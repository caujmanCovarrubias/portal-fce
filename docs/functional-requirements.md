# Requisitos funcionales | Functional Requirements | Funktionale Anforderungen

**Tarea:** REQ-03 · EP-01  
**Estado:** catálogo aprobado (91 requisitos). La prioridad del MVP se documenta en [mvp-scope.md](mvp-scope.md). Se incorpora la precisión sobre RF-041 aprobada en REQ-08.

## MOD-01 — Usuarios y seguridad

| ID | Requisito |
|---|---|
| RF-001 | Iniciar sesión. |
| RF-002 | Cerrar sesión. |
| RF-003 | Cambiar y recuperar contraseñas. |
| RF-004 | Administrar usuarios. |
| RF-005 | Administrar roles y permisos. |
| RF-006 | Restringir permisos por unidad institucional. |
| RF-007 | Desactivar cuentas de usuario. |

## MOD-02 — Gestión de publicaciones

| ID | Requisito |
|---|---|
| RF-008 | Crear publicaciones. |
| RF-009 | Modificar publicaciones. |
| RF-010 | Guardar publicaciones como borradores. |
| RF-011 | Previsualizar publicaciones. |
| RF-012 | Publicar inmediatamente. |
| RF-013 | Programar publicaciones. |
| RF-014 | Retirar publicaciones. |
| RF-015 | Archivar publicaciones. |
| RF-016 | Establecer fechas de vigencia. |
| RF-017 | Asignar prioridades editoriales. |
| RF-018 | Clasificar publicaciones por tipo. |
| RF-019 | Clasificar publicaciones por alcance institucional. |
| RF-020 | Asociar publicaciones con una o varias carreras. |
| RF-021 | Asociar publicaciones con públicos destinatarios. |
| RF-022 | Incorporar categorías y palabras clave. |
| RF-023 | Incorporar información estructurada según el contenido. |
| RF-024 | Registrar fuentes de información. |
| RF-025 | Identificar al responsable de la publicación. |
| RF-026 | Identificar al proveedor de la información. |
| RF-027 | Mostrar la fecha de última actualización. |
| RF-028 | Detectar posibles publicaciones duplicadas. |

## MOD-03 — Catálogos administrables

| ID | Requisito |
|---|---|
| RF-029 | Administrar carreras. |
| RF-030 | Administrar tipos de publicaciones. |
| RF-031 | Administrar categorías temáticas. |
| RF-032 | Administrar públicos destinatarios. |
| RF-033 | Activar y desactivar elementos de los catálogos. |

## MOD-04 — Gestión documental

| ID | Requisito |
|---|---|
| RF-034 | Cargar documentos e imágenes. |
| RF-035 | Registrar información descriptiva y procedencia. |
| RF-036 | Establecer visibilidad pública o privada. |
| RF-037 | Asociar documentos con múltiples publicaciones. |
| RF-038 | Consultar documentos almacenados. |
| RF-039 | Descargar documentos autorizados. |
| RF-040 | Detectar archivos duplicados. |
| RF-041 | Administrar imágenes principales y complementarias: gestión de imagen principal obligatoria en el MVP; complementarias opcionales. |

## MOD-05 — Portal público

| ID | Requisito |
|---|---|
| RF-042 | Mostrar publicaciones urgentes. |
| RF-043 | Mostrar publicaciones destacadas. |
| RF-044 | Mostrar publicaciones recientes. |
| RF-045 | Consultar el contenido completo de una publicación. |
| RF-046 | Consultar información institucional. |
| RF-047 | Consultar información de las carreras. |
| RF-048 | Consultar publicaciones históricas. |
| RF-049 | Compartir publicaciones en redes sociales. |
| RF-050 | Personalizar preferencias de consulta sin crear una cuenta. |
| RF-051 | Consultar publicaciones relacionadas. |
| RF-052 | Administrar páginas, menús y enlaces institucionales. |

## MOD-06 — Búsqueda y filtros

| ID | Requisito |
|---|---|
| RF-053 | Buscar publicaciones por palabras clave. |
| RF-054 | Filtrar por carrera. |
| RF-055 | Filtrar por tipo de publicación. |
| RF-056 | Filtrar por categoría. |
| RF-057 | Filtrar por público destinatario. |
| RF-058 | Filtrar por fechas y vigencia. |
| RF-059 | Combinar múltiples filtros. |
| RF-060 | Ordenar resultados por relevancia o fecha. |
| RF-061 | Admitir errores ortográficos básicos en las búsquedas. |

## MOD-07 — Calendario institucional

| ID | Requisito |
|---|---|
| RF-062 | Consultar el calendario institucional. |
| RF-063 | Incorporar automáticamente eventos publicados. |
| RF-064 | Mostrar fechas límite de convocatorias. |
| RF-065 | Filtrar eventos por carrera y categoría. |

## MOD-08 — Estadísticas

| ID | Requisito |
|---|---|
| RF-066 | Registrar visitas a publicaciones. |
| RF-067 | Identificar publicaciones más consultadas. |
| RF-068 | Registrar descargas de documentos. |
| RF-069 | Analizar términos de búsqueda. |
| RF-070 | Identificar búsquedas sin resultados. |
| RF-071 | Consultar estadísticas por periodos y carreras. |
| RF-072 | Visualizar indicadores mediante un panel administrativo. |

## MOD-09 — Administración y contribuciones

| ID | Requisito |
|---|---|
| RF-073 | Recibir propuestas de publicaciones mediante formularios públicos. |
| RF-074 | Recibir documentos de colaboradores externos. |
| RF-075 | Revisar y aprobar contribuciones. |
| RF-076 | Rechazar contribuciones. |
| RF-077 | Administrar parámetros generales del portal. |
| RF-078 | Registrar acciones administrativas relevantes. |
| RF-079 | Gestionar suscripciones a notificaciones. |
| RF-080 | Enviar notificaciones por correo electrónico. |

## MOD-10 — Inteligencia artificial

| ID | Requisito |
|---|---|
| RF-081 | Generar borradores de publicaciones. |
| RF-082 | Interpretar documentos escaneados mediante OCR. |
| RF-083 | Extraer información relevante de documentos. |
| RF-084 | Consultar fuentes institucionales oficiales. |
| RF-085 | Generar resúmenes de información. |
| RF-086 | Generar imágenes complementarias. |
| RF-087 | Detectar duplicados mediante análisis semántico. |
| RF-088 | Sugerir categorías y destinatarios. |
| RF-089 | Sugerir prioridades editoriales. |
| RF-090 | Sugerir fechas de vigencia. |
| RF-091 | Someter el contenido generado a revisión humana antes de publicarlo. |

## Precisiones de alcance

- La administración inicial es centralizada; el diseño debe contemplar futuros permisos por unidad, sin exigir interfaz de gestión descentralizada en V1.0.
- Las tarjetas muestran imagen representativa (si disponible), título, resumen y enlace; los archivos completos se consultan en el detalle. La capacidad de gestionar imagen principal es obligatoria, no se ha decidido que toda publicación deba contener una.
- Las publicaciones contemplan título, resumen, cuerpo, fuente, responsable, clasificación, fechas y adjuntos. Los campos específicos por tipo (fechas de evento, lugar, modalidad, requisitos, inscripción, etc.) se detallarán durante el diseño.
- La fecha original permanece; se muestra la última actualización, con indicación de información actualizada. No se exige historial completo ni recuperación de versiones; sí registro de operaciones administrativas relevantes.
- Las fuentes pueden ser correos, documentos originales o escaneados, imágenes y enlaces. En el MVP la recepción y redacción serán manuales. La consulta automatizada de fuentes oficiales y OCR quedan para una fase posterior.
- En futuras contribuciones se conservará la procedencia y la revisión humana obligatoria. Las estadísticas deberán ser agregadas y proteger la privacidad.
- Las demás áreas institucionales del portal integral requieren refinamiento funcional posterior. No se consideran exhaustivamente especificadas por este catálogo.
