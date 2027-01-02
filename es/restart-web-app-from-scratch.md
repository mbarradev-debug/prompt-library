---
title: Reiniciar una app web desde cero (repo nuevo sin historial, auditoría y backlog en Linear)
tool: Claude Code con gh autenticado y el MCP de Linear conectado
use-when: Quieres borrar el historial de Git de una app web, recrear el repo en GitHub ordenado y dejar un backlog de mejoras detallado en Linear
requires: gh autenticado (con scope delete_repo), MCP de Linear, acceso de administrador al repo
tags: [git, github, audit, linear, documentation]
---

> Pensado para un proyecto Node con npm, GitHub Actions y Linear. Reemplaza los marcadores entre corchetes, ajusta los comandos a tus scripts y borra las líneas que no apliquen.

# [NOMBRE_PROYECTO] desde cero: repo nuevo, auditoría y backlog en Linear

Eres un ingeniero senior y me vas a ayudar a **reiniciar [NOMBRE_PROYECTO] desde cero**. Es [DESCRIPCIÓN_BREVE], hecho con [STACK], y está desplegado en [PLATAFORMA_DEPLOY] en [URL_PRODUCCIÓN].

Quiero empezar limpio:

- Borrar todo el historial de Git.
- Recrear el repositorio en GitHub, ordenado y bien presentado.
- Auditar el código.
- Dejar en Linear un backlog de mejoras tan bien detallado que nadie se enrede al resolverlas.

Trabaja por fases. **En cada punto marcado con ⏸️ te detienes, me muestras lo que tienes y esperas mi respuesta antes de seguir.**

## Reglas generales

- **El contrato de la API no cambia.** Otras apps consumen [ENDPOINTS_PÚBLICOS]. En estos endpoints se mantienen las rutas, los métodos, los parámetros, los códigos de estado HTTP y los nombres, tipos y significado de los campos del JSON. Cualquier cosa que lo toque, aunque sea "compatible", va en la lista de **requiere decisión** y no se hace sin preguntarme.
- Fuera de eso tienes libertad total para proponer cambios de estructura, refactors, dependencias, configuración y tooling.
- Hasta la fase 4 no modificas el código de la aplicación. Solo preparas el repo, auditas y escribes documentación.
- El repo nuevo será **[PÚBLICO_O_PRIVADO]**:
  - README, CLAUDE.md, AGENTS.md, mensajes de commit, descripción y topics del repo van en **[IDIOMA_REPO]**.
  - Las issues de Linear y el tutorial van en **[IDIOMA_ISSUES]**.
- **No agregues un archivo LICENSE** sin preguntarme. Si crees que conviene una licencia, propónmela en la lista de decisiones.
- Usa `gh`, que está instalado y autenticado en mi Mac, para todo lo relacionado con GitHub.
- Si encuentras un secreto real expuesto, ya sea una credencial, una API key o un token, **detente y avísame de inmediato**, porque habrá que rotarlo.

---

## Fase 1: respaldo y copia limpia

Trabaja dentro de la carpeta desde donde me ejecutas.

1. **Respaldo del repo antiguo, fuera del proyecto.** Crea `~/Backups/[REPO]-antiguo-AAAAMMDD/` y guarda ahí:
   - Un mirror completo: `git clone --mirror https://github.com/[USUARIO]/[REPO].git ~/Backups/[REPO]-antiguo-AAAAMMDD/[REPO].git`
   - Las issues y PRs exportadas a JSON: `gh issue list --state all --limit 1000 --json ...` y `gh pr list --state all --limit 1000 --json ...`, ambas sobre `[USUARIO]/[REPO]`.
   - La configuración actual del repo: `gh repo view [USUARIO]/[REPO] --json description,homepageUrl,repositoryTopics,visibility`.
2. **Revisa el historial antiguo en busca de secretos.** Usa `gitleaks` si está instalado y, si no, `git log -p --all` con búsquedas de patrones como `PASS`, `KEY`, `TOKEN`, `SECRET`, los nombres de tus variables de entorno y archivos `.env`. Si el historial fue público, cualquier secreto que aparezca hay que rotarlo aunque borremos el repo.
3. **Copia de trabajo:** `gh repo clone [USUARIO]/[REPO]` y entra a la carpeta.
4. **Borra todo rastro de Git:**
   - Elimina la carpeta `.git/` con `rm -rf .git`.
   - Busca y elimina cualquier otro `.git` o `.gitmodules` en subcarpetas.
   - Busca en el código y en la documentación las referencias al historial antiguo y elimínalas o reescríbelas: IDs de issues antiguas de Linear, números de PR, nombres de ramas antiguas y links a commits, PRs o issues del repo viejo.
   - **Conserva** `.gitignore`, `.github/workflows/` (el CI) y los hooks de Git del proyecto. No son historial: son configuración del proyecto y los necesitamos.
5. **Verifica que la copia limpia funciona:** corre `npm ci`, `npm run lint`, `npx tsc --noEmit`, `npm run test` y `npm run build`, y anota los resultados.
6. **Escanea la copia limpia en busca de secretos** antes de que exista el primer commit: confirma que no hay `.env` con valores reales ni credenciales escritas en el código.

⏸️ **Detente** y muéstrame:
- La ruta del respaldo y qué contiene.
- El resultado de la búsqueda de secretos en el historial antiguo y en la copia limpia.
- Qué rastros de Git eliminaste.
- El resultado de los comandos de verificación.

---

## Fase 2: auditoría (sin modificar código)

### Paso 0: entender el proyecto antes de opinar

- Lee `README.md`, `AGENTS.md`, `CLAUDE.md` y la documentación de `docs/`, si existen.
- El framework puede tener cambios que rompen compatibilidad con lo que conoces de memoria. Antes de afirmar que algo está mal en la caché, las rutas o la configuración, revisa la documentación de la versión instalada.
- Corre `npm audit` y `npm outdated`.

### Áreas a revisar

Busca problemas reales de este proyecto, no una checklist genérica.

**Seguridad**
- Que las credenciales ([VARIABLES_SECRETAS]) nunca lleguen al cliente, a los logs ni a las respuestas de error.
- Qué información interna se filtra en los mensajes de error.
- La validación de entradas en los endpoints.
- Abuso y costo: qué pasa si alguien llama miles de veces a un endpoint con parámetros distintos, y si la caché protege de verdad la cuota de [API_EXTERNA].
- Las cabeceras de seguridad y el CORS de la API, considerando qué clientes la consumen.
- Que las rutas internas o de desarrollo estén realmente bloqueadas en producción.
- El contenido de `public/`.

**Dependencias**
- Las vulnerabilidades, separando las que afectan a producción de las que solo afectan a desarrollo.
- Las dependencias sin uso o muy desactualizadas, indicando el riesgo de cada actualización mayor.
- La versión de Node del CI frente a la que usa [PLATAFORMA_DEPLOY].

**Calidad de código y estructura**
- Código muerto, duplicación, tipos débiles (`any`, casts, `!`) y manejo de errores inconsistente.
- Patrones típicos de código generado por IA: abstracciones innecesarias, código defensivo redundante, archivos que nadie importa y comentarios que no coinciden con el código.
- La carpeta `docs/`:
  - Si describe fielmente el código actual.
  - Si conviene condensarla.
  - Si conviene traducirla al idioma del repo.
- Los casos importantes sin tests, sobre todo en [MÓDULOS_CRÍTICOS] y los endpoints.

**Rendimiento**
- La duración de la caché frente a la frecuencia real con que [API_EXTERNA] actualiza sus datos. Calcula cuántas llamadas se hacen hoy y cuántas podrían hacerse.
- El tamaño del bundle del cliente y qué se podría cargar de forma diferida.
- Los componentes cliente que podrían ser componentes de servidor.

**Orden del repositorio y tooling para agentes**
- Qué falta para que el repo se vea profesional: plantilla de PR, Dependabot, CODEOWNERS, `.nvmrc`, `engines` en `package.json`, etc.
- Qué conviene agregar en `.claude/`: comandos, subagentes (por ejemplo, un guardián del contrato de la API), hooks y permisos en `settings.json`. Propón solo lo que aporte valor real.

### Reglas para los hallazgos

- Cada hallazgo lleva **evidencia**: archivo y línea, salida de un comando o un caso reproducible. Si no lo pudiste verificar, no lo incluyas, o márcalo como "a confirmar".
- Clasifica cada hallazgo por severidad: crítica, alta, media o baja.
- Si algo parece un problema pero tiene una razón documentada, descártalo y anótalo en una lista de descartados.

⏸️ **Detente** y muéstrame:
- Un resumen de la auditoría.
- El **plan de issues** en una tabla con estas columnas: orden, título, severidad, área, archivos afectados, tamaño (S/M/L) y dependencias.
- La lista de **requiere decisión**.
- La lista de **descartados**.

---

## Fase 3: README, CLAUDE.md y AGENTS.md (antes del primer commit)

Escribe estos archivos para que el repo nazca ordenado. Deben describir el proyecto **tal como está hoy**, no como quedará después de las mejoras.

- **README.md**
  - Qué es el proyecto y para quién es.
  - El link a la app en producción.
  - Un screenshot.
  - Las funcionalidades.
  - La documentación breve de los endpoints públicos, con un ejemplo de `curl` y la respuesta.
  - El stack.
  - Cómo correrlo localmente, incluidas las variables de entorno y cómo obtener credenciales de [API_EXTERNA].
  - Los scripts disponibles, cómo correr los tests y cómo funciona el deploy.
  - De dónde vienen los datos.
  - Sin badges falsos ni secciones de relleno.
- **AGENTS.md**: las instrucciones para cualquier agente de IA, en un texto conciso y preciso.
  - Contexto y stack.
  - La regla del contrato de la API, en un lugar destacado.
  - Los comandos de verificación.
  - Qué hacer siempre, qué preguntar antes y qué no hacer nunca.
  - Un mapa de carpetas.
  - El aviso de revisar la documentación de la versión instalada del framework.
  - Debe coincidir exactamente con el código, sin inventar nada.
- **CLAUDE.md**: importa `@AGENTS.md` y agrega solo lo específico de Claude Code, si hay algo.

⏸️ **Detente** y muéstrame los tres archivos para que los apruebe.

---

## Fase 4: borrar el repo antiguo y crear el nuevo

1. ⏸️ **Pídeme confirmación explícita** antes de borrar el repo antiguo. Recuérdame que el respaldo está en `~/Backups/...`.
   - Si `gh` no tiene permiso para borrar, pídeme que corra `gh auth refresh -h github.com -s delete_repo`.
   - Con mi confirmación, corre `gh repo delete [USUARIO]/[REPO] --yes`.
2. **Inicializa Git:**
   - Corre `git init -b main`.
   - **Antes de cualquier `git add`**, agrega la línea `tutorial/` a `.git/info/exclude`, para mantenerla como una carpeta solo local.
   - Crea la carpeta `tutorial/` vacía.
   - Verifica con `git check-ignore -v tutorial/` que esté ignorada.
3. **Primer commit:** `git add -A`. Revisa con `git status` que no entre nada indebido: `.env*` con valores, `node_modules`, la carpeta de build ni `tutorial/`. Después haz el commit con el mensaje `Initial commit`.
4. **Crea el repo nuevo:** `gh repo create [USUARIO]/[REPO] [FLAG_VISIBILIDAD] --source=. --remote=origin --push` y agrega una descripción de una línea.
5. **Configura el "About" y los ajustes:**
   - `gh repo edit` con:
     - `--homepage [URL_PRODUCCIÓN]`
     - Una descripción clara.
     - Entre 8 y 12 topics relevantes sobre el stack y el tema del proyecto.
     - `--enable-wiki=false`.
     - `--enable-projects=false`.
     - `--delete-branch-on-merge`.
     - Solo squash merge activado.
   - Crea con `gh api` un ruleset para `main` que:
     - Exija PR para cambiar `main`, sin aprobaciones obligatorias, porque trabajo solo.
     - Exija que pasen los checks del CI: [CHECKS_DEL_CI].
     - Bloquee el force push y el borrado de la rama.
6. ⏸️ **Detente** y dime dos cosas que debo hacer a mano:
   - **[PLATAFORMA_DEPLOY]:** reconectar el proyecto al repo nuevo. Explícame qué pasa con el deploy actual mientras tanto.
   - **Linear:** conectar la integración de GitHub con el repo nuevo, para que las ramas y las PRs se vinculen solas.

---

## Fase 5: proyecto en Linear e issues

1. Busca el proyecto antiguo en Linear y **archívalo**. Si la herramienta no permite archivarlo, avísame para hacerlo a mano.
2. Crea un **proyecto nuevo "[NOMBRE_PROYECTO]"** en el mismo equipo, con una descripción breve y el link al repo nuevo.
3. Crea la label `auditoría` y una label por área: `seguridad`, `dependencias`, `calidad`, `rendimiento`, `tooling`, `repo` y `documentación`.
4. Crea **una issue por cada cambio aprobado** en la fase 2. Cada una equivale a una rama y una PR que se pueda revisar en unos 15 minutos, con un diff idealmente menor a 300 líneas; si es más grande, divídela.

### Formato obligatorio de cada issue

Cada issue la va a resolver un agente a partir de su identificador. Por eso cada una tiene que entenderse sola, sin contexto extra.

**Título:** corto y en imperativo.

**Descripción** con estas secciones, en este orden:

1. **Explicación simple.** Tres a cinco líneas para alguien que **no sabe programar**. Explican qué problema hay, por qué importa y qué gana el proyecto o sus usuarios cuando se resuelve. Sin jerga técnica; si un término es inevitable, se explica con una analogía cotidiana.
2. **Contexto técnico.** El problema exacto y por qué ocurre.
3. **Evidencia.** Archivos y líneas, o la salida de comandos.
4. **Solución propuesta.** Pasos concretos y numerados, con los archivos a crear o modificar. Sin escribir el código completo.
5. **Fuera de alcance.** Lo que esta issue NO debe tocar.
6. **Criterios de aceptación.** Una lista verificable, que siempre incluye:
   - Pasan `npm run lint`, `npx tsc --noEmit`, `npm run test`, `npm run test:e2e` y `npm run build`.
   - Los tests de contrato pasan **sin haber sido modificados** (excepto en la issue que los crea).
7. **Cómo verificar.** Los comandos o pasos manuales para comprobar que funciona.
8. **Riesgo para el contrato de la API.** "Ninguno", o una explicación.
9. **Dependencias.** Qué issues deben estar terminadas antes.

Además, cada issue lleva:
- La label `auditoría` y la label de su área.
- Una prioridad según la severidad.
- Relaciones "blocked by" según sus dependencias.

### Orden

1. **Primera issue, obligatoria: tests de contrato** para los endpoints públicos, con [API_EXTERNA] mockeada. Deben fallar si cambia cualquier ruta, parámetro, código de estado, nombre de campo o tipo de dato. Todas las demás issues quedan bloqueadas por esta.
2. Seguridad crítica y alta.
3. Tests de partes críticas, orden del repo y tooling de agentes.
4. Rendimiento.
5. Calidad de código y documentación.
6. **Última issue: tutorial local para replicar el proyecto** (ver abajo).

### La issue del tutorial (especial)

Título sugerido: "Escribir tutorial local para replicar el proyecto desde cero". Queda bloqueada por todas las demás, porque documenta el estado final del proyecto. Su descripción debe decir explícitamente lo siguiente:

- **Esta issue NO lleva rama, commit ni PR.** Todo se escribe en la carpeta `tutorial/` de la raíz del proyecto, que está excluida en `.git/info/exclude` y **nunca debe entrar a Git**.
  - Antes de empezar y al terminar, verificar con `git status` y `git check-ignore -v tutorial/` que la carpeta sigue ignorada.
  - No mover la exclusión a `.gitignore`.
  - Al terminar, la issue se cierra a mano.
- El objetivo es que yo pueda **replicar el proyecto desde cero**, como un curso paso a paso, en varios archivos Markdown numerados (`01-...md`, `02-...md`, ...). Debe cubrir:
  - Los requisitos previos.
  - Cómo obtener las credenciales de [API_EXTERNA] y sus particularidades.
  - Cómo crear el proyecto.
  - Cada capa construida en orden, desde el acceso a datos hasta la interfaz.
  - Los tests unitarios y E2E.
  - El CI y los hooks de Git.
  - El deploy en [PLATAFORMA_DEPLOY] con variables de entorno.
  - El flujo de trabajo con Linear, ramas y PRs, y el setup de Claude Code (CLAUDE.md, AGENTS.md y `.claude/`).
  - En cada paso, el **porqué** de cada decisión de diseño.
- Estilo pedagógico:
  - Explicar cada concepto nuevo en lenguaje simple antes de usarlo.
  - Explicar cada comando por separado (qué hace y para qué sirve aquí) antes de mostrarlos combinados.
  - Mostrar siempre un ejemplo concreto en un bloque de código, referenciado desde el texto, como en un libro de programación.

---

## Cierre

⏸️ Antes de crear las issues, confirma conmigo el plan final de la fase 2 si cambió algo. Al terminar, muéstrame:

- El link al repo nuevo y al proyecto de Linear.
- La lista de issues creadas, con su identificador y en el orden en que deben resolverse.
- Las acciones manuales pendientes: [PLATAFORMA_DEPLOY], la integración de Linear con GitHub y la rotación de secretos, si encontraste alguno.
