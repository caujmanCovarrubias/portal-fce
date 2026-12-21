# Reglas de negocio | Business Rules | Geschäftsregeln

**Tarea:** REQ-05 · EP-01  
**Estado:** 70 reglas aprobadas. Aplicar las reglas vinculadas a funcionalidades del incremento correspondiente. La detección de archivos duplicados (RN-043) queda vinculada a RF-040 (Should), según REQ-08.

## RN-A — Usuarios y permisos

| ID | Regla de negocio |
|---|---|
| RN-001 | Los visitantes podrán consultar información pública sin registrarse. |
| RN-002 | Solamente los usuarios autenticados y autorizados podrán administrar contenidos. |
| RN-003 | Cada cuenta deberá tener un identificador de acceso único. |
| RN-004 | Una cuenta desactivada no podrá iniciar sesión ni mantener sesiones activas. |
| RN-005 | Los permisos se determinarán mediante roles y alcance institucional. |
| RN-006 | Un administrador de carrera no podrá modificar información de otras carreras sin autorización. |
| RN-007 | El superadministrador tendrá alcance sobre todas las unidades institucionales, respetando las restricciones de seguridad. |
| RN-008 | Ningún colaborador externo podrá publicar directamente mediante el formulario público. |

## RN-B — Gestión de publicaciones

| ID | Regla de negocio |
|---|---|
| RN-009 | Toda publicación deberá tener un título. |
| RN-010 | Toda publicación deberá tener un tipo y un alcance institucional antes de publicarse. |
| RN-011 | Toda publicación deberá identificar al responsable de su publicación. |
| RN-012 | Toda publicación deberá registrar al menos una fuente de información antes de publicarse. |
| RN-013 | Una publicación podrá estar dirigida a múltiples públicos. |
| RN-014 | Una publicación podrá pertenecer a múltiples categorías temáticas. |
| RN-015 | Una publicación de alcance de carrera deberá estar asociada a una carrera. |
| RN-016 | Una publicación dirigida a varias carreras se clasificará con alcance facultativo, identificando las carreras correspondientes. |
| RN-017 | Cada publicación tendrá un enlace permanente único. |
| RN-018 | La modificación de una publicación publicada actualizará automáticamente su fecha de última modificación. |
| RN-019 | La detección de posibles duplicados generará una advertencia, sin eliminar ni fusionar contenidos automáticamente. |
| RN-020 | Los campos obligatorios dependerán del tipo de publicación. |

## RN-C — Ciclo de vida

| ID | Regla de negocio |
|---|---|
| RN-021 | Una publicación tendrá un único estado editorial en cada momento. |
| RN-022 | Los borradores serán privados. |
| RN-023 | Las publicaciones programadas permanecerán privadas hasta la fecha y hora establecidas. |
| RN-024 | Las publicaciones vigentes serán accesibles públicamente. |
| RN-025 | Una publicación con fecha de vencimiento pasará automáticamente al estado histórico al finalizar su vigencia. |
| RN-026 | Las publicaciones históricas permanecerán disponibles mediante búsquedas y enlaces permanentes. |
| RN-027 | Las publicaciones retiradas no serán accesibles públicamente. |
| RN-028 | La fecha de vencimiento deberá ser posterior a la fecha de publicación. |
| RN-029 | Una publicación podrá retirarse antes de finalizar su vigencia. |
| RN-030 | Una publicación programada podrá modificarse o cancelarse antes de su publicación. |

| Estado | Público | Portada | Versión |
|---|---|---|---|
| Borrador | No | No | V1.0 |
| Programada | No hasta fecha prevista | No | V1.1 |
| Vigente | Sí | Según prioridad | V1.0 |
| Histórica | Sí | No | V1.0 |
| Retirada | No | No | V1.0 |

Flujo aprobado a nivel conceptual: borrador → vigente o programada; programada → vigente o borrador; vigente → histórica o retirada; histórica → retirada. La tabla definitiva de transiciones, restauraciones y validaciones se completará en el diseño técnico. La vigencia automática de V1.0 no depende de habilitar programación futura.

## RN-D — Prioridades editoriales

| ID | Regla de negocio |
|---|---|
| RN-031 | Cada publicación tendrá una única prioridad: urgente, destacada o normal. |
| RN-032 | La prioridad inicial será normal. |
| RN-033 | Solamente los usuarios autorizados podrán modificar la prioridad. |
| RN-034 | Las publicaciones urgentes tendrán preferencia en la portada. |
| RN-035 | Una publicación no deberá repetirse en diferentes bloques de la portada. |
| RN-036 | Si no existen publicaciones urgentes, su bloque no deberá mostrarse. |
| RN-037 | Las publicaciones históricas o retiradas no podrán aparecer en los bloques principales de la portada. |

## RN-E — Gestión documental

| ID | Regla de negocio |
|---|---|
| RN-038 | Cada documento deberá tener un identificador único. |
| RN-039 | Todo documento deberá clasificarse como público o privado. |
| RN-040 | Los documentos privados solamente serán accesibles por usuarios autorizados. |
| RN-041 | Un documento podrá asociarse a múltiples publicaciones. |
| RN-042 | Asociar un documento privado a una publicación pública no modificará su visibilidad. |
| RN-043 | La detección de archivos idénticos se realizará mediante una huella digital del archivo (hash). |
| RN-044 | Los documentos deberán cumplir los formatos y tamaños permitidos. |
| RN-045 | No podrá eliminarse físicamente un documento mientras esté asociado a una publicación. |
| RN-046 | La procedencia de los documentos deberá conservarse como parte de sus metadatos. |

## RN-F — Catálogos

| ID | Regla de negocio |
|---|---|
| RN-047 | Los elementos de un catálogo deberán tener identificadores únicos. |
| RN-048 | Los elementos desactivados no estarán disponibles para nuevas asignaciones. |
| RN-049 | Los elementos desactivados conservarán sus asociaciones históricas. |
| RN-050 | No podrán eliminarse elementos de catálogo que estén siendo utilizados. |
| RN-051 | Los estados editoriales, prioridades y niveles de alcance serán valores controlados por el sistema. |

## RN-G — Búsqueda y calendario

| ID | Regla de negocio |
|---|---|
| RN-052 | Las búsquedas públicas solamente devolverán publicaciones vigentes e históricas. |
| RN-053 | Los filtros podrán combinarse entre sí. |
| RN-054 | Las preferencias personales no impedirán acceder al conjunto completo de publicaciones públicas. |
| RN-055 | Los eventos del calendario se originarán en publicaciones autorizadas. |
| RN-056 | Las fechas límite de convocatorias se incorporarán automáticamente al calendario cuando corresponda. |
| RN-057 | Retirar una publicación eliminará su evento asociado de la visualización pública del calendario. |

## RN-H — Contribuciones externas

| ID | Regla de negocio |
|---|---|
| RN-058 | Cualquier persona podrá enviar una propuesta mediante el formulario público. |
| RN-059 | Las contribuciones permanecerán privadas durante su revisión. |
| RN-060 | La aceptación de una contribución permitirá convertirla en un borrador editorial. |
| RN-061 | Una contribución rechazada no podrá publicarse directamente. |
| RN-062 | Deberá conservarse la identificación del colaborador que proporcionó la información. |

## RN-I — Inteligencia artificial

| ID | Regla de negocio |
|---|---|
| RN-063 | La inteligencia artificial actuará como asistente editorial. |
| RN-064 | Ningún contenido generado mediante IA se publicará automáticamente. |
| RN-065 | Todo contenido generado mediante IA requerirá revisión humana. |
| RN-066 | Las fuentes utilizadas deberán identificarse. |
| RN-067 | La información no verificada deberá señalarse para su revisión. |
| RN-068 | Las imágenes generadas mediante IA deberán identificarse como tales. |
| RN-069 | Las sugerencias de clasificación, prioridad y vigencia podrán modificarse o rechazarse. |
| RN-070 | La información privada no podrá enviarse a servicios externos de IA sin autorización y controles adecuados. |

## Trazabilidad y aplicación incremental

Ejemplo: RF-013 → RN-023 → futura historia «Programar una noticia» → criterio «permanece privada hasta la fecha programada» → prueba automatizada de transición y visibilidad. Este caso se desarrolla en V1.1.

Las reglas relativas a programación, contribuciones, calendario, estadísticas, administración descentralizada e IA se aplican cuando se desarrollen las funcionalidades relacionadas. En V1.0 la seguridad y los límites de autorización son obligatorios incluso sin interfaz avanzada de roles. Las reglas de tipos de publicación, acceso a metadatos de documentos y publicación de información identificativa deberán concretarse en el diseño sin debilitar los requisitos de privacidad. No implementar funcionalidades aplazadas exclusivamente porque existe una regla asociada.
