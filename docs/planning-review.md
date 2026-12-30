# SCR-06 — Revisión final y cierre documental de EP-03

**Estado: aprobado.** La planificación Scrum del portal FCE–UMSS queda cerrada a nivel documental. **PB-01 / TT-001 puede iniciarse** en el Sprint 01; su primera actividad técnica será recuperar el acceso al motor Docker del entorno revisado. Este cierre no inicia PB-01 ni acredita la ejecución de pruebas del portal.

## 1. Resultado de la revisión

Se revisaron los 23 documentos que preceden a este informe, con énfasis en el [Product Backlog](product-backlog.md), las [historias y tareas técnicas](user-stories.md), la [estimación](estimation-plan.md), el [plan de sprints](sprint-plan.md), la [Definition of Done](definition-of-done.md) y el [cierre de arquitectura](architecture-review.md).

Los **21 elementos PB** de los cinco incrementos tienen correspondencia con las **19 historias de usuario y 11 tareas técnicas**. Se conservan sus identificadores, prioridades, dependencias y alcance aprobado. La secuencia permite entregar y verificar el portal de forma incremental; los avances parciales conservan su trazabilidad y no se consideran elementos terminados.

## 2. Trazabilidad de los 45 Must

El cotejo entre la [matriz del MVP](mvp-scope.md#matriz-de-alcance), la [asignación primaria del backlog](product-backlog.md#trazabilidad-de-los-45-must) y la [asignación por historia o tarea](user-stories.md#asignación-primaria-de-los-45-must) confirmó **45 Must con una asignación primaria cada uno, sin omisiones ni duplicados**.

La asignación primaria identifica quién entrega el comportamiento base; el cumplimiento completo del RF requiere verificar las integraciones aplicables. **PB-15 puede cerrar su alcance administrativo antes de PB-16; la exposición pública autorizada de RF-041 se verifica en PB-16.** PB-10 y PB-20 consolidan la verificación de sus incrementos; cada elemento funcional conserva sus pruebas propias.

## 3. Estimaciones, capacidad y dependencias

| Comprobación | Resultado |
|---|---|
| Escenarios de estimación | **175 h optimistas, 299 h probables y 502 h pesimistas** de desarrollo. |
| Distribución del escenario probable | Las **299 h** coinciden por PB con la distribución de los **19 sprints previstos**. |
| Capacidad | Ningún sprint supera las **17 h de desarrollo**. De las **380 h** totales, quedan **24 h de desarrollo sin asignar** y **57 h previstas para gestión Scrum**. |
| Secuencia e hitos | Las dependencias se mantienen. Las **33 h** del entorno reproducible y las **129 h acumuladas** del primer recorrido son previsiones sujetas a los cierres y su evidencia. Solo el Sprint 01 tiene planificación inicial detallada. |

Si PB-02 no se adelanta en el Sprint 01, la previsión del Sprint 02 pasa de **16 a 20 h** antes de replanificar. Se redistribuirá el trabajo antes de comprometer ese sprint, respetando sus dependencias y el límite de capacidad.

## 4. Aplicabilidad de la Definition of Done

La DoD es aplicable al trabajo individual asistido por IA. Mantiene los criterios específicos de aceptación de cada US o TT junto con los controles generales de calidad, seguridad, pruebas, revisión y evidencia. Distingue la autorrevisión de una revisión independiente por otra persona, cuando esta última se realice o sea exigible.

Las comprobaciones locales acreditan únicamente lo ejecutado en su entorno. Si una comprobación obligatoria no se puede ejecutar o demostrar, se registra el bloqueo y el elemento afectado permanece abierto.

## 5. Preparación del Sprint 01

El Sprint 01 asigna **13 h de desarrollo a PB-01 / TT-001**. Su objetivo es comprobar un entorno reproducible con Next.js, FastAPI, MySQL y almacenamiento compatible con S3, una entrada de mismo origen y configuración sintética. ARQ-08 y ARQ-09 están aprobadas; el sprint no incorpora historias funcionales.

**PB-02 / TT-002 solo podrá iniciarse si PB-01 está cerrado con evidencia y queda capacidad real** dentro de las 17 h de desarrollo. Se podrán dedicar hasta **4 de sus 7 h estimadas** a preparar Alembic como tarea separada y comprobar su ejecución inicial contra una base limpia. Ese avance no cierra PB-02.

## 6. Bloqueos, decisiones y verificaciones pendientes

| Clasificación | Hallazgo y efecto |
|---|---|
| **Resolver al iniciar PB-01** | En el equipo revisado, Docker Compose estaba disponible, pero el motor Linux de Docker Desktop no respondió y su distribución WSL 2 figuraba detenida. Recuperar el acceso al motor es la primera actividad técnica de PB-01 y un requisito para levantar los servicios en ese equipo. También debe confirmarse el acceso a un host Linux independiente: su ausencia no impide empezar en Windows, pero impide cerrar PB-01. |
| **Decisiones durante el desarrollo** | En PB-01 se validarán las versiones y los bloqueos reproducibles de Python y Node.js/Next.js. Python 3.13 sigue siendo candidato. La distribución de PB-02 se decidirá según la capacidad real que quede tras cerrar PB-01. |
| **Verificación pendiente de PB-01** | Acreditar arranque limpio, compilación e instalación, conectividad por el origen previsto, aislamiento, reinicio y manejo de configuración incompleta sin revelar secretos. Registrar por separado Windows nativo, Compose en Windows con WSL 2 y Compose en un host Linux; un contenedor Linux en WSL 2 no acredita el host Linux independiente. |
| **Verificación pendiente de PB-03** | Demostrar por separado que el workflow detecta un fallo y que GitHub impide integrar cuando un control requerido falla o está pendiente. Si no se puede demostrar el bloqueo obligatorio, registrar la limitación y mantener RNF-042 pendiente; esto no acredita el cierre de PB-03 ni satisface las dependencias de PB-04, PB-10 y PB-17. No bloquea el inicio de PB-01. |

## 7. Conclusión y transición a implementación

**EP-03 queda cerrado documentalmente y la implementación incremental puede comenzar por PB-01 en el Sprint 01.** Al iniciar esa tarea, la primera actividad técnica será recuperar el acceso a Docker. PB-02 permanece condicionado al cierre acreditado de PB-01 y a la capacidad disponible.

La revisión se limitó a la planificación y a una comprobación básica de disponibilidad del entorno. Las verificaciones de implementación siguen pendientes y PB-01 aún no se ha iniciado.
