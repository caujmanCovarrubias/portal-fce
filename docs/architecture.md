# ARQ-01 — Arquitectura general del portal institucional FCE–UMSS

**Estado:** propuesta de arquitectura general aprobada para ARQ-01. Las decisiones de la línea base se distinguen de las propuestas técnicas de esta arquitectura y de los detalles aún pendientes.

La línea base de [REQ-08](requirements-baseline.md) y la [matriz de alcance](mvp-scope.md#matriz-de-alcance) delimitan V1.0: **45 Must, 9 Should, 1 Could y 36 Won’t**. El objetivo de la [visión del producto](product-vision.md) es un portal editorial manual, con administración centralizada, consulta pública sin cuenta y navegación fija.

## 1. Arquitectura de alto nivel

**Decisiones aprobadas.** El portal utiliza un frontend Next.js y un backend FastAPI separados, con una API REST como contrato. FastAPI es un monolito modular: concentra las reglas editoriales, la autorización y el acceso a datos. MySQL conserva el estado transaccional y los metadatos; el almacenamiento compatible con S3 conserva los archivos. Código, documentación e infraestructura se coordinan en el monorepo de GitHub (DEC-013 a DEC-018).

**Propuesta técnica.** El frontend reúne dos áreas: el sitio público (portada, detalle por enlace permanente, archivo histórico, búsqueda, filtros, descarga autorizada y enlaces para compartir) y el panel editorial (publicaciones, catálogos y documentos). Next.js puede renderizar el contenido público en servidor para facilitar su indexación (RNF-049). Se propone un origen HTTPS común: la entrada web dirige las páginas a Next.js y las solicitudes de API a FastAPI. Esto mantiene separados los despliegues y simplifica el manejo de cookies y CSRF. El enrutamiento concreto queda pendiente.

## 2. Componentes tecnológicos y responsabilidades

| Componente | Responsabilidad en la arquitectura |
|---|---|
| **Next.js, React y TypeScript** | Renderizar el portal público y el panel editorial. Presentar tarjetas con título, resumen, enlace e imagen cuando exista, páginas de detalle y enlaces para compartir. Consumir la API REST y ofrecer una interfaz responsiva y accesible. |
| **Python y FastAPI** | Exponer la API REST documentada con OpenAPI. Aplicar validaciones, sesiones, autorización, reglas editoriales, consultas públicas, acceso documental y auditoría. |
| **MySQL** | Conservar cuentas, sesiones, publicaciones, catálogos, metadatos y relaciones documentales, y auditoría. Aplicar restricciones y transacciones; resolver búsqueda básica, filtros combinables y orden por relevancia o fecha. |
| **Almacenamiento compatible con S3** | Conservar los binarios de documentos e imágenes. FastAPI accede con credenciales de servicio; la visibilidad funcional y la procedencia se gestionan en MySQL. |
| **Docker, GitHub y CI/CD** | Hacer reproducibles los entornos y el despliegue demostrativo. Ejecutar controles automatizados antes de integrar cambios. Aislar datos, credenciales y configuración de desarrollo, pruebas, staging y producción. |

La selección principal procede de DEC-012 a DEC-018 y de la [entrega obligatoria del MVP](mvp-scope.md#entrega-obligatoria). La distribución de responsabilidades es parte de la propuesta técnica. Las herramientas auxiliares enumeradas en el [registro de decisiones](decision-log.md#tecnologías-auxiliares-propuestas) se mantienen como propuestas sujetas a confirmación.

## 3. Diagrama de arquitectura

El diagrama muestra la topología lógica propuesta. Los grupos dentro de FastAPI representan responsabilidades de un solo backend.

```mermaid
flowchart LR
    V["Visitante"] -->|"HTTPS: acceso público"| E["Entrada web"]
    A["Administrador central"] -->|"HTTPS: panel y API autenticada"| E

    E -->|"Páginas públicas y panel"| F["Next.js · React · TypeScript"]
    E -->|"Solicitudes REST del navegador"| API
    F -->|"REST: renderizado público en servidor"| API

    subgraph B["FastAPI · monolito modular"]
        API["API REST · OpenAPI"]
        M["Identidad y autorización · Publicaciones · Catálogos"]
        D["Gestión documental · Consultas públicas · Auditoría"]
        API --> M
        API --> D
    end

    M -->|"SQL: operaciones transaccionales"| DB[("MySQL")]
    D -->|"SQL: metadatos, consultas y auditoría"| DB
    D -->|"API S3: carga y lectura de objetos"| S3[("Almacenamiento compatible con S3")]
```

## 4. Comunicación entre frontend, backend, MySQL y S3

- **Frontend ↔ FastAPI.** REST con JSON para contenido y metadatos; la API recibe cargas y devuelve descargas binarias. El panel envía la cookie segura y FastAPI resuelve la sesión de servidor, protege contra CSRF las operaciones que cambian estado y verifica permisos en cada operación protegida. La interfaz puede ocultar acciones; el backend toma la decisión de acceso (DEC-008, DEC-016; RF-001–002; RN-001–007; RNF-001–006 y RNF-045).
- **FastAPI ↔ MySQL.** La persistencia se realiza a través de interfaces internas. Compartir una base permite operaciones atómicas cuando corresponda, como publicar y registrar la acción. MySQL es la fuente de verdad del estado editorial, las asociaciones y la visibilidad documental (DEC-017; RF-078; RNF-010, RNF-016 y RNF-030–033).
- **FastAPI ↔ S3.** Para V1.0 se propone mantener los objetos con acceso privado en S3 y canalizar las cargas y descargas mediante FastAPI. Un documento clasificado como público puede servirse desde una ruta pública autorizada sin abrir el bucket. FastAPI decide el acceso según la visibilidad del documento y el contexto de la solicitud. Asociar un documento privado a una publicación pública no hace visible el archivo ni sus metadatos protegidos. El navegador y Next.js no necesitan acceso directo ni credenciales de MySQL o S3 (DEC-005, DEC-018; RF-034–039; RN-038–046; RNF-007–009 y RNF-048).

## 5. Flujo de datos de una publicación

1. **Ingreso y borrador.** El administrador inicia sesión y registra manualmente título, resumen, cuerpo, fuente y responsable, además de la clasificación y las fechas que correspondan. FastAPI autoriza la operación y guarda el borrador en MySQL. El borrador no aparece en consultas públicas (RF-001, RF-008–010, RF-018–022, RF-024–025; RN-009–022).
2. **Documentos e imagen principal.** FastAPI valida formato, tamaño y contenido. Gestión documental guarda el binario en S3 y registra referencia, procedencia y visibilidad en MySQL. Un documento puede asociarse a varias publicaciones. Se propone habilitar su uso solo tras confirmar la carga y el registro; S3 y MySQL no comparten transacción, por lo que se deben prever reintentos seguros y reconciliación de objetos huérfanos, sin borrar documentos asociados. El MVP permite gestionar una imagen principal, sin exigir una en cada publicación; las complementarias son opcionales (RF-034–039, RF-041; RN-038–046; RNF-007–008; REQ-08).
3. **Publicación inmediata.** FastAPI valida la transición, los datos obligatorios, el tipo y el alcance, la coherencia de las carreras, la fuente, el responsable y las fechas. Registra el paso a *vigente*, el enlace permanente único y la acción administrativa en MySQL. Las ediciones posteriores conservan la fecha original y actualizan la de última modificación (RF-009, RF-012, RF-016–022, RF-024–025, RF-027, RF-078; RN-009–018, RN-021–024 y RN-028).
4. **Consulta pública.** FastAPI entrega a Next.js solo los campos públicos. La portada distribuye publicaciones vigentes entre urgentes, destacadas y recientes, sin duplicar tarjetas, y omite el bloque urgente si está vacío. El detalle usa el enlace permanente y ofrece los documentos autorizados. La búsqueda consulta MySQL, combina filtros y ordena por relevancia o fecha; devuelve únicamente publicaciones vigentes e históricas (DEC-003, DEC-009; RF-039, RF-042–045, RF-048–049 y RF-053–060; RN-031–037 y RN-052–053).
5. **Vencimiento, archivo y retiro.** El vencimiento automático forma parte de V1.0: la publicación pasa a *histórica*, sale de portada y conserva el acceso por búsqueda y enlace. El retiro elimina el acceso público por portada, búsqueda y enlace. Se propone que las consultas reconozcan el vencimiento aunque se retrase el proceso que persiste la transición; cualquier caché pública debe respetar esos cambios de visibilidad. Las fechas se guardan en UTC y se presentan en la zona horaria institucional (RF-014–016, RF-048; RN-023–030, RN-037, RN-052; RNF-047). La publicación programada es independiente del vencimiento y queda para V1.1.

## 6. Límites entre componentes

**Propuesta técnica.** El frontend se ocupa de la presentación; la API define los datos que se exponen y aplica las reglas de negocio. MySQL conserva los datos estructurados; S3 conserva los binarios. Dentro del backend se distinguen estas fronteras lógicas de alto nivel:

| Frontera | Responsabilidad |
|---|---|
| **Identidad y autorización** | Resolver cuentas, sesiones, roles y alcance institucional. V1.0 aplica autorización del lado servidor con administración centralizada, sin exigir panel de usuarios o roles ni administración descentralizada. |
| **Publicaciones** | Controlar clasificación, prioridad, enlace permanente, vigencia y transiciones editoriales. |
| **Catálogos** | Controlar altas y desactivaciones, conservando las asociaciones históricas. Estados, prioridades y niveles de alcance son valores controlados por el sistema. |
| **Gestión documental** | Controlar archivos, visibilidad, procedencia y acceso a documentos. |
| **Consultas públicas** | Componer portada, detalle, archivo y búsqueda aplicando las reglas de visibilidad de Publicaciones. |
| **Auditoría** | Registrar acciones administrativas relevantes, evitando datos sensibles en los registros de errores. |

Los módulos se coordinan mediante interfaces internas y evitan escribir directamente en datos que son responsabilidad de otro módulo. Son límites de un único backend, en línea con DEC-004, DEC-005, DEC-008 y DEC-013, y con RNF-029–034.

## 7. Dependencias y decisiones técnicas pendientes

Las referencias DEP y RSK corresponden al [registro de riesgos y dependencias](risk-register.md).

| Frente | Decisión pendiente o dependencia |
|---|---|
| **Modelo, migraciones y búsqueda** — DEP-04, DEP-06, DEP-07, DEP-10 | Detallar entidades, restricciones y propiedad de datos. Validar `FULLTEXT`, relevancia, índices y paginación con datos en español y filtros combinados. La tolerancia ortográfica queda para V1.1. |
| **API y seguridad** — DEP-05, DEP-09 | Definir contratos públicos y administrativos, alta inicial del administrador, permisos específicos por unidad, duración y revocación de sesiones, configuración de cookies y CSRF y límites de autenticación. Se mantienen Argon2id, HTTPS en producción, secretos fuera del código y autorización en servidor (RNF-001–009). |
| **Ciclo editorial y privacidad** — DEP-07, DEP-08; RSK-07 | Completar la tabla de transiciones y restauraciones, el mecanismo de vencimiento y la política de caché. Determinar qué metadatos de procedencia y datos identificativos pueden exponerse, y qué campos específicos por tipo se incorporarán si hay capacidad para RF-023. |
| **Documentos y S3** — DEP-08; RSK-07, RSK-11 | Confirmar proveedor y compatibilidad S3, formatos y tamaños, política de distribución, gestión de fallos parciales y restauración coordinada de archivos y metadatos. |
| **Entornos, calidad y operación** — DEP-03, DEP-11–14; RSK-09–15 | Confirmar versiones y herramientas auxiliares, proveedor PaaS, presupuesto, dominio, enrutamiento y ruta de migración a VPS. Definir observabilidad, alertas, respaldos diarios, retención mínima de 30 días y pruebas de restauración. Validar en staging el flujo integrado y los controles de CI/CD para la entrega demostrativa. |

**Propuesta de validación.** Integrar temprano el recorrido completo: iniciar sesión, guardar un borrador con adjuntos público y privado, publicar, buscar, verificar las descargas y retirar la publicación. La estrategia híbrida aprobada aplica TDD a comportamientos críticos y combina pruebas unitarias, de integración y E2E con iteración visual (DEC-020; RNF-037–043; [criterios de aceptación del MVP](mvp-scope.md#criterios-de-aceptación-generales-de-v10)).

**Objetivos aprobados pendientes de medición.** WCAG 2.2 AA, LCP p75 ≤ 2,5 s, latencia de consultas habituales de la API p95 < 500 ms, prueba con 100 usuarios concurrentes, cobertura inicial del 80 % en la lógica de negocio del backend, disponibilidad mensual del 99,5 %, RPO de 24 h y RTO de 4 h (RNF-011–013, RNF-017–024 y RNF-040). El despliegue demostrativo no acredita por sí solo la preparación para producción institucional, que requiere autorización y validación propias (DEC-011; DEP-14).

## 8. Justificación del monolito modular

El flujo editorial inicial requiere coordinar publicaciones, catálogos, permisos, documentos y auditoría y está a cargo de un administrador central. Un solo backend facilita aplicar una política común de autorización y usar transacciones locales de MySQL, con menos despliegues, contratos de red y puntos de fallo que una arquitectura de microservicios. La separación de frontend y backend permite ajustar por separado el renderizado web y la API; S3 separa el volumen de archivos de la base transaccional.

Compartir un backend y una base de datos implica riesgo de acoplamiento y un ámbito de fallo común. Los contratos internos, la propiedad explícita de los datos y las pruebas de integración ayudan a contener ese riesgo. Solo se reconsiderará extraer un servicio si se demuestra una necesidad de escalado, aislamiento o despliegue independiente (DEC-013; RNF-029–035; RSK-16).

## 9. Trazabilidad con la línea base aprobada

| Decisiones aprobadas | Aplicación en ARQ-01 |
|---|---|
| **DEC-001, DEC-002, DEC-007, DEC-010** | Edición manual sin IA en V1.0; publicación inmediata en V1.0 y programada en V1.1; calendario en V1.1; estadísticas avanzadas en V1.2; IA en V2.0. |
| **DEC-003, DEC-004, DEC-005, DEC-006** | Portada por prioridad, catálogos administrables, repositorio documental central y publicaciones con resumen, contenido ampliado, fuente y responsable. Los campos específicos por tipo (RF-023) siguen siendo *Should*. |
| **DEC-008, DEC-009, DEC-016** | Autorización en el backend y diseño preparado para alcance por unidad, sin administración descentralizada en V1.0; búsqueda básica sobre MySQL y avanzada en V1.1; sesiones de servidor con cookies seguras. |
| **DEC-011, DEC-012, DEC-019, DEC-020** | Calidad y operación verificables, cuatro entornos separados, alojamiento progresivo PaaS → VPS y estrategia híbrida de pruebas. |
| **DEC-013, DEC-014, DEC-015, DEC-017, DEC-018** | Monolito modular con frontend y backend separados, monorepo en GitHub, Next.js/React/TypeScript, Python/FastAPI, MySQL y almacenamiento compatible con S3. |

**Correcciones aprobadas en REQ-08.** RF-041 exige gestionar la imagen principal, con complementarias opcionales; RF-052 queda fuera de V1.0 y la navegación es fija; RF-006 no se entrega como funcionalidad completa, aunque el backend aplica autorización desde el inicio y el diseño prevé el alcance por unidad; RN-043 solo aplica si se incorpora RF-040 (*Should*). RF-023 y RF-026 también son *Should*, sin eliminar el resumen, la fuente ni el responsable obligatorios. Las contribuciones externas, la administración descentralizada y las notificaciones se mantienen para V1.2.

**Fuentes de referencia:** [visión del producto](product-vision.md), [registro de decisiones](decision-log.md), [requisitos funcionales](functional-requirements.md), [requisitos no funcionales](non-functional-requirements.md), [reglas de negocio](business-rules.md), [alcance del MVP](mvp-scope.md), [riesgos y dependencias](risk-register.md) y [línea base de requisitos](requirements-baseline.md).
