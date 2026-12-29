# ARQ-10 — Revisión integral y cierre de arquitectura FCE–UMSS

## 1. Informe final de revisión

**Estado: cierre documental aprobado.** Se revisaron los 17 documentos previos de `docs/`: la línea base de requisitos y los diseños ARQ-01 a ARQ-09. La revisión confirmó que la arquitectura modular satisface el alcance de diseño de V1.0. Las correcciones aprobadas en ARQ-10 precisan permisos, concurrencia, recuperación, entrega y aceptación; no cambian los requisitos aprobados ni acreditan una implementación.

Se conservan **91 RF: 45 Must, 9 Should, 1 Could y 36 Won’t**; **19 tablas y 19 claves foráneas**, **seis módulos del backend**, **24 operaciones HTTP** y **nueve vistas**. AU-01 sigue siendo interno. Se mantiene la gestión obligatoria de la imagen principal, opcional en cada publicación; RF-052 y la gestión descentralizada siguen fuera del MVP, y RN-043 solo aplica si se incorpora RF-040.

## 2. Matriz de verificación

| Área | Resultado documental | Referencias |
|---|---|---|
| Requisitos y alcance | Edición manual, administración centralizada, consulta anónima y navegación fija. Vencimiento automático en V1.0; programación en V1.1. Los objetivos de calidad siguen sujetos a medición. | [Visión](product-vision.md), [decisiones](decision-log.md), [línea base REQ-08](requirements-baseline.md), [RF](functional-requirements.md), [RN](business-rules.md), [RNF](non-functional-requirements.md), [MVP](mvp-scope.md) y [ARQ-01 §§1 y 5](architecture.md). |
| Trazabilidad de los Must | 45 RF coincidentes, sin omisiones ni duplicaciones en las matrices. Un responsable primario por RF: BE-01 (2), BE-02 (16), BE-03 (5), BE-04 (7), BE-05 (14) y BE-06 (1). | [ARQ-02 §5](module-design.md), [ARQ-03 §8](data-model.md), [ARQ-04 §10](data-dictionary.md), [ARQ-05 §8](api-design.md) y [ARQ-06 §9](ui-ux-design.md). |
| Datos | 19 tablas y 19 FK, tres opcionales y una compuesta. La imagen principal exige un vínculo existente. `ultima_actividad_en` sigue siendo obligatoria, interna, UTC y sin valor predeterminado. Tipos y restricciones se comprobarán en MySQL 8.4. | [ARQ-03 §§3–6](data-model.md), [ARQ-04 §§2–7 y 9](data-dictionary.md) y [ARQ-07 §§1 y 4](security-design.md). |
| Responsabilidades | Seis módulos sin ciclos. BE-02 conserva la elegibilidad y coordina DO-07, BE-04 decide el acceso documental y escribe vínculos, BE-05 coordina la lectura pública, y BE-06 recibe AU-01 de sus consumidores. | [ARQ-02 §§2 y 4](module-design.md), [ARQ-05 §§2.5 y 6](api-design.md) y [ARQ-08 §2](project-structure.md). |
| API y vistas | 5 operaciones públicas y 19 administrativas. Las nueve vistas y el marco compartido cubren todas las operaciones; Archivo reutiliza P2 y `/admin` redirige. | [ARQ-05 §2](api-design.md), [ARQ-06 §3](ui-ux-design.md), [ARQ-07 §5](security-design.md) y [ARQ-08 §3](project-structure.md). |
| Seguridad | Cookie segura, Argon2id, CSRF, expiración, revocación, permisos vigentes y descarga contextual. Las decisiones de descarga terminan antes de abrir S3. | [ARQ-04 §9](data-dictionary.md), [ARQ-05 §5](api-design.md) y [ARQ-07 §§3–7](security-design.md). |
| Infraestructura y operación | Dos aplicaciones, Compose, cuatro entornos aislados, entrega por digest, migración separada, recuperación coordinada y controles de costos. La demostración y producción institucional conservan sus condiciones propias. | [ARQ-08 §§4–7](project-structure.md), [ARQ-09 §§1–10](infrastructure-design.md) y [riesgos y dependencias](risk-register.md). |

## 3. Observaciones identificadas

| ID | Severidad | Hallazgo de la revisión |
|---|---|---|
| C-01 | Crítica | PU-04 podía interpretarse como comprobaciones separadas de estado editorial, vínculo y visibilidad. Faltaba definir el punto de autorización respecto de cambios concurrentes y de la transferencia. |
| C-02 | Crítica | El manifiesto de la copia inicial no acreditaba por sí solo las versiones exactas de los objetos referenciados después de reproducir cambios de MySQL. Faltaba precisar la evidencia independiente de autorización y emisión de IDs. |
| I-01 | Importante | ARQ-05 y ARQ-08 atribuían la coordinación de DO-07 a capas distintas. |
| I-02 | Importante | El rol inicial, el alcance global implícito y el permiso para asignar otro responsable en ED-02 requerían una definición común. |
| I-03 | Importante | Quitar la designación de imagen principal podía confundirse con eliminar el vínculo o revocar la descarga. |
| I-04 | Importante | Faltaba precisar el artefacto operativo de migración y el origen canónico en ejecución para promover las mismas imágenes. |
| I-05 | Importante | RNF-014 requería optimizar imágenes sin introducir copias que eludan el control documental. |
| I-06 | Importante | La trazabilidad de diseño no incluía todavía historias, criterios específicos ni evidencia de pruebas. |
| M-01 | Menor | Quedaban pendientes documentales obsoletos sobre descarga pública independiente y el permiso de vencimiento de ED-04. |
| M-02 | Menor | La trazabilidad de UI atribuía el cambio de prioridad a A3/A4 y confundía la consulta de sesión con recuperación. |

## 4. Soluciones aprobadas

| ID | Resolución y ubicación normativa |
|---|---|
| C-01 | PU-04 usa una sola lectura consistente en el primario, con un único instante UTC. DO-05 verifica permisos y sesión en una transacción breve. Ambas terminan antes de abrir S3. Una descarga previamente autorizada puede completarse después de revocarse el acceso; toda nueva solicitud, incluidos reintentos, vuelve a comprobar los permisos. [ARQ-04 §9](data-dictionary.md), [ARQ-05 §5](api-design.md), [ARQ-07 §§4 y 7](security-design.md), [ARQ-08 §2](project-structure.md). |
| C-02 | Restaurar por defecto el último conjunto diario coherente. Verificar clave, tamaño y huella de cada versión exacta o copia protegida, también para objetos nuevos tras reproducir cambios. Mantener evidencia de autorizaciones e identificadores fuera del estado restaurado. Conciliar retiros, cambios documentales y permisos; revocar todas las sesiones recuperadas e invalidar pruebas CSRF. Avanzar contadores por encima de IDs emitidos acreditados, preservar enlaces y no reutilizar claves S3. Si la evidencia es insuficiente, se bloquean recursos o altas afectados. [ARQ-04 §§2 y 4](data-dictionary.md), [ARQ-07 §8](security-design.md), [ARQ-09 §7](infrastructure-design.md). |
| I-01 | El router adapta HTTP; BE-02 coordina la transacción y AU-01; BE-04 escribe los vínculos y la designación. [ARQ-02 §2](module-design.md), [ARQ-05 §§2.5 y 6](api-design.md), [ARQ-08 §2](project-structure.md). |
| I-02 | El perfil inicial usa las capacidades existentes, con alcance global implícito y denegación por defecto. ED-02 exige `publicaciones.asignar_responsable` si el responsable no es el actor y permiso de consulta para fuentes documentales. [ARQ-02 §2](module-design.md), [ARQ-05 §2.3](api-design.md), [ARQ-07 §§3 y 5](security-design.md). |
| I-03 | Quitar la designación retira la imagen de la proyección; puede seguir descargándose como adjunto si el vínculo continúa autorizado. Privatizar bloquea la descarga pública del documento; desvincular o retirar bloquea el contexto afectado. [ARQ-05 §5](api-design.md) y [ARQ-06 §5](ui-ux-design.md). |
| I-04 | Registrar los digests de web, API y artefacto de migración de la misma revisión; aplicar la migración una sola vez con identidad separada. Configurar el origen canónico en ejecución. [ARQ-08 §§3 y 5](project-structure.md) y [ARQ-09 §§1, 4 y 5](infrastructure-design.md). |
| I-05 | Cargar imágenes preparadas para web; BE-04 valida peso, dimensiones, formato y estructura. PU-04 las sirve con `no-store`, sin optimizador, CDN editorial ni variantes en consulta. [ARQ-06 §§5–6](ui-ux-design.md), [ARQ-07 §7](security-design.md), [ARQ-08 §3](project-structure.md) y [ARQ-09 §6](infrastructure-design.md). |
| I-06 | Trasladar criterios y pruebas a la planificación Scrum, sin darlos por ejecutados. [REQ-08, transición de EP-02](requirements-baseline.md#ep-02--diseño-técnico-y-arquitectura) y sección 6 de este informe. |
| M-01 | Confirmar la denegación pública fuera de contexto y retirar la nota obsoleta sobre ED-04. [ARQ-02 §§2 y 6](module-design.md), [ARQ-04 §§8 y 10](data-dictionary.md), [ARQ-05 §9](api-design.md) y [ARQ-07 §1](security-design.md). |
| M-02 | ED-02 crea con prioridad `normal`; A4 cambia prioridad con ED-04. ID-03 consulta la sesión vigente. [ARQ-06 §9](ui-ux-design.md#9-trazabilidad-de-los-45-must). |

## 5. Decisiones técnicas pendientes

| Momento | Decisión o validación pendiente |
|---|---|
| Preparación local e implementación | Confirmar Python 3.13 como candidato y la combinación Node.js/Next.js con bloqueos reproducibles en Windows y Linux. Verificar MySQL 8.4 y el almacenamiento S3 compatible. Elegir y validar bibliotecas de Markdown, sanitización e inspección; fijar límites de imagen, archivos y paginación y parámetros de sesión, CSRF y autenticación. |
| Antes de staging | Validar proveedor, presupuesto, protecciones de GitHub, despliegue por digest y migración, origen canónico, aislamiento, restauración con datos sintéticos y flujos por HTTPS. Railway y DigitalOcean siguen siendo candidatos. |
| Antes de producción institucional | Obtener autorización y presupuesto, asignar responsables, acordar políticas de inspección y retención y demostrar seguridad, disponibilidad, recuperación y observabilidad. La demostración en staging no acredita producción. |

Las decisiones críticas C-01 y C-02 se aprobaron como diseño. La evidencia de que funcionan se obtendrá en la implementación y la validación operativa.

## 6. Pruebas y criterios trasladados al Product Backlog

**Pendientes de planificación y ejecución.** En EP-03 se vinculará cada Must con una historia o tarea, sus RF, RN/RNF, criterios de aceptación y pruebas. Los controles transversales se incorporarán a la definición de terminado cuando correspondan al incremento.

| Frente | Criterios y pruebas por incorporar |
|---|---|
| Identidad y permisos | Aprovisionamiento inicial; inicio y cierre; CSRF, expiración e inactividad con reloj controlado; revocación concurrente; ED-02 con y sin permiso de asignación y ED-04 con y sin permiso de vencimiento. |
| Datos y edición | Migraciones en MySQL 8.4, FK, `CHECK` y nulabilidad; vencimiento en el límite; ETag concurrente, fecha editorial y AU-01 en DO-07; reversión sin efectos parciales si falla la auditoría. |
| Documentos e interfaz | Cargas válidas, inválidas e incompletas; fuente sin vínculo; retiros, desvinculaciones y privatizaciones antes y después de autorizar; reintento con nueva comprobación; desasignar imagen sin quitar un adjunto válido; retorno a la vista sin copias revocadas. |
| Contrato, accesibilidad y rendimiento | Verificar OpenAPI y 24 operaciones; recorrer las nueve vistas, en los navegadores objetivo incluido Safari; medir cobertura inicial del 80 % en lógica de negocio y evaluar WCAG 2.2 AA. Definir volumen, red, dispositivos y duración para medir LCP p75 ≤ 2,5 s, API p95 < 500 ms y la prueba objetivo de 100 usuarios concurrentes. |
| Entrega y recuperación | Construcción en Windows y Linux, promoción por digest, migración y reversión compatible. Ensayar versiones erróneas bajo la misma clave, objetos posteriores a la copia, IDs emitidos ausentes, retiros, revocaciones y brechas de evidencia. Comprobar retención ≥ 30 días, RPO ≤ 24 h y RTO ≤ 4 h. |

## 7. Criterios de cierre de ARQ-10

- Informe integral y resoluciones aprobados; C-01 y C-02 tienen un procedimiento de diseño verificable.
- Observaciones críticas, importantes y menores vinculadas a las secciones que registran sus correcciones.
- Alcance, inventarios y contratos preservados; cotejo documental de RF, tablas, FK, módulos, operaciones y vistas, y revisión de enlaces y del diff.
- Decisiones de implementación y operación registradas como pendientes. Las pruebas y criterios quedan preparados para su planificación sin calificarlos como ejecutados.

## 8. Conclusiones y transición a EP-03

ARQ-10 queda cerrado a nivel documental. La arquitectura está preparada para que EP-03 refine historias, criterios, estimaciones y entregas verticales. Un primer recorrido candidato es **inicio de sesión → borrador → publicación → consulta pública**; los incrementos documentales incorporarán los controles de autorización aprobados.

Este cierre no inicia EP-03 ni acredita ejecución de pruebas, contratación de infraestructura, despliegue o autorización de producción institucional.
