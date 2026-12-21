# Registro de decisiones | Decision Log | Entscheidungsprotokoll

**Tarea:** REQ-02 · EP-01  
**Estado:** 20 decisiones aprobadas. La prioridad y versión de implementación se rigen por [mvp-scope.md](mvp-scope.md).

| ID | Decisión aprobada | Justificación e implicaciones |
|---|---|---|
| DEC-001 | Primera versión sin integración de IA. | Validar primero el flujo editorial manual; preparar extensibilidad futura. |
| DEC-002 | Publicaciones inmediatas y programadas. | Facilitar planificación editorial. Programación en V1.1 conforme a REQ-06. |
| DEC-003 | Portada por relevancia editorial. | Bloques urgentes, destacados y recientes; no duplicar tarjetas y excluir vencidas. |
| DEC-004 | Catálogos administrables. | Tipos, carreras, destinatarios y categorías configurables; estados, alcance y prioridades controlados por el sistema. |
| DEC-005 | Repositorio documental centralizado. | Separar fuentes privadas y archivos públicos; reutilización y trazabilidad. |
| DEC-006 | Publicaciones con información estructurada. | Resumen, contenido ampliado, fuentes y campos específicos según tipo. Los campos estructurados específicos son Should en el MVP. |
| DEC-007 | Calendario integrado. | Las fechas de eventos y convocatorias tienen una fuente única; interfaz en V1.1. |
| DEC-008 | RBAC y alcance por unidad académica. | Control editorial inicial centralizado; preparar descentralización futura y verificar permisos en el backend desde el MVP. |
| DEC-009 | Buscador avanzado. | Búsqueda y filtros iniciales; búsqueda avanzada y tolerancia ortográfica en V1.1. La implementación debe adaptarse a MySQL. |
| DEC-010 | Estadísticas institucionales avanzadas. | Indicadores agregados para mejorar contenidos; V1.2. |
| DEC-011 | Estándares profesionales de producción. | Calidad, seguridad, documentación, respaldos y observabilidad. La producción oficial requiere autorización y validación. |
| DEC-012 | Entornos separados. | Desarrollo, pruebas, staging y producción con datos, configuraciones y credenciales independientes. |
| DEC-013 | Monolito modular; frontend y backend separados. | Menor complejidad operativa; límites claros entre módulos. Microservicios solo si existe necesidad justificada. |
| DEC-014 | Monorepo en GitHub. | Código, documentación e infraestructura coordinados. Se propone nombre portal-fce y visibilidad privada. |
| DEC-015 | Next.js, React, TypeScript, Python y FastAPI. | Frontend web orientado a SEO y backend con API REST. |
| DEC-016 | Sesiones de servidor mediante cookies seguras. | Revocación de sesiones y control web de acceso; protección CSRF y autorización en servidor. |
| DEC-017 | MySQL. | Aprovechar experiencia previa; SQL relacional, FULLTEXT y migraciones. Sustituye la propuesta previa de PostgreSQL. |
| DEC-018 | Almacenamiento de objetos compatible con S3. | Separar binarios de metadatos; facilitar gestión de archivos públicos y privados. |
| DEC-019 | Alojamiento progresivo PaaS → VPS. | Aprender despliegue inicial y posteriormente administración de infraestructura. Proveedor, presupuesto y migración por definir. |
| DEC-020 | Estrategia híbrida de pruebas. | TDD en comportamientos críticos; iteración visual, pruebas unitarias, integración y E2E. |

## Tecnologías auxiliares propuestas

Tailwind CSS, Pydantic, SQLAlchemy, Alembic, PyMySQL, MySQL Workbench, MySQL 8.4 LTS/InnoDB, Docker y Docker Compose, GitHub Actions, pytest, Vitest, Playwright, Ruff, ESLint y Prettier; almacenamiento S3 local para desarrollo. Confirmar versiones, configuración y proveedor durante el diseño técnico. Dependabot puede apoyar el mantenimiento.

No se ha contratado infraestructura ni creado el repositorio. La compatibilidad y los requisitos de los servicios auxiliares deberán verificarse antes de seleccionarlos.

## Procedimiento para nuevas decisiones

Registrar identificador, contexto, alternativas, decisión, justificación, impacto y estado. Las decisiones arquitectónicas relevantes se podrán detallar mediante ADR (Architecture Decision Record). Una modificación aprobada se registra como nueva decisión o revisión explícita, sin sustituir silenciosamente una decisión anterior.
