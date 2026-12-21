# Alcance del MVP | MVP Scope | MVP-Umfang

**Tarea:** REQ-06 · EP-01  
**Estado:** alcance aprobado, actualizado con las cuatro correcciones aprobadas en REQ-08.

## Objetivo de V1.0

Permitir que un administrador central registre, clasifique, publique y actualice información institucional; permitir a visitantes consultar, buscar, filtrar, descargar documentos autorizados y compartir publicaciones desde distintos dispositivos. Sin IA integrada.

MoSCoW: **Must** = condición de entrega; **Should** = importante pero aplazable; **Could** = deseable solo si existe capacidad; **Won't** = fuera de V1.0, no necesariamente del producto.

## Matriz de alcance

Los números de esta tabla representan IDs RF con tres dígitos, por ejemplo 001 = RF-001. Cada requisito aparece una sola vez.

| Módulo | Must | Should | Could | Won't |
|---|---|---|---|---|
| MOD-01 | 001–002 | 003, 007 | — | 004–006 |
| MOD-02 | 008–010, 012, 014–022, 024–025, 027 | 011, 023, 026 | — | 013, 028 |
| MOD-03 | 029–033 | — | — | — |
| MOD-04 | 034–039, 041 | 040 | — | — |
| MOD-05 | 042–045, 048–049 | 046–047 | 050 | 051–052 |
| MOD-06 | 053–060 | — | — | 061 |
| MOD-07 | — | — | — | 062–065 |
| MOD-08 | — | — | — | 066–072 |
| MOD-09 | 078 | 077 | — | 073–076, 079–080 |
| MOD-10 | — | — | — | 081–091 |

| Módulo | Total RF | Must | Should | Could | Won't |
|---|---:|---:|---:|---:|---:|
| MOD-01 | 7 | 2 | 2 | 0 | 3 |
| MOD-02 | 21 | 16 | 3 | 0 | 2 |
| MOD-03 | 5 | 5 | 0 | 0 | 0 |
| MOD-04 | 8 | 7 | 1 | 0 | 0 |
| MOD-05 | 11 | 6 | 2 | 1 | 2 |
| MOD-06 | 9 | 8 | 0 | 0 | 1 |
| MOD-07 | 4 | 0 | 0 | 0 | 4 |
| MOD-08 | 7 | 0 | 0 | 0 | 7 |
| MOD-09 | 8 | 1 | 1 | 0 | 6 |
| MOD-10 | 11 | 0 | 0 | 0 | 11 |
| **Total** | **91** | **45** | **9** | **1** | **36** |

### Correcciones de REQ-08 y criterio de clasificación

- RF-041 pasa de Should a Must: capacidad de administrar una imagen principal obligatoria; imágenes complementarias opcionales (subalcance del mismo RF, no un identificador nuevo).
- RF-052 pasa de Must a Won't: navegación fija en V1.0; gestión dinámica de páginas, menús y enlaces se aplaza.
- RF-006 continúa fuera del MVP como funcionalidad completa; el modelo deberá estar preparado para permisos por unidad y el backend aplicará autorización desde el inicio.
- RN-043 se aplica si se desarrolla RF-040, que permanece Should.

Por tanto, respecto a la matriz previa (45/10/1/35), la matriz corregida es 45/9/1/36. La especificación mantiene 91 RF. Las prioridades de esta matriz prevalecen sobre las listas descriptivas anteriores cuando exista discrepancia: RF-023 (campos particulares por tipo), RF-026 (proveedor identificado como dato separado) y RF-040 son Should, sin eliminar resumen, fuente y responsable obligatorios ni controles documentales.

## Entrega obligatoria

- Portal público responsivo con navegación fija, bloques urgentes/destacados/recientes, detalle con enlace permanente, archivo histórico, búsqueda básica con relevancia/fecha, filtros combinados, descarga autorizada y enlaces para compartir.
- Panel administrativo con inicio/cierre de sesión y administrador central, creación, edición, borrador, publicación inmediata, retiro, archivo, vencimiento, clasificación, prioridades, fuentes, responsable, actualización, catálogos y repositorio documental (público/privado).
- Registro de operaciones relevantes y autorización en servidor. Gestión inicial de cuentas y permisos según necesidad técnica, sin exigir un panel de gestión de usuarios/roles. Los datos de procedencia se protegen según visibilidad.
- Capacidad de gestionar imagen principal. Los listados muestran tarjetas y resúmenes, sin incrustar el contenido íntegro de PDF o afiches.
- Monorepo en GitHub, Next.js/React/TypeScript, FastAPI/Python, MySQL, S3, Docker, pruebas automatizadas, controles de seguridad, CI/CD, staging, documentación y despliegue demostrativo.

## Alcance evolutivo

| Versión | Objetivo |
|---|---|
| V1.0 | Portal editorial básico. Los Should/Could se incorporan solo con capacidad suficiente. |
| V1.1 | Programación, calendario, búsqueda avanzada y detección de duplicados que no se incluyó en V1.0. |
| V1.2 | Estadísticas avanzadas, administración descentralizada, contribuciones externas y notificaciones. |
| V2.0 | IA, OCR, automatización editorial y revisión humana. |
| Posteriores | Integración de servicios académicos e institucionales. |

Propuesta pendiente de refinamiento: ubicar RF-051/052 y requisitos Should/Could que queden aplazados en versiones posteriores según prioridad y dependencias. No hay fecha comprometida de entrega.

## Criterios de aceptación generales de V1.0

| ID | Criterio |
|---|---|
| MVP-CA01 | Un administrador puede iniciar sesión de manera segura. |
| MVP-CA02 | Puede crear, modificar y publicar una noticia. |
| MVP-CA03 | Puede clasificarla por carrera, categoría y destinatario. |
| MVP-CA04 | Puede adjuntar documentos públicos y privados. |
| MVP-CA05 | Un visitante puede consultar la publicación. |
| MVP-CA06 | Un visitante puede buscar y filtrar publicaciones. |
| MVP-CA07 | Los contenidos privados no son accesibles sin autorización. |
| MVP-CA08 | El sistema funciona correctamente en dispositivos móviles. |
| MVP-CA09 | Los procesos críticos cuentan con pruebas automatizadas satisfactorias. |
| MVP-CA10 | El sistema puede desplegarse de manera reproducible. |
| MVP-CA11 | La documentación técnica está disponible. |
| MVP-CA12 | Los 45 requisitos imprescindibles están implementados y verificados, incluyendo gestión de imagen principal en RF-041; RF-052 no es condición de V1.0. |

En el refinamiento se vinculará cada Must a historias, criterios específicos y pruebas. El cumplimiento de estos criterios no sustituye la validación de requisitos no funcionales ni autoriza operación institucional.

## Estimación preliminar

| Concepto | Horas orientativas |
|---|---:|
| Análisis y diseño | 17–26 |
| Planificación Scrum | 4–6 |
| Configuración y desarrollo | 99–148 |
| Seguridad, calidad y despliegue | 22–33 |
| Subtotal | 142–213 |
| Contingencia aproximada (20 %) | 28–43 |
| Total | 170–256 |

A 10 horas semanales, 17–26 semanas aproximadamente. Incluye aprendizaje, revisión y trabajo asistido por IA; no es una cotización ni garantía. Recalibrar tras los primeros tres sprints. La producción institucional puede requerir más tiempo.
