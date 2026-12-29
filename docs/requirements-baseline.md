# Línea base de requisitos | Requirements Baseline | Anforderungsbaseline

**Proyecto:** Portal de Noticias Institucionales FCE–UMSS  
**Épica:** EP-01 — Ingeniería de requisitos  
**Tarea:** REQ-08  
**Versión documental propuesta:** v0.1.0  
**Estado:** contenido aprobado conceptualmente por el Product Owner; formalización en Markdown realizada. Commit, push y etiqueta Git pendientes.

## Inventario y control

| Tarea | Documento | Contenido |
|---|---|---|
| REQ-01 | [product-vision.md](product-vision.md) | Visión del producto |
| REQ-02 | [decision-log.md](decision-log.md) | 20 decisiones aprobadas |
| REQ-03 | [functional-requirements.md](functional-requirements.md) | 91 RF |
| REQ-04 | [non-functional-requirements.md](non-functional-requirements.md) | 55 RNF |
| REQ-05 | [business-rules.md](business-rules.md) | 70 RN |
| REQ-06 | [mvp-scope.md](mvp-scope.md) | 45 Must, 9 Should, 1 Could, 36 Won't |
| REQ-07 | [risk-register.md](risk-register.md) | 16 riesgos y 14 dependencias |
| REQ-08 | Este documento | Revisión, correcciones y control de cambios |

## Correcciones aprobadas

1. RF-041: la gestión de imagen principal es obligatoria; las imágenes adicionales son opcionales. Clasificación del RF como Must sin incrementar el catálogo.
2. RF-052: aplazar administración dinámica de páginas, menús y enlaces; navegación fija en el MVP.
3. RF-006: preparar el diseño para permisos por unidad sin implementar administración descentralizada en V1.0.
4. RN-043: aplicar detección de hash cuando se implemente RF-040 (Should).

Resultado de la revisión aritmética: 45 Must + 9 Should + 1 Could + 36 Won't = 91 requisitos. La matriz anterior 45/10/1/35 queda sustituida por la matriz corregida. Los requisitos del producto completo no se eliminan porque estén fuera del MVP.

Se mantienen MySQL (no PostgreSQL), monolito modular con frontend/backend separados, sesiones seguras, S3, un administrador central y ausencia de IA integrada en V1.0. Programación y calendario pasan a V1.1.

## Interpretación y cuestiones pendientes

- No confundir requisitos aprobados con implementación realizada. Ningún módulo del segundo proyecto se ha programado todavía.
- La matriz MoSCoW determina el alcance funcional de V1.0. Los requisitos no funcionales son transversales, con objetivos de producción sujetos a validación. Las reglas de negocio vinculadas a funcionalidades futuras se activan con dichas funcionalidades.
- Todavía debe elaborarse la matriz detallada entre RF, RNF, RN, historias de usuario y pruebas. Los criterios generales de aceptación no sustituyen los criterios específicos de cada historia.
- EP-02 documentó el modelo de datos, el contrato API, las vistas, las transiciones de V1.0 y los controles de seguridad e infraestructura. [ARQ-10](architecture-review.md) registra su revisión y las correcciones aprobadas. Quedan por verificar sus parámetros y resultados operativos y por confirmar proveedor, presupuesto y autorización institucional. Los campos específicos por tipo (RF-023) siguen siendo *Should*.
- El buscador debe diseñarse con MySQL. La tolerancia a errores se evaluará en V1.1; no se asume disponibilidad de extensiones de PostgreSQL.
- Los objetivos de rendimiento, disponibilidad, recuperación y accesibilidad son metas aprobadas, no certificaciones ni garantías.
- El roadmap de las áreas específicas del futuro portal institucional se refinará más adelante. Los documentos actuales cubren en detalle el alcance editorial acordado.

## Control de cambios

1. Registrar solicitud (CR-XXX), solicitante, descripción, motivo y requisitos afectados.
2. Evaluar impacto funcional, arquitectónico, de seguridad, costos, plazos y dependencias.
3. Estimar esfuerzo y alternativas y presentarlas al Product Owner.
4. Aprobar/rechazar; documentar la decisión.
5. Actualizar documentos y backlog manteniendo los identificadores y la trazabilidad.
6. Implementar en rama controlada, ejecutar pruebas y revisar antes de integrar.

Ejemplo: CR-001, incorporar generación automática de noticias al MVP. Evaluar impacto funcional alto, arquitectónico medio, costo por determinar y plazos altos; propuesta mantener para V2.0. Es un ejemplo de proceso, no una solicitud real aprobada.

## Definition of Done de EP-01

| Criterio | Estado |
|---|---|
| Visión, decisiones y requisitos funcionales aprobados | Realizado |
| Requisitos no funcionales y reglas de negocio aprobados | Realizado |
| Delimitación MVP y registro de riesgos/dependencias aprobados | Realizado |
| Coherencia revisada y correcciones aprobadas incorporadas | Realizado |
| Procedimiento de cambios aprobado | Realizado |
| Ocho archivos Markdown consolidados | Realizado |
| Repositorio local y GitHub, primer commit documental, push y etiqueta | Pendiente |

No se considera que el repositorio o una versión Git existan hasta comprobarlos. La versión v0.1.0 designa la línea base documental propuesta, no una versión funcional del portal.

## EP-02 — Diseño técnico y arquitectura

| ID | Tarea |
|---|---|
| ARQ-01 | Documentar arquitectura general |
| ARQ-02 | Definir módulos y responsabilidades |
| ARQ-03 | Diseñar modelo entidad-relación |
| ARQ-04 | Elaborar diccionario de datos |
| ARQ-05 | Diseñar API REST inicial |
| ARQ-06 | Diseñar interfaces principales |
| ARQ-07 | Diseñar autenticación y permisos |
| ARQ-08 | Definir estructura de carpetas |
| ARQ-09 | Diseñar infraestructura |
| ARQ-10 | [Revisión integral y cierre documental aprobados](architecture-review.md) |

La aprobación de ARQ-10 conserva los requisitos y prioridades de REQ-08. El [traslado a EP-03](architecture-review.md#6-pruebas-y-criterios-trasladados-al-product-backlog) identifica criterios de aceptación y pruebas **pendientes de planificación y ejecución**. EP-03 elaborará Product Backlog, historias, prioridades, estimación, Definition of Done y Sprint Planning con refinamiento progresivo y entregas verticales. El cierre documental no inicia esa épica.

## Uso con el agente de desarrollo

OpenCode deberá consultar esta línea base y los documentos enlazados. No debe implementar todo el producto a la vez, cambiar tecnología, ampliar alcance ni introducir dependencias sin una decisión justificada y aprobada. Trabajar sobre una tarea identificada, proponer plan antes de modificar archivos, añadir pruebas correspondientes, ejecutar controles y presentar cambios para revisión humana. No realizar commits o despliegues sin la instrucción correspondiente.
