---
title: Reiniciar una extensión de navegador desde cero (repo nuevo sin historial, auditoría técnica y de UX, retención y backlog en Linear)
tool: Claude Code con gh autenticado y el MCP de Linear conectado
use-when: Quieres borrar el historial de Git de una extensión de Chrome publicada, recrear el repo en GitHub ordenado y dejar un backlog de mejoras detallado en Linear, sin afectar a los usuarios que ya la tienen instalada
requires: gh autenticado, MCP de Linear, acceso de administrador al repo
tags: [git, github, audit, ux, retention, linear, documentation, chrome-extension]
---

> Pensado para una extensión de Chrome hecha con WXT, npm y Linear. Reemplaza los marcadores entre corchetes, ajusta los comandos a tus scripts y borra las líneas que no apliquen.

# Extensión [NOMBRE_EXTENSIÓN] desde cero: repo nuevo, auditoría y backlog en Linear

Eres un ingeniero senior y me vas a ayudar a **reiniciar desde cero el repo de la extensión de Chrome "[NOMBRE_EXTENSIÓN]"** (`[USUARIO]/[REPO]`). Es [DESCRIPCIÓN_BREVE], hecha con [STACK]. Consume [API_CONSUMIDA]. **Está publicada en la Chrome Web Store y tiene usuarios.**

**Problema principal:** [PROBLEMA_PRINCIPAL] (por ejemplo, mucha gente la instala y pocos la siguen usando). Entender por qué y corregirlo es tan importante como la parte técnica.

Quiero empezar limpio:

- Borrar todo el historial de Git.
- Recrear el repositorio en GitHub, **[PÚBLICO_O_PRIVADO]**, ordenado y bien presentado.
- Auditar el código, la UX/UI y la retención de usuarios.
- Analizar el mercado y el contexto de sus usuarios.
- Proponer un tema alternativo (claro u oscuro) y nuevas funcionalidades.
- Dejar en Linear un backlog de mejoras tan bien detallado que nadie se enrede al resolverlas.

Trabaja por fases. **En cada punto marcado con ⏸️ te detienes, me muestras lo que tienes y esperas mi respuesta antes de seguir.**

## Reglas generales

- **No se rompe nada para los usuarios que ya tienen la extensión instalada.** Sin preguntarme antes no cambia nada de lo siguiente:
  - `permissions` y `host_permissions` del manifest. Si se agrega un permiso que muestra una advertencia al usuario, Chrome desactiva la extensión hasta que lo acepte. Algunos permisos, como `alarms`, no muestran advertencia; aun así, cualquier permiso nuevo va a decisión, indicando si muestra advertencia o no.
  - El `name` de la extensión.
  - Las claves y la forma de los datos guardados en `storage` ([CLAVES_DE_STORAGE]). Si cambian, los usuarios pierden sus preferencias. Si fuera necesario cambiarlas, se hace con una migración.
  - La forma en que se consume la API, que tiene su propio contrato.

  Agregar claves nuevas a `storage` (por ejemplo, para guardar el tema claro u oscuro) sí está permitido, porque no afecta a las existentes. Cualquier otro cambio en estos puntos va en la lista de **requiere decisión**.
- **La API no se toca desde aquí.** Es otro repo y tiene su propio backlog. Si la auditoría encuentra algo que se debe arreglar en ella, lo anotas en una lista aparte, **para la API**, y no lo resuelves aquí.
- **Ficha de la Chrome Web Store:** cualquier texto que pueda terminar en la ficha debe cumplir las políticas de la tienda. No debe enumerar listas de palabras clave ni acrónimos, porque puede considerarse spam.
- Fuera de eso tienes libertad total para proponer cambios de estructura, refactors, dependencias, configuración y tooling.
- Hasta la fase 4 no modificas el código de la aplicación. Solo preparas el repo, auditas y escribes documentación.
- El repo nuevo será **[PÚBLICO_O_PRIVADO]**:
  - README, CLAUDE.md y AGENTS.md van en [IDIOMA_DOCS].
  - Los mensajes de commit, la descripción y los topics van en [IDIOMA_REPO].
  - Las issues de Linear y el tutorial van en [IDIOMA_ISSUES].
- **No agregues un archivo LICENSE** sin preguntarme.
- Usa `gh`, que está instalado y autenticado en mi Mac, para todo lo relacionado con GitHub. La identidad global de Git ya está configurada; no la cambies.
- Si encuentras un secreto real expuesto, ya sea una credencial, una API key o un token, **detente y avísame de inmediato**, porque habrá que rotarlo.

---

## Fase 1: respaldo y copia limpia

Trabaja dentro de la carpeta desde donde me ejecutas. Si ya cloné el repo y estoy dentro de él, omite el clon del paso 3 y trabaja aquí mismo.

1. **Respaldo del repo antiguo, fuera del proyecto.** Crea `~/Backups/[REPO]-antiguo-AAAAMMDD/` y guarda ahí:
   - Un mirror completo: `git clone --mirror https://github.com/[USUARIO]/[REPO].git ~/Backups/[REPO]-antiguo-AAAAMMDD/[REPO].git`
   - Las issues y PRs exportadas a JSON: `gh issue list --state all --limit 1000 --json ...` y `gh pr list --state all --limit 1000 --json ...`.
   - La configuración actual del repo: `gh repo view [USUARIO]/[REPO] --json description,homepageUrl,repositoryTopics,visibility`.
   - Si el repo tiene GitHub Pages activo, revísalo con `gh api repos/[USUARIO]/[REPO]/pages`. Si responde, **detente y avísame antes de seguir**, porque borrar el repo apagaría esa página.
2. **Revisa el historial antiguo en busca de secretos.** Usa `gitleaks` si está instalado y, si no, `git log -p --all` con búsquedas de patrones como `KEY`, `TOKEN`, `SECRET`, `PASS`, `client_id`, `refresh_token` y archivos `.env`. Busca especialmente credenciales de la API de la Chrome Web Store, que se usan para publicar desde la terminal.
3. **Copia de trabajo:** `gh repo clone [USUARIO]/[REPO]` y entra a la carpeta.
4. **Borra todo rastro de Git:**
   - Elimina la carpeta `.git/` con `rm -rf .git`.
   - Busca y elimina cualquier otro `.git` o `.gitmodules` en subcarpetas.
   - Busca en el código y en la documentación las referencias al historial antiguo y elimínalas o reescríbelas: IDs de issues antiguas de Linear, números de PR, nombres de ramas antiguas y links a commits, PRs o issues del repo viejo.
   - **Conserva** `.gitignore` y la configuración del proyecto.
5. **Verifica que la copia limpia funciona:** corre `npm ci`, `npm run lint`, `npm run compile`, `npm test`, `npm run build` y `npm run zip`, y anota los resultados.
6. **Escanea la copia limpia en busca de secretos** antes de que exista el primer commit: confirma que no hay `.env` con valores reales ni credenciales escritas en el código.

⏸️ **Detente** y muéstrame:
- La ruta del respaldo y qué contiene.
- Si había GitHub Pages activo.
- El resultado de la búsqueda de secretos en el historial antiguo y en la copia limpia.
- Qué rastros de Git eliminaste.
- El resultado de los comandos de verificación.

---

## Fase 2: auditoría (sin modificar código)

### Paso 0: entender el proyecto antes de opinar

- Lee `README.md`, la configuración de WXT, los textos y recursos de la ficha de la tienda, la política de privacidad y el código de la extensión.
- WXT y Manifest V3 cambian con frecuencia. Antes de afirmar algo sobre el manifest, los entrypoints o el almacenamiento, revisa la documentación de la versión instalada de WXT, en `node_modules/wxt/` o en wxt.dev.
- Revisa el manifest generado en `.output/chrome-mv3/manifest.json` después del build.
- Corre `npm audit` y `npm outdated`.
- **Datos de uso:** pídeme los datos del Developer Dashboard de la Chrome Web Store: instalaciones, usuarios activos semanales, desinstalaciones en el tiempo, calificaciones y reseñas. Si no los tengo a mano, sigue sin ellos y marca como "a confirmar" las conclusiones que dependan de esos datos.

### Áreas a revisar

Busca problemas reales de este proyecto, no una checklist genérica.

**Seguridad y privacidad**
- Que los permisos sean los mínimos necesarios y que el manifest generado no incluya nada extra.
- La Content Security Policy del manifest generado.
- Cómo se tratan los datos que llegan de la API: que nunca se rendericen como HTML y que se validen antes de usarlos.
- Que la política de privacidad coincida con lo que la extensión hace realmente. Revisa también si hay copias duplicadas y desactualizadas.
- Qué pasa si la API responde un error, un JSON inválido o una respuesta parcial.

**Compatibilidad con los usuarios actuales**
- Las claves de `storage` y su forma: si un cambio futuro podría borrar preferencias, y si hay versionado o migraciones.
- Cómo se versiona la extensión (`version` en `package.json`) y qué cambios exigirían publicar una versión nueva en la Web Store.

**Dependencias**
- Las vulnerabilidades, separando las que llegan al paquete publicado de las que solo afectan a desarrollo.
- Las dependencias sin uso o muy desactualizadas, indicando el riesgo de cada actualización mayor.
- Qué versión de Node se usa y si está fijada en `.nvmrc` o `engines`.

**Calidad de código y estructura**
- Código muerto, duplicación, tipos débiles (`any`, casts, `!`) y manejo de errores inconsistente.
- Patrones típicos de código generado por IA: abstracciones innecesarias, código defensivo redundante, archivos que nadie importa y comentarios que no coinciden con el código.
- Duplicación con el repo de la API: tipos, etiquetas y formateo. Revisa si la extensión comparte errores conocidos de la API o los resuelve bien.
- Los casos importantes sin tests, sobre todo el consumo de la API, los cálculos y las preferencias.
- El soporte de otros navegadores: si funciona o si conviene quitarlo.

**Rendimiento**
- El tamaño del paquete y del popup: fuentes, animaciones y estilos.
- El tiempo hasta mostrar datos al abrir el popup y el uso de la caché local.
- Cuántas llamadas a la API hace cada apertura del popup.

**Retención y primera experiencia (el problema principal)**

Investiga por qué ocurre el problema principal. Plantea hipótesis concretas, cada una con evidencia del código, de la ficha de la Web Store o de los datos de uso. Revisa al menos estos puntos:
- **Qué pasa justo después de instalar.** Chrome no fija el ícono de una extensión nueva en la barra: queda escondido en el menú de extensiones (el ícono de pieza de puzzle). ¿La extensión le dice al usuario cómo fijarla? ¿Abre una página de bienvenida con `runtime.onInstalled`, que no requiere permisos?
- **Qué ve el usuario la primera vez** que abre el popup: tiempo de carga, estados vacíos o de error, y si queda claro qué hace y qué puede configurar.
- **Si la extensión da motivos para volver.** Evalúa si el ícono podría mostrar un valor útil en el badge, indicando qué permisos o procesos en segundo plano requeriría.
- **Si la ficha de la Web Store promete algo distinto** de lo que entrega la extensión.
- **Cómo medir sin invadir la privacidad:** opciones como una URL de encuesta al desinstalar (`runtime.setUninstallURL`, sin permisos) o métricas anónimas. Cualquier forma de medición requiere decisión y actualizar la política de privacidad.

**UX/UI (con las skills instaladas)**

Haz una revisión completa de la interfaz del popup usando las skills de diseño disponibles en Claude Code, en modo solo crítica, sin aplicar cambios:
- `/ui-ux-pro-max`: jerarquía visual, legibilidad, espaciado, estados (carga, error, vacío y desactualizado), accesibilidad (contraste, foco y teclado) y microinteracciones.
- `/impeccable-design-polish` (o los comandos de Impeccable que tengas instalados): auditoría y crítica de detalle y pulido.
- `/frontend-design`: dirección visual y consistencia con la identidad del producto.

Antes de empezar, lista qué skills de diseño tienes disponibles. Si alguna de estas no está instalada, dímelo y sigue con las que haya.

Revisa el popup abriéndolo realmente: corre `npm run dev` y toma capturas con Playwright para evaluar lo que ve el usuario, no solo el código. Revisa también el tamaño del popup y los flujos principales.

**Tema alternativo**

Si la extensión solo tiene un tema, propón el que falta (claro u oscuro):
- Una paleta equivalente a los tokens actuales, con contraste accesible (WCAG AA) y la misma identidad.
- Cómo se elige el tema: seguir el tema del sistema (`prefers-color-scheme`), permitir cambiarlo a mano y guardar la preferencia en una clave nueva de `storage`.
- Cómo se implementa sobre los tokens de estilo actuales sin duplicar componentes.

Inclúyelo como issues dentro del plan, divididas en partes pequeñas.

**Mercado y contexto de los usuarios**

Investiga en la web el mercado de [TEMA_Y_PAÍS], con fuentes actuales y citándolas. Si está instalada, usa la skill `/market-research`. Revisa:
- **El contexto actual:** qué ha cambiado en los últimos meses y qué decisiones o anuncios relevantes vienen próximamente. Usa solo datos y fuentes; sin opiniones políticas.
- **Qué necesitan hoy los usuarios** en ese contexto. Identifica los grupos principales: ¿qué consultan, con qué frecuencia y qué decisiones toman con ello?
- **La competencia:** otras extensiones, apps y sitios que resuelven lo mismo. Qué ofrecen, qué dicen sus reseñas, qué les falta y en qué puede diferenciarse esta extensión.
- **Fechas y eventos clave** que generan picos de interés. ¿Podría la extensión avisar o destacar algo en esos momentos?

Conecta cada conclusión con una oportunidad concreta para la extensión. Esas oportunidades alimentan la lista de nuevas funcionalidades. Si alguna requiere datos que la API no entrega hoy, anótala también en la lista **para la API**.

**Nuevas funcionalidades**

Propón entre 5 y 10 funcionalidades nuevas, priorizadas por su impacto en la retención y apoyadas en el análisis de mercado. Para cada una indica:
- Qué problema del usuario resuelve.
- Cómo ayuda a que la gente vuelva a usar la extensión.
- Su tamaño (S/M/L).
- Qué permisos nuevos requeriría, si muestran advertencia y si requiere cambios en la API.

Algunas ideas para evaluar, no obligatorias: un valor en el badge del ícono, alertas configurables, un mini gráfico, copiar un valor con un clic, datos guardados del usuario y una página de bienvenida.

Estas funcionalidades **no entran al plan automáticamente**: van en una lista aparte para que yo elija cuáles se convierten en issues.

**Orden del repositorio y tooling**
- **CI.** Si no existe, propón GitHub Actions con lint, compile, test, build y zip. Si conviene, el zip puede quedar como artefacto descargable listo para subir a la Web Store.
- **Hooks de pre-commit.** Evalúa usar Husky y lint-staged.
- Qué falta para que el repo esté ordenado: plantilla de PR, Dependabot, `.nvmrc`, `engines`, un checklist de publicación, etc.
- Qué conviene agregar en `.claude/`: comandos, subagentes, hooks y permisos en `settings.json`. Propón solo lo que aporte valor real.

### Reglas para los hallazgos

- Cada hallazgo lleva **evidencia**: archivo y línea, salida de un comando o un caso reproducible. Si no lo pudiste verificar, no lo incluyas, o márcalo como "a confirmar".
- Clasifica cada hallazgo por severidad: crítica, alta, media o baja.
- Si algo parece un problema pero tiene una razón documentada, descártalo y anótalo en una lista de descartados.

⏸️ **Detente** y muéstrame:
- Un resumen de la auditoría.
- El **diagnóstico de retención**: tus hipótesis ordenadas por probabilidad, con su evidencia, y qué issues del plan atacan cada una.
- Los hallazgos de **UX/UI** más importantes, con las capturas que tomaste (indica la ruta de cada una).
- La propuesta de **tema alternativo**: la paleta y cómo se elige el tema.
- Un resumen del **análisis de mercado**: el contexto, las necesidades detectadas, la competencia y las oportunidades, con sus fuentes.
- La lista de **nuevas funcionalidades** propuestas, cada una con la oportunidad de mercado o la hipótesis de retención que la justifica, para que yo elija cuáles entran.
- El **plan de issues** en una tabla con estas columnas: orden, título, severidad, área, archivos afectados, tamaño (S/M/L), dependencias y si requiere publicar una versión nueva en la Web Store.
- Una propuesta de **milestones** para agrupar esas issues, sin que ninguna quede bloqueada por otra de un milestone posterior.
- La lista de **requiere decisión**.
- La lista **para la API**: lo que hay que arreglar en ese repo y no aquí.
- La lista de **descartados**.

---

## Fase 3: README, CLAUDE.md y AGENTS.md (antes del primer commit)

Escribe estos archivos para que el repo nazca ordenado. Deben describir el proyecto **tal como está hoy**, no como quedará después de las mejoras.

- **README.md**
  - Qué es la extensión y para quién es.
  - El link a la ficha en la Chrome Web Store. Si no aparece en el repo, pídemelo.
  - Un screenshot.
  - Las funcionalidades.
  - Qué API consume y de dónde vienen los datos.
  - El stack.
  - Cómo correrla localmente y cargarla sin empaquetar en Chrome.
  - Los scripts disponibles y cómo correr los tests.
  - **Cómo publicar una versión nueva** en la Chrome Web Store, paso a paso: subir la versión, generar el zip, subirlo y qué no poner en la ficha.
  - Sin badges falsos ni secciones de relleno.
  - Conserva lo que sigue siendo útil del README actual, condensado.
- **AGENTS.md**: las instrucciones para cualquier agente de IA, en un texto conciso y preciso.
  - Contexto y stack.
  - **La regla de no romper a los usuarios actuales**, en un lugar destacado: permisos, nombre, claves de `storage` y consumo de la API.
  - Los comandos de verificación.
  - Qué hacer siempre, qué preguntar antes y qué no hacer nunca. En "nunca" va escribir en la ficha de la Web Store listas de palabras clave o acrónimos.
  - Un mapa de carpetas.
  - El aviso de revisar la documentación de la versión instalada de WXT antes de cambiar el manifest o los entrypoints.
  - Debe coincidir exactamente con el código, sin inventar nada.
- **CLAUDE.md**: importa `@AGENTS.md` y agrega solo lo específico de Claude Code, si hay algo.

⏸️ **Detente** y muéstrame los tres archivos para que los apruebe.

---

## Fase 4: borrar el repo antiguo y crear el nuevo

1. ⏸️ **Pídeme confirmación explícita** antes de borrar el repo antiguo. Recuérdame que el respaldo está en `~/Backups/...`. Puedo borrarlo yo desde la web (Settings → Danger Zone → Delete this repository); en ese caso, espera mi aviso y verifica con `gh` que ya no existe. Si prefiero que lo borres tú, corre `gh repo delete [USUARIO]/[REPO] --yes`. Si `gh` no tiene permiso, pídeme que corra `gh auth refresh -h github.com -s delete_repo`.
2. **Inicializa Git:**
   - Corre `git init -b main`.
   - **Antes de cualquier `git add`**, agrega la línea `tutorial/` a `.git/info/exclude`, para mantenerla como una carpeta solo local.
   - Crea la carpeta `tutorial/` vacía.
   - Verifica con `git check-ignore -v tutorial/` que esté ignorada.
3. **Primer commit:** `git add -A`. Revisa con `git status` que no entre nada indebido: `.env*` con valores, `node_modules`, `.output`, `.wxt`, zips generados ni `tutorial/`. Después haz el commit con el mensaje `Initial commit`.
4. **Crea el repo nuevo:** `gh repo create [USUARIO]/[REPO] [FLAG_VISIBILIDAD] --source=. --remote=origin --push` y agrega una descripción de una línea.
5. **Configura el "About" y los ajustes:**
   - `gh repo edit` con:
     - `--homepage` apuntando a la ficha de la Chrome Web Store.
     - Una descripción clara.
     - Entre 8 y 12 topics relevantes, por ejemplo `chrome-extension`, `wxt`, `manifest-v3`, el resto del stack y el tema de la extensión.
     - `--enable-wiki=false`.
     - `--enable-projects=false`.
     - `--delete-branch-on-merge`.
     - Solo squash merge activado.
   - Intenta crear con `gh api` un ruleset para `main` que exija PR para cambiarla (sin aprobaciones obligatorias, porque trabajo solo) y bloquee el force push y el borrado de la rama. **Todavía no exijas checks de CI, porque aún no existe el CI**; eso lo agrega la issue del CI.
   - En repos privados, los rulesets pueden requerir un plan pago de GitHub. Si la API lo rechaza por el plan, no insistas: anótalo en el resumen y ajusta las issues que dependían de eso.
6. ⏸️ **Detente** y dime lo que debo hacer a mano:
   - **Linear:** dar acceso al repo nuevo a la app de Linear en GitHub (GitHub → Settings → Applications → Linear → Configure) y confirmar que la integración de GitHub en Linear lo muestra, para que las ramas y las PRs se vinculen solas.
   - **Chrome Web Store:** borrar el repo no afecta la ficha ni a los usuarios. Confirma que la URL de soporte o de la página de inicio de la ficha no apuntaba al repo antiguo. Si apuntaba, dime qué cambiar en el Developer Dashboard.

---

## Fase 5: proyecto en Linear, milestones e issues

1. Busca el proyecto antiguo en Linear. Si existe y no está archivado, **archívalo**; si la herramienta no lo permite, avísame.
2. Crea un **proyecto nuevo "[NOMBRE_EXTENSIÓN]"** en el equipo [EQUIPO_LINEAR], con una descripción breve, el link al repo nuevo y la regla de no romper a los usuarios actuales.
3. Usa las labels que ya existan en el equipo y crea las que falten: `auditoría`, `seguridad`, `dependencias`, `calidad`, `rendimiento`, `tooling`, `repo`, `documentación`, `ux`, `retención` y `funcionalidad`, y `web-store` si te sirve para las issues que requieren publicar. Las nuevas funcionalidades llevan `funcionalidad` en vez de `auditoría`.
4. Crea los **milestones** aprobados en la fase 2, sin fecha objetivo y con una descripción de una línea cada uno.
5. Crea **una issue por cada cambio aprobado** en la fase 2, incluidas las nuevas funcionalidades que yo haya elegido, **en el orden exacto del plan**, para que sus identificadores queden en orden de ejecución. Cada una equivale a una rama y una PR que se pueda revisar en unos 15 minutos, con un diff idealmente menor a 300 líneas; si es más grande, divídela.
   - Estado: la primera issue en Todo y el resto en Backlog.
   - Asígnamelas todas a mí.
   - Estimates en puntos: S=1, M=2, L=3. El tutorial va como L.
   - Prioridad según la severidad: crítica → Urgent, alta → High, media → Medium, baja → Low. El tutorial queda sin prioridad.
   - Asigna cada issue a su milestone.

### Formato obligatorio de cada issue

Cada issue la va a resolver un agente a partir de su identificador. Por eso cada una tiene que entenderse sola, sin contexto extra.

**Título:** corto, en imperativo y sin número del plan.

**Descripción** con estas secciones, en este orden:

1. **Explicación simple.** Tres a cinco líneas para alguien que **no sabe programar**. Explican qué problema hay, por qué importa y qué ganan la extensión o sus usuarios cuando se resuelve. Sin jerga técnica; si un término es inevitable, se explica con una analogía cotidiana.
2. **Contexto técnico.** El problema exacto y por qué ocurre.
3. **Evidencia.** Archivos y líneas, o la salida de comandos.
4. **Solución propuesta.** Pasos concretos y numerados, con los archivos a crear o modificar. Sin escribir el código completo.
5. **Fuera de alcance.** Lo que esta issue NO debe tocar.
6. **Criterios de aceptación.** Una lista verificable, que siempre incluye:
   - Pasan `npm run lint`, `npm run compile`, `npm test` y `npm run build`.
   - Los tests de protección (ver "Orden") pasan **sin haber sido modificados**, excepto en la issue que los crea.
   - Si la issue cambia lo que describen README.md o AGENTS.md, ambos quedan actualizados.
7. **Cómo verificar.** Los comandos o pasos manuales, incluido cargar la extensión sin empaquetar en Chrome cuando aplique.
8. **Impacto en los usuarios actuales.** Permisos, `storage` y API: "Ninguno", o una explicación.
9. **¿Requiere publicar una versión nueva en la Web Store?** "Sí" o "No", con el motivo.
10. **Dependencias.** Qué issues deben estar terminadas antes.

Además, cada issue lleva:
- La label `auditoría` y la label de su área.
- Relaciones "blocked by" según sus dependencias.

### Orden

1. **Primera issue, obligatoria: CI y tests de protección.**
   - GitHub Actions con lint, compile, test y build en cada PR y en `main`.
   - Tests que fallen si cambian los `permissions`, los `host_permissions` o el `name` del manifest generado, o las claves de `storage`.
   - Tests que verifiquen que la extensión sigue entendiendo el contrato de la API, con fixtures iguales a sus respuestas reales.
   - Al final, si el plan de GitHub lo permite, agregar al ruleset de `main` los checks del CI como obligatorios.
   - Todas las demás issues quedan bloqueadas por esta.
2. Seguridad y privacidad, de mayor a menor severidad.
3. **Retención y primera experiencia:** lo que ataque las hipótesis más probables del diagnóstico.
4. **UX/UI y tema alternativo.**
5. Tests de partes críticas, orden del repo y tooling de agentes.
6. Rendimiento.
7. Calidad de código y documentación.
8. Nuevas funcionalidades elegidas, ordenadas por su impacto en la retención.
9. **Última issue: tutorial local para replicar la extensión** (ver abajo).

### La issue del tutorial (especial)

Título sugerido: "Escribir el tutorial local para replicar la extensión desde cero". Queda bloqueada por todas las demás, porque documenta el estado final del proyecto. Su descripción debe decir explícitamente lo siguiente:

- **Esta issue NO lleva rama, commit ni PR.** Todo se escribe en la carpeta `tutorial/` de la raíz del proyecto, que está excluida en `.git/info/exclude` y **nunca debe entrar a Git**.
  - Antes de empezar y al terminar, verificar con `git status` y `git check-ignore -v tutorial/` que la carpeta sigue ignorada.
  - No mover la exclusión a `.gitignore`.
  - Al terminar, la issue se cierra a mano.
- El objetivo es que yo pueda **replicar la extensión desde cero**, como un curso paso a paso, en varios archivos Markdown numerados (`01-...md`, `02-...md`, ...). Debe cubrir:
  - Los requisitos previos.
  - Qué es una extensión de Chrome con Manifest V3 y qué hace WXT.
  - Cómo crear el proyecto.
  - El manifest y los permisos, y por qué cada permiso extra afecta a los usuarios.
  - El consumo de la API.
  - El almacenamiento local de preferencias y la caché.
  - Los componentes, los temas y las animaciones.
  - La lógica principal de la extensión.
  - Los tests.
  - El CI.
  - Cómo empaquetar y publicar en la Chrome Web Store, y cómo evitar rechazos.
  - El flujo de trabajo con Linear, ramas y PRs, y el setup de Claude Code (CLAUDE.md, AGENTS.md y `.claude/`).
  - En cada paso, el **porqué** de cada decisión de diseño.
- Estilo pedagógico:
  - Explicar cada concepto nuevo en lenguaje simple antes de usarlo.
  - Explicar cada comando por separado (qué hace y para qué sirve aquí) antes de mostrarlos combinados.
  - Mostrar siempre un ejemplo concreto en un bloque de código, referenciado desde el texto, como en un libro de programación.

---

## Cierre

⏸️ Antes de crear las issues, muéstrame el borrador completo de una de ellas para validar el formato. Con mi aprobación, crea el resto. Al terminar, muéstrame:

- El link al repo nuevo y al proyecto de Linear.
- La lista de issues creadas, en orden de ejecución, con su identificador, título, milestone, prioridad, estimate, bloqueos y si requieren publicar en la Web Store.
- Qué issues atacan el problema de retención y cómo sabremos si funcionaron.
- La lista **para la API**, para que yo decida si la llevo a ese proyecto.
- Las acciones manuales pendientes: Linear, la Chrome Web Store y la rotación de secretos, si encontraste alguno.
