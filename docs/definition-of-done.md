# SCR-05 — Definition of Done y flujo de desarrollo

**Estado: aprobado.** Aplicable al desarrollo individual asistido por IA del portal FCE–UMSS. Se conserva el alcance y la secuencia del MVP V1.0. La persona desarrolladora es responsable de comprender, revisar y verificar cada entrega.

## 1. Cuándo se puede marcar un elemento como Terminado

Los **criterios de aceptación** describen qué comportamiento o resultado debe demostrar una historia o tarea técnica. Se toman de [SCR-02](user-stories.md) y se refinan antes de implementar cuando solo están definidos los criterios esenciales. La **Definition of Done (DoD)** establece los controles generales de calidad, revisión y evidencia que debe cumplir cualquier entrega. **Para cerrar un elemento se deben cumplir ambos.**

Por ejemplo, en **US-008 / PB-09**, publicar un borrador válido conservando su enlace y rechazar un agregado incompleto son criterios de aceptación. Que el cambio sea comprensible, tenga pruebas reproducibles y se integre mediante un PR revisado pertenece a la DoD.

Un avance demostrable puede quedar abierto entre sprints. El cierre del alcance de un PB tampoco acredita por sí solo un RF que requiere integraciones posteriores: **PB-15 puede cerrar su gestión administrativa; la exposición pública de RF-041 se acredita con PB-16**. PB-10 y PB-20 consolidan la verificación de sus incrementos; cada elemento funcional aporta sus propias pruebas automatizadas.

### Definition of Done

| Control | Condición de cierre |
|---|---|
| **1. Aceptación** | Cada criterio obligatorio del PB, US o TT se vincula a un resultado verificable. Se han satisfecho sus dependencias de cierre y se registra en la trazabilidad del RF cualquier integración posterior prevista. |
| **2. Calidad y legibilidad del código** | El diff es acotado y legible, respeta las convenciones y los límites entre presentación, lógica de negocio y persistencia, y reutiliza los patrones existentes. Los errores se manejan explícitamente y no quedan cambios ajenos ni dependencias sin justificar. |
| **3. Comprensión del código asistido por IA** | La persona desarrolladora revisa el diff completo y puede explicar qué hace el cambio, por qué está ahí, qué datos modifica y cómo falla. Si no puede explicarlo, lo simplifica o corrige antes de integrar. |
| **4. Pruebas** | Pasan las pruebas aplicables: **unitarias** para reglas y límites; **integración** para contratos y dependencias reales; **E2E** en navegador para recorridos críticos afectados. Se cubren éxito, rechazos y regresiones relevantes. Se mantiene la estrategia híbrida de [DEC-020](decision-log.md): TDD en comportamientos críticos e iteración visual donde corresponda. |
| **5. Seguridad, permisos y protección de datos** | Se comprueban los controles afectados de [ARQ-07](security-design.md): autorización por operación y recurso en FastAPI, denegación por defecto, sesiones y CSRF, validación de entradas, sanitización y privacidad de respuestas y archivos, según el cambio. Se usan datos sintéticos y se comprueba que código, registros, artefactos y evidencias no expongan secretos ni datos sensibles. |
| **6. Validación de frontend, backend y MySQL** | **Next.js:** compila y se comprueban los estados, errores, teclado, foco y adaptación de las vistas modificadas. **FastAPI:** arranca desde el paquete instalado y las operaciones afectadas coinciden con OpenAPI en esquemas, respuestas y errores. **MySQL 8.4:** si cambia la persistencia, se prueba en el motor real; si cambia el esquema, se ejecuta Alembic por separado desde una base vacía y desde la revisión anterior con datos sintéticos, comprobando conservación de datos y restricciones. Según el cambio, se prueban fechas en UTC, concurrencia, reversión ante fallo de AU-01 y fallos parciales MySQL–S3. |
| **7. Análisis estático y CI** | Pasan los controles aplicables de lint, tipos, compilación, dependencias, pruebas y contrato. Se ejecutan localmente durante la etapa inicial y mediante GitHub Actions cuando esté disponible y sea exigible. La ejecución del workflow y el bloqueo de integración se acreditan por separado. |
| **8. Documentación** | Se actualiza solo lo afectado: configuración, comandos, guías, contrato o decisiones aprobadas. Cuando una guía es parte de la entrega, se comprueba siguiendo sus pasos. |
| **9. Control de versiones y revisión** | Hay commits trazables al PB, US o TT, un PR con el diff final autorrevisado, observaciones bloqueantes resueltas y un merge identificable en la rama principal. Si hay revisión independiente, se registra por separado. |
| **10. Evidencia verificable** | El PR enlaza los criterios con pruebas o pasos reproducibles y registra la revisión exacta, el entorno, las versiones, el resultado y sus limitaciones. Una demostración puede complementar la evidencia, pero no sustituye una prueba automatizada exigida. |

## 2. Tablero y trabajo con Git

| Estado | Regla práctica |
|---|---|
| **Pendiente (To Do)** | El elemento está identificado y priorizado. Antes de tomarlo, confirmar sus criterios, prerrequisitos y comprobaciones aplicables. |
| **En desarrollo (In Progress)** | Implementar en una rama corta, añadir las pruebas correspondientes y registrar los bloqueos. Como regla práctica, mantener un solo elemento activo. |
| **En revisión (In Review)** | El cambio está listo para revisar el diff y la evidencia en el PR. Si requiere correcciones, vuelve a En desarrollo; si falta un entorno o una aprobación obligatoria, queda abierto con el bloqueo visible. |
| **Terminado (Done)** | El cambio está integrado y la evidencia de la revisión integrada acredita todos los criterios obligatorios y la DoD aplicable. Un PR abierto, un merge o una demo por sí solos no cierran el elemento. |

1. **Rama.** Partir de `main` actualizada y usar un nombre trazable, por ejemplo `feat/pb-08-us-005-borrador`. Se puede abrir un PR en borrador si el trabajo continúa en otro sprint.
2. **Commits.** Hacer cambios pequeños y coherentes y revisar qué entra antes de confirmar. Usar **Conventional Commits** con el formato `tipo(alcance): descripción`, usando como alcance el identificador PB, US o TT correspondiente. Elegir el tipo según el cambio: `feat` para funcionalidad, `fix` para correcciones, `test` para pruebas, `docs` para documentación, `refactor` para reorganización sin cambiar el comportamiento, `build` para compilación o dependencias y `ci` para integración continua. Ejemplos: `feat(us-005): guardar borradores privados` y `ci(tt-003): verificar la instalación limpia de la rueda`. El agente solo realiza commits o despliegues con instrucción expresa, según la [línea base](requirements-baseline.md#uso-con-el-agente-de-desarrollo).
3. **Pull Request.** Enlazar el PB, US o TT, resumir el cambio, anotar el impacto en permisos o datos si aplica y adjuntar la evidencia. La **autorrevisión** es una segunda lectura del diff por la persona autora, separada de la implementación. La **revisión independiente** la hace otra persona y se registra con su resultado. La asistencia de IA puede ayudar a detectar problemas; no cuenta como revisión independiente. En trabajo individual basta anotar «autorrevisión realizada; revisión independiente no realizada», salvo que una regla o aprobación aplicable exija a otra persona. En ese caso, su ausencia bloquea el merge.
4. **Merge.** Integrar por PR a `main` sin saltar controles obligatorios. Si cambió la base, actualizar la rama cuando corresponda, resolver conflictos y repetir los controles afectados. Usar **merge commit** cuando sea importante conservar un historial de commits significativos. Para un cambio pequeño, se permite **squash merge** si resulta apropiado y el repositorio lo permite; el mensaje resultante sigue Conventional Commits y conserva la referencia al elemento. En ambos casos, registrar en el PR la revisión integrada y verificarla antes de mover la tarjeta a Terminado.

El tablero y el PR bastan para el seguimiento ordinario: mantener una sola lista de controles y enlazar las evidencias existentes.

## 3. Comprobaciones locales y CI

Mientras CI no esté disponible, ejecutar y registrar los controles locales aplicables que puedan realizarse. Usar una copia limpia cuando la comprobación lo requiera.

- **Web y API:** instalar desde los bloqueos, compilar Next.js y ejecutar ESLint y la comprobación de tipos de TypeScript. Ejecutar Ruff y `pytest`, construir la rueda Python, instalarla en un entorno limpio y comprobar el arranque desde el paquete instalado. Ejecutar las pruebas de componentes y Playwright según el cambio y la etapa.
- **Flujo integrado:** levantar Compose con recursos aislados y datos sintéticos; comprobar el mismo origen, la conectividad de la API con MySQL y S3 y los escenarios afectados. Ejecutar migraciones y regresiones contra MySQL 8.4 y S3 compatible cuando el cambio lo requiera. Para sesiones y cookies seguras, comprobar el flujo pertinente con HTTPS local.
- **Plataformas:** en PB-01, registrar por separado Windows nativo, Compose en Windows mediante WSL 2 y el flujo en un host Linux. Un contenedor Linux ejecutado en WSL 2 no acredita el flujo en un host Linux independiente.
- **GitHub Actions y protección de rama:** a medida que se habiliten, ejecutar en el PR los controles configurados y aplicables según el incremento, siguiendo [ARQ-08](project-structure.md) y [ARQ-09](infrastructure-design.md). En **PB-03 / TT-003**, demostrar por separado que el workflow detecta un fallo y que GitHub bloquea un PR si un control requerido falla o no se ha satisfecho. Si el plan, los permisos o la configuración impiden demostrar el bloqueo, registrar la limitación y mantener **RNF-042 pendiente**. Los resultados locales solo acreditan las comprobaciones ejecutadas en local; no sustituyen una ejecución en CI cuando el criterio la exige, como en **PB-10 / TT-006**.

En el PR basta una línea por criterio o grupo comprobado: `PB/US/TT y criterio → comando o pasos → entorno y versiones → fecha y SHA → resultado y enlace a la evidencia`. Usar estos estados:

- **Satisfecho:** la evidencia válida demuestra el resultado exigido.
- **Incumplido:** una comprobación válida demuestra que el criterio no se cumple.
- **Pendiente:** la comprobación no se ejecutó, se hizo en condiciones no comparables o la evidencia es insuficiente. Si hay una limitación técnica, registrar qué falta y qué impide ejecutar la comprobación.
- **No aplica:** el control queda fuera del alcance del cambio o del incremento; indicar el motivo. Una limitación del entorno no convierte en inaplicable un control obligatorio.

**Todo criterio obligatorio pendiente o incumplido impide declarar Terminado el elemento afectado.**

## 4. Lista reutilizable para revisar código generado por IA

- [ ] Leí el diff completo, incluidas pruebas, dependencias, configuración y migraciones.
- [ ] Puedo explicar el recorrido desde la entrada hasta la salida, quién decide el acceso y qué datos cambian.
- [ ] Comprobé que las APIs y dependencias existen en las versiones fijadas y que el cambio respeta los contratos y el alcance aprobados.
- [ ] Revisé qué pasa ante entradas inválidas, permisos insuficientes, fallos parciales, reintentos y concurrencia, según corresponda.
- [ ] Verifiqué que no se exponen secretos ni datos privados en la interfaz, API, registros, evidencias o material compartido con la IA.
- [ ] Las pruebas comprueban el comportamiento esperado, incluidos rechazos relevantes; registré cuáles ejecuté y cuáles siguen pendientes.
- [ ] Puedo mantener y corregir el cambio sin depender de que la IA vuelva a explicarlo.

**Referencias principales:** [Product Backlog (SCR-01)](product-backlog.md), [historias y tareas técnicas (SCR-02)](user-stories.md), [estimación (SCR-03)](estimation-plan.md), [plan de sprints (SCR-04)](sprint-plan.md), [revisión de arquitectura (ARQ-10)](architecture-review.md), [alcance del MVP](mvp-scope.md) y [requisitos no funcionales](non-functional-requirements.md).
