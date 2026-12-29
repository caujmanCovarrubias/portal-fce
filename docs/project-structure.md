# ARQ-08 — Estructura física del monorepositorio FCE–UMSS

**Estado:** estructura aprobada para V1.0. El repositorio se organiza en dos aplicaciones: **`apps/api`**, el monolito modular FastAPI, y **`apps/web`**, el frontend Next.js. El árbol describe la estructura objetivo; no implica que existan carpetas o archivos de implementación.

Se conservan el monorepo en GitHub (DEC-014), la arquitectura de [ARQ-01](architecture.md), los seis módulos de [ARQ-02](module-design.md), las 19 tablas de [ARQ-03](data-model.md) y [ARQ-04](data-dictionary.md), las 24 operaciones HTTP y AU-01 de [ARQ-05](api-design.md), las nueve vistas de [ARQ-06](ui-ux-design.md) y los controles de [ARQ-07](security-design.md). Rige el [alcance aprobado de V1.0](mvp-scope.md).

## 1. Árbol objetivo

```text
portal-fce/
├── README.md
├── .editorconfig
├── .gitignore
├── compose.yaml
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── staging.yml
├── apps/
│   ├── api/
│   │   ├── Dockerfile
│   │   ├── .dockerignore
│   │   ├── .python-version
│   │   ├── pyproject.toml
│   │   ├── requirements-prod.txt
│   │   ├── requirements-dev.txt
│   │   ├── requirements-build.txt
│   │   ├── alembic.ini
│   │   ├── migrations/
│   │   │   ├── env.py
│   │   │   ├── script.py.mako
│   │   │   └── versions/
│   │   ├── src/
│   │   │   └── portal_fce/
│   │   │       ├── __init__.py
│   │   │       ├── main.py
│   │   │       ├── configuracion.py
│   │   │       ├── api/
│   │   │       │   ├── errores.py
│   │   │       │   ├── seguridad.py
│   │   │       │   ├── precondiciones.py
│   │   │       │   └── v1/
│   │   │       │       ├── router.py
│   │   │       │       ├── publico/
│   │   │       │       │   ├── publicaciones.py
│   │   │       │       │   └── documentos.py
│   │   │       │       ├── admin/
│   │   │       │       │   ├── sesion.py
│   │   │       │       │   ├── publicaciones.py
│   │   │       │       │   ├── catalogos.py
│   │   │       │       │   ├── documentos.py
│   │   │       │       │   └── vinculos_documentales.py
│   │   │       │       └── esquemas/
│   │   │       │           ├── comunes.py
│   │   │       │           ├── sesion.py
│   │   │       │           ├── publicaciones.py
│   │   │       │           ├── catalogos.py
│   │   │       │           ├── documentos.py
│   │   │       │           └── publico.py
│   │   │       ├── modulos/
│   │   │       │   ├── identidad/                    # BE-01
│   │   │       │   │   ├── modelos.py
│   │   │       │   │   ├── repositorio.py
│   │   │       │   │   ├── autenticacion.py
│   │   │       │   │   └── autorizacion.py
│   │   │       │   ├── publicaciones/                # BE-02
│   │   │       │   │   ├── modelos.py
│   │   │       │   │   ├── repositorio.py
│   │   │       │   │   ├── servicio.py
│   │   │       │   │   ├── reglas_editoriales.py
│   │   │       │   │   └── lectura_publica.py
│   │   │       │   ├── catalogos/                    # BE-03
│   │   │       │   │   ├── modelos.py
│   │   │       │   │   ├── repositorio.py
│   │   │       │   │   └── servicio.py
│   │   │       │   ├── documentos/                   # BE-04
│   │   │       │   │   ├── modelos.py
│   │   │       │   │   ├── repositorio.py
│   │   │       │   │   ├── servicio.py
│   │   │       │   │   └── validacion_archivos.py
│   │   │       │   ├── consultas_publicas/           # BE-05
│   │   │       │   │   ├── consultas.py
│   │   │       │   │   └── proyecciones.py
│   │   │       │   └── auditoria/                    # BE-06
│   │   │       │       ├── modelos.py
│   │   │       │       ├── repositorio.py
│   │   │       │       └── servicio.py
│   │   │       ├── infraestructura/
│   │   │       │   ├── mysql.py
│   │   │       │   ├── s3.py
│   │   │       │   └── registro_modelos.py
│   │   │       └── operacion/
│   │   │           ├── aprovisionar_admin.py
│   │   │           └── aplicar_vencimientos.py
│   │   └── tests/
│   │       ├── conftest.py
│   │       ├── unit/
│   │       │   ├── identidad/
│   │       │   ├── publicaciones/
│   │       │   ├── catalogos/
│   │       │   ├── documentos/
│   │       │   ├── consultas_publicas/
│   │       │   └── auditoria/
│   │       └── integration/
│   │           ├── conftest.py
│   │           ├── api/
│   │           ├── mysql/
│   │           ├── s3/
│   │           └── migraciones/
│   └── web/
│       ├── Dockerfile
│       ├── .dockerignore
│       ├── .nvmrc
│       ├── package.json
│       ├── package-lock.json
│       ├── next.config.ts
│       ├── tsconfig.json
│       ├── eslint.config.mjs
│       ├── vitest.config.ts
│       ├── playwright.config.ts
│       ├── public/
│       │   └── identidad/                            # Solo recursos autorizados
│       ├── src/
│       │   ├── app/
│       │   │   ├── layout.tsx
│       │   │   ├── not-found.tsx
│       │   │   ├── (publico)/
│       │   │   │   ├── layout.tsx
│       │   │   │   ├── page.tsx                      # P1: portada
│       │   │   │   └── publicaciones/
│       │   │   │       ├── page.tsx                  # P2: listado y archivo
│       │   │   │       └── [enlace]/
│       │   │   │           └── page.tsx              # P3: detalle
│       │   │   └── admin/
│       │   │       ├── page.tsx                      # Redirección, no una vista
│       │   │       ├── (acceso)/
│       │   │       │   └── iniciar-sesion/
│       │   │       │       └── page.tsx              # A1
│       │   │       └── (panel)/
│       │   │           ├── layout.tsx
│       │   │           ├── publicaciones/
│       │   │           │   ├── page.tsx              # A2
│       │   │           │   ├── nueva/
│       │   │           │   │   └── page.tsx          # A3
│       │   │           │   └── [publicacion_id]/
│       │   │           │       └── editar/
│       │   │           │           └── page.tsx      # A4
│       │   │           ├── catalogos/
│       │   │           │   └── [catalogo]/
│       │   │           │       └── page.tsx          # A5
│       │   │           └── documentos/
│       │   │               └── page.tsx              # A6
│       │   ├── components/
│       │   │   ├── navegacion/
│       │   │   ├── formularios/
│       │   │   └── estados/
│       │   ├── features/
│       │   │   ├── portal-publico/
│       │   │   ├── sesion/
│       │   │   ├── editor-publicaciones/
│       │   │   ├── catalogos/
│       │   │   └── documentos/
│       │   ├── lib/
│       │   │   ├── api/
│       │   │   │   ├── contratos.ts
│       │   │   │   ├── servidor.ts
│       │   │   │   ├── navegador.ts
│       │   │   │   └── errores.ts
│       │   │   └── config/
│       │   │       ├── servidor.ts
│       │   │       └── publica.ts
│       │   └── styles/
│       │       ├── globals.css
│       │       └── tokens.css
│       └── tests/
│           ├── components/
│           ├── e2e/
│           └── fixtures/
├── infra/
│   └── env/
│       ├── development.env.example
│       ├── testing.env.example
│       ├── staging.env.example
│       └── production.env.example
└── docs/
    ├── product-vision.md
    ├── requirements-baseline.md
    ├── decision-log.md
    ├── functional-requirements.md
    ├── non-functional-requirements.md
    ├── business-rules.md
    ├── mvp-scope.md
    ├── risk-register.md
    ├── architecture.md
    ├── module-design.md
    ├── data-model.md
    ├── data-dictionary.md
    ├── api-design.md
    ├── ui-ux-design.md
    ├── security-design.md
    ├── project-structure.md
    ├── infrastructure-design.md
    ├── architecture-review.md
    ├── installation.md
    ├── development.md
    └── adr/
        └── README.md
```

El árbol enumera las ubicaciones previstas de aplicación, pruebas, operación y documentación; omite marcadores de paquete repetidos, artefactos generados y secretos locales. No se crean carpetas específicas para funcionalidades aplazadas.

## 2. Backend FastAPI

### Propiedad de entidades y dependencias

| Módulo | Paquete | Responsabilidad física |
|---|---|---|
| BE-01 · Identidad y autorización | `modulos/identidad/` | Cuenta, sesión, rol y asignación. Autenticación, actividad y expiración, revocación y capacidades. `ultima_actividad_en` se mantiene interna. |
| BE-02 · Publicaciones | `modulos/publicaciones/` | Publicaciones, fuentes, palabras clave y clasificaciones. Servicios editoriales, reglas de vigencia y contrato de lectura pública. |
| BE-03 · Catálogos | `modulos/catalogos/` | Carreras, tipos, categorías y destinatarios. Activación y referencias históricas. |
| BE-04 · Documentos | `modulos/documentos/` | Metadatos, vínculos, imagen principal, validación documental y acceso autorizado a S3. |
| BE-05 · Consultas públicas | `modulos/consultas_publicas/` | Portada, detalle, archivo, búsqueda y filtros. Consume contratos de lectura de otros módulos sin tablas transaccionales propias. |
| BE-06 · Auditoría | `modulos/auditoria/` | Acciones administrativas y AU-01. Registra el contexto mínimo que le entrega el caso de uso. No tiene router ni dependencia de sus consumidores. |

La dirección entre módulos conserva ARQ-02: **BE-01 → BE-06; BE-03 y BE-04 → BE-01 y BE-06; BE-02 → BE-01, BE-03, BE-04 y BE-06; BE-05 → BE-02, BE-03 y BE-04**. Las flechas van del consumidor al proveedor. Se usan operaciones o contratos del módulo propietario, sin escribir directamente en los repositorios vecinos.

`modelos.py` contiene el mapeo de las entidades de cada módulo; los repositorios ejecutan las operaciones concretas de persistencia. Se extraen reglas puras cuando permiten verificar el comportamiento sin MySQL. No se duplica cada entidad en varias representaciones internas ni se añade un repositorio genérico. Los esquemas Pydantic de HTTP quedan en `api/v1/esquemas/`: documentan el contrato de transporte y no serializan directamente entidades ORM.

### Adaptadores HTTP y coordinación en servicios

| Adaptador | Operaciones |
|---|---|
| `api/v1/publico/publicaciones.py` | PU-01, PU-02, PU-03, PU-05: portada, listado, detalle y filtros. |
| `api/v1/publico/documentos.py` | PU-04: descarga pública contextual. |
| `api/v1/admin/sesion.py` | ID-01–04: CSRF, inicio, consulta y cierre de sesión. |
| `api/v1/admin/publicaciones.py` | ED-01–04: listado, creación, consulta, edición y transiciones. |
| `api/v1/admin/catalogos.py` | CA-01–04: operaciones de catálogos aprobadas. |
| `api/v1/admin/documentos.py` | DO-01–05: repositorio, carga, metadatos y descarga administrativa. |
| `api/v1/admin/vinculos_documentales.py` | DO-06–07: lectura y actualización de adjuntos e imagen principal. |

Los routers **solo adaptan HTTP**: validan la forma de la petición, extraen identidad y precondiciones, invocan un caso de uso y traducen el resultado. `seguridad.py`, `precondiciones.py` y `errores.py` se ocupan de cookies y CSRF, sintaxis de etiquetas y Problem Details. No contienen transacciones ni deciden reglas entre módulos. La sesión, el permiso por recurso, el estado editorial y la etiqueta actual se comprueban con datos vigentes dentro del caso de uso al que corresponden.

- **DO-07:** el servicio de publicaciones coordina la transacción, bloquea la publicación, comprueba permisos, estado y ETag bajo el bloqueo y delega los vínculos a BE-04. Si hay un cambio efectivo, BE-02 actualiza la fecha editorial y coordina AU-01. Se confirma una sola transacción MySQL. BE-04 sigue siendo el único escritor de los vínculos; el router no marca la fecha ni invoca dos escrituras independientes.
- **PU-04:** el servicio de consultas públicas coordina una única lectura consistente en el MySQL primario con los contratos de BE-02 y BE-04: elegibilidad, vínculo y visibilidad se evalúan con el mismo instante UTC. BE-04 no llama a BE-02. La lectura termina antes de abrir S3; una descarga ya autorizada puede completarse después de una revocación, pero cada nueva solicitud comprueba de nuevo el acceso.
- **Identidad y ED-04:** sus servicios aplican respectivamente los vencimientos y la revocación de ARQ-07, y las capacidades específicas de la edición o transición, incluida `publicaciones.archivar` para cambiar el vencimiento de una vigente. Los límites, el orden de bloqueo y la comprobación bajo transacción siguen ARQ-04 y ARQ-07.

`main.py` compone la aplicación y registra routers y errores. `configuracion.py` valida la configuración del proceso. `infraestructura/mysql.py` suministra conexiones y sesiones transaccionales, sin decidir cuándo confirmar un caso de uso; `s3.py` encapsula el acceso a objetos, sin decidir su visibilidad. No se mantienen transacciones MySQL durante flujos de archivos. `registro_modelos.py` reúne el metadato para Alembic desde la composición, sin introducir importaciones laterales entre módulos.

`migrations/` define la ubicación de la futura secuencia Alembic del esquema MySQL. Las migraciones se revisan y ejecutan como operación separada del arranque. `operacion/` ubica el aprovisionamiento autorizado y el disparador de vencimientos; no son operaciones HTTP ni fijan aún su programación o despliegue.

## 3. Frontend Next.js

### Vistas y responsabilidades

| Superficie | Rutas |
|---|---|
| **Portal público** | P1 `/`; P2 `/publicaciones`, con archivo en `?estado=historica`; P3 `/publicaciones/[enlace]`. |
| **Panel administrativo** | A1 `/admin/iniciar-sesion`; A2 `/admin/publicaciones`; A3 `/admin/publicaciones/nueva`; A4 `/admin/publicaciones/[publicacion_id]/editar`; A5 `/admin/catalogos/[catalogo]`; A6 `/admin/documentos`. |

Los grupos `(publico)`, `(acceso)` y `(panel)` comparten marcos sin cambiar las URL. `/admin` solo redirige al acceso o al listado. El archivo reutiliza la vista P2 y no agrega una vista ni una operación de la API.

- `app/` compone páginas y marcos. El portal puede renderizar en servidor a partir de las proyecciones públicas; el listado y el archivo conservan filtros y paginación en la URL. Las funciones de portal, sesión, editor, catálogos y documentos mantienen componentes, formularios y ayudas de validación propios dentro de `features/`. FastAPI conserva la validación definitiva.
- `components/` contiene elementos compartidos realmente por varias pantallas: navegación, controles de formulario, confirmaciones, errores y estados. `styles/` define los tokens provisionales de ARQ-06 y los estilos base; CSS Modules puede alojar los estilos propios de cada componente.
- `lib/api/contratos.ts` y `errores.ts` contienen tipos y manejo de Problem Details del contrato REST, no modelos MySQL. La UI usa las capacidades de sesión como ayuda de presentación, conserva versiones de edición en memoria y no reemplaza la sesión de FastAPI. Los grupos y páginas no crean Route Handlers que dupliquen la API.

### Frontera entre servidor y navegador

`lib/api/servidor.ts` y `lib/config/servidor.ts` son módulos exclusivos del servidor, protegidos contra importación desde componentes de cliente. La URL interna y la configuración operativa quedan allí. Los enlaces canónicos se resuelven con el origen público validado del entorno en ejecución, nunca a partir de un `Host` arbitrario ni de un valor fijado al compilar. El cliente de navegador llama a `/api/v1` en el origen común, con los encabezados previstos en ARQ-05; no lee la cookie `HttpOnly`. Solo valores explícitamente públicos pueden llegar a `config/publica.ts` o a variables expuestas al navegador.

No importar el cliente de servidor desde un archivo de exportación compartido por el navegador ni enviar configuraciones o respuestas internas como propiedades renderizadas. Next.js no recibe credenciales de MySQL o S3. Ni el token de sesión, ni fuentes privadas, ni borradores sensibles se guardan en almacenamiento persistente del navegador. La documentación y las pruebas deben comprobar que el paquete de cliente no contiene valores exclusivos del servidor.

### Caché, visibilidad y revocación

- Las vistas y solicitudes que dependen de visibilidad, vigencia o sesión conservan **`no-store`** de ARQ-05. En Next.js se evitan la caché de datos, la generación estática y la regeneración de páginas para esas respuestas. No se introduce una caché compartida, prefetch o reutilización de datos del enrutador que permita seguir mostrando contenido retirado. Al volver o restaurar una vista, se comprueba la vigencia antes de mostrar contenido previamente cargado.
- **Imágenes y documentos revocables:** cargar imágenes preparadas para web y verificarlas en BE-04. Portada y detalle usan la URL contextual de PU-04 con `no-store`. No se usa el optimizador de Next.js, un CDN editorial, variantes generadas al consultar ni URLs directas de S3. Si no hay imagen pública, no se reserva espacio.
- `public/identidad/` admite solo recursos institucionales estáticos autorizados. Esos recursos no son archivos editoriales y pueden tener una política propia. En rutas administrativas con ETag se preserva también `no-transform`. Retirar un elemento impide nuevas entregas por su contexto; no borra bytes ya entregados.

## 4. Dependencias y entornos de desarrollo

| Uso | Dependencias y motivo |
|---|---|
| **API imprescindible** | Python, FastAPI, Uvicorn y Pydantic para ejecución ASGI y validación del contrato. SQLAlchemy y PyMySQL para MySQL y transacciones. Boto3 se mantiene como propuesta de cliente compatible con S3. |
| **Seguridad y contenido imprescindibles** | Una biblioteca Argon2id establecida, con `argon2-cffi` como candidata, y soporte multipart mediante `python-multipart`. Markdown restringido, sanitización y validación de archivos son capacidades necesarias; las bibliotecas concretas y el alcance de la inspección se validan según ARQ-05 y ARQ-07. |
| **Operación MySQL** | Alembic para gestionar revisiones del esquema. Se usa como operación separada con herramientas y dependencias bloqueadas. |
| **Web imprescindible** | Node.js, Next.js y React para servir la interfaz. TypeScript para verificación y compilación. El sistema visual inicial puede construirse con CSS Modules y tokens sin otra biblioteca de estilos. |
| **Desarrollo y verificación** | `pytest` para backend; Vitest y React Testing Library como propuesta para componentes; Playwright para E2E; Ruff y ESLint como controles de código. No se instalan estas herramientas en el runtime de producción salvo una necesidad operativa justificada. |
| **Entrega reproducible** | Docker, Docker Compose y GitHub Actions, de acuerdo con el MVP aprobado. |
| **Posteriores o prescindibles al inicio** | Tailwind CSS, Prettier, una biblioteca adicional de formularios, generación automática de tipos, Dependabot y MySQL Workbench. Se incorporan si resuelven una necesidad concreta; no son dependencias del runtime inicial. |

### Paquete Python con `src/`

`apps/api/pyproject.toml` declara el paquete de distribución, sus dependencias y sus grupos de desarrollo. El backend de construcción propuesto es setuptools, configurado para descubrir `portal_fce` y sus subpaquetes **solo bajo `src/`**. Uvicorn, pytest, Alembic y las entradas operativas usan el nombre de paquete instalado, no rutas añadidas manualmente a `PYTHONPATH`.

| Contexto | Instalación prevista |
|---|---|
| **Desarrollo** | Crear `.venv` con la versión acordada de Python, instalar dependencias bloqueadas de desarrollo y de construcción, e instalar el propio paquete en modo editable desde `apps/api`, sin resolver otra vez sus dependencias. |
| **Pruebas y CI** | Las pruebas usan el mismo paquete instalado y los mismos bloqueos. Además del flujo editable de desarrollo, CI construye e instala la rueda en un entorno limpio para comprobar que los imports funcionan sin depender del directorio de trabajo o del árbol fuente. |
| **Docker** | La etapa de construcción usa las herramientas bloqueadas de construcción y produce la rueda. La imagen de ejecución instala las dependencias de producción y esa rueda sin re-resolver dependencias; no usa instalación editable ni monta `src/` como ruta de imports. Las pruebas y las migraciones consumen el paquete instalado en su entorno correspondiente. |

### Bloqueos compatibles con Windows y Linux

- `.python-version` fija la versión de referencia. `pyproject.toml` es la fuente de dependencias directas; **pip-tools** se propone para generar los bloqueos. `requirements-prod.txt` contiene las dependencias de ejecución; `requirements-dev.txt` es el conjunto completo de desarrollo, sin alterar las versiones de producción que comparte; `requirements-build.txt` fija las herramientas para compilar o instalar el propio paquete. Este último bloqueo permite construir sin trasladar herramientas de prueba a la imagen final.
- Partir de **un bloqueo por finalidad, no por sistema operativo**. Resolver y probar instalaciones limpias en Windows y en el Linux usado por Docker. Si las resoluciones son compatibles, conservar los mismos archivos y usar, cuando haga falta, marcadores de plataforma y hashes de los artefactos admitidos. Un bloqueo generado en un solo sistema no se considera portable hasta verificar el otro.
- Si una finalidad realmente requiere resoluciones incompatibles, separar solo ese bloqueo por plataforma, generado desde las mismas declaraciones y documentando la causa. No duplicar los demás. Cuando se usen hashes, ambos entornos deben poder reproducir la instalación sin seleccionar artefactos no registrados.
- `.nvmrc` fija Node.js y `package-lock.json` fija el árbol de `apps/web`. Usar el mismo bloqueo con `npm ci` en Windows y Linux y comprobar sus dependencias opcionales o nativas en cada plataforma. No se necesita un workspace npm en la raíz. Las versiones exactas, arquitecturas soportadas y generación final de bloqueos quedan pendientes de verificación.

## 5. Infraestructura, configuración y documentación

| Elemento | Responsabilidad |
|---|---|
| **Dockerfiles y `.dockerignore`** | `apps/api` y `apps/web` son contextos independientes, cada uno con su `Dockerfile` y su propio `.dockerignore`. Excluir secretos y archivos `.env` reales, dependencias locales, cachés, cobertura y artefactos de pruebas. El contexto de API excluye `.venv` y cachés de Python; el web, `node_modules`, `.next` y estados autenticados de Playwright. El código y los bloqueos necesarios se incluyen desde el contexto correspondiente. No usar la raíz como contexto ni confiar en un único `.dockerignore` global. |
| **`compose.yaml`** | Entrada de desarrollo e integración con ambos contextos, MySQL y almacenamiento local compatible con S3. Su presencia no fija la topología de staging o producción. |
| **`infra/env/`** | Ejemplos sin secretos para desarrollo, pruebas, staging y producción. Identificar qué variables consume cada proceso y si son de compilación o ejecución. Cada entorno usa datos, credenciales y espacios S3 independientes. Los secretos se inyectan en ejecución en el proceso que los necesita; no se copian al contexto Docker, a la imagen web ni a etapas o artefactos de compilación. |
| **`ci.yml` y `staging.yml`** | Ubicación de los controles de integración y de la automatización demostrativa. CI verifica bloqueos, análisis estático, tipos, pruebas y contrato. El artefacto operativo de migración se construye desde el mismo contexto y revisión de `apps/api` con el paquete instalado, Alembic y sus revisiones. Se registra su digest junto a los de web y API; staging ejecuta una sola migración con identidad de esquema separada. El workflow de staging queda condicionado al proveedor y a sus controles; no se define aquí un workflow de producción. |
| **`README.md`, `docs/installation.md`, `docs/development.md`** | Orientación del repositorio, instalación reproducible, configuración, arranque local, pruebas y actualización de bloqueos. El aprovisionamiento confidencial se guía por ARQ-07. |
| **`decision-log.md` y `docs/adr/`** | El registro aprobado conserva los IDs originales. Los ADR describen nuevas decisiones o revisiones justificadas y enlazan a la línea base, sin copiarla. |
| **Documentación de API** | [ARQ-05](api-design.md) es el contrato aprobado. OpenAPI se generará desde routers y esquemas de FastAPI y puede verificarse como artefacto de CI. No se crea una especificación manual paralela ni se introduce una ruta de negocio para documentación. AU-01 queda interno. |

`.gitignore` excluye entornos virtuales, archivos `.env` reales, dependencias instaladas, temporales, compilaciones, cobertura, reportes y estados autenticados. No excluye los bloqueos ni las plantillas sin secretos.

## 6. Convenciones y organización de pruebas

- **Nombres:** `snake_case` para paquetes y archivos Python, carpetas web en minúsculas y sin tildes, `PascalCase` para componentes React y nombres reservados de App Router donde corresponda. Mantener términos de los módulos y del contrato, incluidos IDs y rutas, sin aliases que inventen otros conceptos.
- **`apps/api/tests/unit/`:** reglas editoriales, vencimientos, permisos, proyecciones y validaciones de archivos. Mantener las pruebas independientes de red y persistencia. No requieren duplicar la implementación en repositorios simulados.
- **`apps/api/tests/integration/`:** FastAPI por sus rutas aprobadas y, donde corresponda, MySQL y S3 compatible reales en entorno aislado. Comprobar restricciones, migraciones, autorización, expiración, revocación, ETag bajo bloqueo, auditoría atómica y la reconciliación de fallos parciales.
- **`apps/web/tests/components/`:** formularios, catálogo, filtros, foco, errores y recuperación de conflictos. Los casos que dependen del renderizado de servidor se comprueban por el flujo real en navegador.
- **`apps/web/tests/e2e/`:** recorridos sobre Next.js y FastAPI: crear y publicar, buscar, descargar, archivar y retirar; acceso, revocación de sesión y revocación de una imagen o adjunto. Verificar que volver a una vista o repetir la URL contextual no reutilice una representación retirada ni sirva una copia de un optimizador. Usar datos ficticios y no versionar credenciales de prueba.
- **Controles de entrega:** validar los bloqueos en las plataformas declaradas, construir la rueda e instalarla en limpio, y comprobar los contextos Docker y el paquete de navegador para descartar filtraciones de secretos. Mantener los controles dentro de la estrategia híbrida acordada en DEC-020.

## 7. Decisiones técnicas pendientes

1. Confirmar versiones y arquitecturas soportadas de Python y Node.js y validar los bloqueos en Windows y en el Linux de las imágenes.
2. Confirmar compatibilidad del emulador S3 y el proveedor; elegir y validar bibliotecas de Markdown, sanitización y archivos, conforme a ARQ-05 y ARQ-07.
3. Validar con Next.js la separación servidor/navegador, el origen canónico en ejecución, la navegación de retorno y `no-store`. Medir el peso y el rendimiento de las imágenes preparadas para web.
4. Validar en los destinos candidatos el enrutamiento HTTPS, la inyección de secretos, los artefactos, el respaldo y los vencimientos definidos en [ARQ-09](infrastructure-design.md), sin trasladar la topología de Compose local a todos los entornos.

**Fuentes:** [visión](product-vision.md), [línea base](requirements-baseline.md), [decisiones](decision-log.md), [requisitos funcionales](functional-requirements.md), [requisitos no funcionales](non-functional-requirements.md), [reglas de negocio](business-rules.md), [alcance](mvp-scope.md), [riesgos](risk-register.md), [arquitectura](architecture.md), [módulos](module-design.md), [modelo de datos](data-model.md), [diccionario](data-dictionary.md), [API](api-design.md), [UI/UX](ui-ux-design.md) y [seguridad](security-design.md).
