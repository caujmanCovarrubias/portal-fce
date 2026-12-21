# Riesgos y dependencias | Risk Register | Risikoregister

**Tarea:** REQ-07 · EP-01  
**Estado:** registro inicial aprobado. Probabilidades e impactos son estimaciones cualitativas, no estadísticas medidas.

## Evaluación

Probabilidad e impacto de 1 a 5 (muy baja/insignificante a muy alta/crítico). Nivel = probabilidad × impacto. Bajo 1–4; moderado 5–9; alto 10–15; crítico 16–25.

| ID | Riesgo | P | I | Nivel | Mitigación |
|---|---|---:|---:|---|---|
| RSK-01 | Crecimiento descontrolado del alcance | 5 | 5 | 25 Crítico | MoSCoW, alcance y cambios controlados mediante backlog. |
| RSK-02 | Subestimación de tiempos | 5 | 4 | 20 Crítico | Reestimar después de cada sprint. |
| RSK-03 | Dependencia excesiva de IA | 4 | 5 | 20 Crítico | Utilizar IA como asistente, no sustituto. |
| RSK-04 | Código generado no comprendido | 4 | 5 | 20 Crítico | Revisar, comprender y explicar antes de aprobar. |
| RSK-05 | Vulnerabilidades de seguridad | 3 | 5 | 15 Alto | Controles de seguridad y pruebas automatizadas. |
| RSK-06 | Errores en el modelo de datos | 3 | 5 | 15 Alto | Revisar relaciones, modelo y restricciones. |
| RSK-07 | Acceso indebido a documentos privados | 3 | 5 | 15 Alto | Verificar permisos y accesos mediante pruebas específicas. |
| RSK-08 | Falta de tiempo disponible | 4 | 4 | 16 Crítico | Planificar según capacidad semanal efectiva. |
| RSK-09 | Problemas de integración tecnológica | 3 | 4 | 12 Alto | Integrar frontend, backend y base de datos desde los primeros sprints. |
| RSK-10 | Incremento de costos de infraestructura | 3 | 3 | 9 Moderado | Comparar proveedores y acordar límites de presupuesto. |
| RSK-11 | Pérdida de información | 2 | 5 | 10 Alto | Automatizar respaldos y verificar restauración. |
| RSK-12 | Falta de autorización institucional | 3 | 5 | 15 Alto | Usar datos de demostración hasta obtener autorización. |
| RSK-13 | Cambios o incompatibilidad de dependencias | 3 | 3 | 9 Moderado | Control de versiones y actualizaciones. |
| RSK-14 | Rendimiento insuficiente | 3 | 4 | 12 Alto | Pruebas de rendimiento progresivas. |
| RSK-15 | Cobertura insuficiente de pruebas | 3 | 4 | 12 Alto | Pruebas dentro de Definition of Done. |
| RSK-16 | Dificultades de mantenimiento | 3 | 4 | 12 Alto | Modularidad, documentación y convenciones. |

Responsables formales, medidas de contingencia específicas y riesgo residual se asignarán en el refinamiento. El Product Owner/desarrollador controla el registro durante el ejercicio individual.

## Dependencias

| ID | Actividad | Dependencia principal |
|---|---|---|
| DEP-01 | Diseño técnico | Requisitos y alcance del MVP |
| DEP-02 | Planificación del primer sprint | Backlog priorizado |
| DEP-03 | Configuración del entorno | Arquitectura tecnológica |
| DEP-04 | Migraciones | Modelo de datos |
| DEP-05 | Autenticación | Modelo de usuarios y entorno operativo |
| DEP-06 | Catálogos | Base de datos y permisos |
| DEP-07 | Gestión de publicaciones | Catálogos y autorización |
| DEP-08 | Gestión documental | Almacenamiento S3 y permisos |
| DEP-09 | Portal público integrado | API de publicaciones |
| DEP-10 | Buscador | Modelo y consulta de publicaciones |
| DEP-11 | Pruebas E2E | Funcionalidades integradas |
| DEP-12 | Despliegue en staging | Infraestructura y configuración |
| DEP-13 | Entrega del MVP | Criterios de aceptación verificados |
| DEP-14 | Producción institucional | Autorización y validación institucional |

## Seguimiento

Revisar impedimentos diariamente; actualizar riesgos durante cada sprint; reevaluar estimaciones y mitigaciones en cada revisión; revisar riesgos críticos cuando cambien las condiciones.

Las dependencias permiten ordenar el trabajo, pero no obligan a desarrollar por capas de forma rígida. Se priorizarán incrementos verticales con pruebas, integración y documentación continuas.
