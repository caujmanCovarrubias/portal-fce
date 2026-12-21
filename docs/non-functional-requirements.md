# Requisitos no funcionales | Non-functional Requirements | Nichtfunktionale Anforderungen

**Tarea:** REQ-04 · EP-01  
**Estado:** 55 requisitos aprobados como referencia inicial. Las metas numéricas se validarán con mediciones y condiciones de infraestructura; no constituyen resultados alcanzados.

## RNF-A — Seguridad

| ID | Requisito |
|---|---|
| RNF-001 | Utilizar HTTPS en producción. |
| RNF-002 | Almacenar contraseñas mediante Argon2id. |
| RNF-003 | Utilizar sesiones y cookies seguras. |
| RNF-004 | Verificar permisos desde el backend. |
| RNF-005 | Proteger contra ataques SQL Injection, XSS y CSRF. |
| RNF-006 | Limitar intentos reiterados de autenticación. |
| RNF-007 | Validar tipos, tamaños y contenido de archivos cargados. |
| RNF-008 | Impedir el acceso no autorizado a documentos privados. |
| RNF-009 | Mantener credenciales fuera del código fuente. |
| RNF-010 | Registrar acciones administrativas relevantes. |

## RNF-B — Rendimiento

| ID | Requisito |
|---|---|
| RNF-011 | Alcanzar un LCP igual o inferior a 2,5 segundos en el percentil 75, bajo condiciones de medición definidas. |
| RNF-012 | Obtener respuestas de consultas habituales de la API inferiores a 500 ms en el percentil 95, bajo carga definida. |
| RNF-013 | Soportar inicialmente 100 usuarios concurrentes como objetivo de prueba. |
| RNF-014 | Optimizar imágenes para su distribución web. |
| RNF-015 | Implementar paginación en listados extensos. |
| RNF-016 | Optimizar consultas e índices de MySQL. |

## RNF-C — Disponibilidad y recuperación

| ID | Requisito |
|---|---|
| RNF-017 | Alcanzar una disponibilidad mensual objetivo del 99,5 % en producción. |
| RNF-018 | Realizar copias de seguridad automáticas diarias. |
| RNF-019 | Conservar copias de seguridad durante al menos 30 días. |
| RNF-020 | Verificar periódicamente la restauración de las copias. |
| RNF-021 | Limitar la pérdida potencial de información a 24 horas (RPO). |
| RNF-022 | Recuperar el servicio en un máximo objetivo de 4 horas (RTO). |

## RNF-D — Usabilidad y accesibilidad

| ID | Requisito |
|---|---|
| RNF-023 | Implementar diseño responsive. |
| RNF-024 | Establecer WCAG 2.2 nivel AA como objetivo de accesibilidad. |
| RNF-025 | Permitir navegación mediante teclado. |
| RNF-026 | Mantener contrastes y tamaños de texto adecuados. |
| RNF-027 | Presentar mensajes de error comprensibles. |
| RNF-028 | Mantener consistencia visual y de navegación. |

## RNF-E — Mantenibilidad y escalabilidad

| ID | Requisito |
|---|---|
| RNF-029 | Mantener una arquitectura modular. |
| RNF-030 | Separar presentación, lógica de negocio y persistencia. |
| RNF-031 | Aplicar convenciones uniformes de programación. |
| RNF-032 | Documentar componentes y decisiones arquitectónicas. |
| RNF-033 | Gestionar cambios de base de datos mediante migraciones. |
| RNF-034 | Permitir la incorporación progresiva de nuevos módulos. |
| RNF-035 | Permitir incrementar recursos de infraestructura según la demanda. |
| RNF-036 | Gestionar dependencias y actualizaciones de seguridad. |

## RNF-F — Calidad y pruebas

| ID | Requisito |
|---|---|
| RNF-037 | Implementar pruebas unitarias automatizadas. |
| RNF-038 | Implementar pruebas de integración. |
| RNF-039 | Implementar pruebas End-to-End para procesos críticos. |
| RNF-040 | Alcanzar una cobertura inicial objetivo del 80 % en la lógica de negocio del backend. |
| RNF-041 | Ejecutar controles automatizados mediante CI/CD. |
| RNF-042 | Impedir la integración de cambios que incumplan controles obligatorios. |
| RNF-043 | Mantener separados los entornos de desarrollo, pruebas, staging y producción. |

## RNF-G — Compatibilidad e interoperabilidad

| ID | Requisito |
|---|---|
| RNF-044 | Garantizar compatibilidad con las versiones recientes de Chrome, Firefox, Edge y Safari. |
| RNF-045 | Documentar la API REST mediante OpenAPI. |
| RNF-046 | Utilizar codificación UTF-8. |
| RNF-047 | Almacenar fechas en UTC y presentarlas según la zona horaria correspondiente. |
| RNF-048 | Mantener compatibilidad con almacenamiento de objetos S3. |
| RNF-049 | Permitir la indexación de contenido público mediante buscadores. |

## RNF-H — Privacidad y observabilidad

| ID | Requisito |
|---|---|
| RNF-050 | Recopilar únicamente los datos personales necesarios. |
| RNF-051 | Evitar datos personales reales en desarrollo y pruebas. |
| RNF-052 | Evitar información sensible en registros de errores. |
| RNF-053 | Registrar errores y eventos relevantes del sistema. |
| RNF-054 | Monitorizar disponibilidad y consumo de recursos. |
| RNF-055 | Establecer alertas ante fallos críticos en producción. |

## Medición y aplicación

Los requisitos transversales de seguridad, privacidad, mantenibilidad, accesibilidad y calidad se aplican desde el diseño y durante cada incremento. Los objetivos de producción (disponibilidad, recuperación, retención y alertas) deben demostrarse antes de una puesta en servicio institucional, según alcance y recursos; el despliegue demostrativo no prueba por sí solo la preparación operativa.

En el plan de pruebas se precisarán condiciones de red, dispositivos, volumen de datos, concurrencia, duración de carga y método de medición del LCP/p95/cobertura; también qué recursos se respaldan, incluidos datos y archivos, y cómo se verifica su restauración. Los límites de carga de archivos, expiración de sesiones y otros parámetros de seguridad se concretarán en el diseño. La zona horaria de presentación para la operación institucional será Bolivia (propuesta: America/La_Paz), con almacenamiento UTC. No se ha realizado ninguna medición ni comprobación de conformidad de WCAG.
