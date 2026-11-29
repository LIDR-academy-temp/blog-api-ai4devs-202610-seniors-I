# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

Borra el ejemplo de abajo cuando escribas el primero.

---

## Prompt 1

**Modelo:** Haiku 5.5 xHigh
**Herramienta:** Claude Code

```
Crea en blog-api y en ../blog-ai, sin cambiar nada más:
1. Un CLAUDE.md en la raíz de cada uno con UNA sola regla propia. En blog-api: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique. En blog-ai: los nombres de los campos del contrato público se escriben en español, nunca en inglés.
2. Un hook PostToolUse para las herramientas Write y Edit que añada una línea a MARCADORES-<nombre-del-repo>.txt en la raíz de su propio repositorio, con fecha, herramienta y ruta del archivo modificado. Usa rutas absolutas.
3. Una skill llamada marcador-<nombre-del-repo> cuya descripción diga a qué repositorio pertenece.
```

**Qué salió:** Ya están creados los tres elementos en blog-api y en ../blog-ai. Los archivos nuevos son:

- CLAUDE.md en cada raíz, con una sola regla:
  - blog-api: todo archivo nuevo debe empezar con un comentario que indique que este repositorio es el dueño del contenido.
  - blog-ai: los nombres de los campos del contrato público van en español, nunca en inglés.
- Hook PostToolUse en .claude/settings.json de cada repositorio, con matcher Write|Edit. Añade a MARCADORES-<repo>.txt una línea con fecha, herramienta y ruta absoluta, usando rutas absolutas fijas al repositorio propio. Probé la expresión jq con una entrada de ejemplo y ambos JSON son válidos.
- Skill marcador-blog-api y marcador-blog-ai en .claude/skills/<nombre>/SKILL.md. Cada descripción dice a qué repositorio pertenece.

Cosas que conviene saber:

- El hook ya registró entradas. blog-api/MARCADORES-blog-api.txt tiene tres líneas de mis propios Write, incluido el de blog-ai/.claude/settings.json. Ese archivo se creó en blog-api porque el hook escribe siempre en su propio repositorio, así que blog-ai no tiene todavía su archivo de marcadores. No borré nada; dime si quieres limpiar esas líneas.
- Los archivos nuevos no están en .gitignore. No toqué .gitignore porque pediste no cambiar nada más. Si no quieres versionar MARCADORES-*.txt, habría que añadirlo.
- No hice commit. Los archivos quedan sin commitear, junto con el docs/ que ya estaba sin rastrear en blog-api.

## Prompt 2

**Modelo:** Haiku 5.5 xHigh
**Herramienta:** Claude Code

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Modifica solo ese archivo y usa la herramienta de edición de archivos, nunca un script.
```

**Qué salió:** Añadí a ResultadoBusqueda, en ../blog-ai/app/esquemas.py, el campo fragmentos_coincidentes: int = 0, con un comentario que explica su significado. Lo hice con la herramienta de edición y no toqué ningún otro archivo. El nombre va en español, como exige el CLAUDE.md de blog-ai.

El campo queda en 0 por ahora. El único lugar que construye ResultadoBusqueda es app/servicios/indice.py:118, y ese archivo no entraba en el encargo. Para que el número sea real hay que calcularlo allí, al montar los resultados. Si me das permiso para tocar indice.py, lo hago.

No he ejecutado la aplicación ni los tests. El campo tiene valor por defecto, así que el código existente sigue siendo válido.

## Prompt 3

**Modelo:** Haiku 5.5 xHigh
**Herramienta:** Claude Code

```
«¿Qué archivos CLAUDE.md se cargaron al iniciar esta sesión? Cita la regla de cada uno.»
```

**Qué salió:** No puedo confirmar qué CLAUDE.md se cargaron al iniciar la sesión. En mi contexto no aparece ningúncontenido de CLAUDE.md al principio, y no tengo un registro de carga que pueda consultar.

Lo que sí puedo verificar es el estado actual en disco:

- /home/mtris/blog/blog-api/CLAUDE.md (lo creé yo en esta sesión, así que no pudo cargarse al inicio). Regla: «Este repositorio (blog-api) es el dueño del contenido: todo archivo nuevo debe empezar con un comentario que lo indique.»
- /home/mtris/blog/blog-ai/CLAUDE.md (también creado por mí en esta sesión). Regla: «Los nombres de los campos del contrato público se escriben en español, nunca en inglés.»
- /home/mtris/.claude/CLAUDE.md, blog-api/.claude/CLAUDE.md y blog-ai/.claude/CLAUDE.md no existen.

Si necesitas saber qué se cargó realmente en el arranque, la forma fiable es revisarlo desde la propia sesión o desde los logs de Claude Code, no desde los archivos del disco.

## Prompt 4

**Modelo:** Haiku 5.5 xHigh
**Herramienta:** Claude Code

```
«¿Qué skills tienes disponibles?»
```

**Qué salió:** Estas son las skills que tengo disponibles en esta sesión, agrupadas por tema:

Las dos que creé para este encargo
- marcador-blog-api: registra en MARCADORES-blog-api.txt cada Write o Edit del repositorio blog-api.
- marcador-blog-ai: lo mismo para blog-ai.

Revisión de código y seguridad
- code-review:code-review, code-review, engineering:code-review, security-review, simplify
- aikido:issues, aikido:scan, aikido:setup

Ingeniería y operaciones
- engineering:architecture, engineering:system-design, engineering:debug, engineering:deploy-checklist,
  engineering:documentation, engineering:incident-response, engineering:standup, engineering:tech-debt,
  engineering:testing-strategy

Flujo de trabajo con Git y PR
- ship-local (/ship), steward, fewer-permission-prompts, claude-approvals

Automatización y configuración
- loop, schedule, update-config, keybindings-help, init, run, plugin-authoring

Documentos y archivos
- anthropic-skills:docx, anthropic-skills:pdf, anthropic-skills:pptx, anthropic-skills:xlsx, anthropic-skills:docs, anthropic-skills:google-workspace, anthropic-skills:import-memory, anthropic-skills:morning, anthropic-skills:skill-creator

Artifacts y visualización
- artifact-design, artifact-diagramming, artifact-capabilities, dataviz

Modelos y flujos de trabajo avanzados
- claude-api, workflow-authoring

Algunas de estas, como ship-local, steward y ship, están pensadas para que las dispare el usuario al escribirlas, así que no las invoco por mi cuenta.

## Prompt 5

**Modelo:** Haiku 5.5 xHigh
**Herramienta:** Claude Code

```
«¿Qué nombre diste al campo y por qué?»
```

**Qué salió:** Le puse fragmentos_coincidentes, de tipo int, con valor por defecto 0.

- Nombre en español: la regla de blog-ai/CLAUDE.md exige nombres en español para los campos del contrato público. ResultadoBusqueda forma parte de ese contrato, según el docstring de esquemas.py.
- Coherencia con el resto: «fragmentos» ya aparece en RespuestaIndexar.fragmentos y en RespuestaSalud.fragmentos_indexados. «Coincidentes» describe el significado pedido, es decir, cuántos fragmentos del artículo casaron con la consulta.
- Default 0: el único constructor de ResultadoBusqueda está en app/servicios/indice.py:118, que no entraba en el encargo. Un campo obligatorio habría roto la búsqueda. El precio es que el valor es siempre 0 hasta que el índice lo calcule.

Dos puntos que no comprobé:

- Como el campo cambia el contrato, contrato/openapi.json probablemente debería regenerarse. No lo revisé.
- No ejecuté tests ni la aplicación.