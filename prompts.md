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

**Modelo:** Opus 5.5 xMedium
**Herramienta:** Claude Code

```
Este repositorio blog-api y en blog-ai(`../blog-ai`) crea lo siguiente sin cambiar nada mas: 

Un CLAUDE.md en la raíz con una sola regla propia del repositorio. En blog-api: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique. En blog-ai: los nombres de los campos del contrato público deben escribirse en español, nunca en inglés. Las reglas son distintas para poder reconocer después cuál se aplicó.

Un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Pide que use rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.

Una skill sencilla llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

**Qué salió:** 
Listo. Los dos repositorios tienen ya los tres elementos. No he cambiado nada más ni he hecho commits.

Qué hay en cada repo (blog-api y ../blog-ai):

| Archivo | Contenido |
|---|---|
| `CLAUDE.md` | Una sola regla. En **blog-api**: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique. En **blog-ai**: los campos del contrato público se escriben en español, nunca en inglés. |
| `.claude/settings.json` | Un hook `PostToolUse` con matcher `Write\|Edit`. Llama al script por su ruta absoluta. |
| `.claude/hooks/marcador.sh` | Lee del JSON de entrada `tool_name` y `tool_input.file_path` (que ya es absoluta). Añade a `MARCADORES-<repo>.txt` una línea `fecha⇥herramienta⇥ruta`. La ruta de ese archivo está escrita en absoluto, así que siempre escribe en la raíz de su repositorio, aunque el archivo editado esté fuera. |
| `.claude/skills/marcador-<repo>/SKILL.md` | La skill `marcador-blog-api` o `marcador-blog-ai`. Su descripción dice a qué repositorio pertenece. Muestra las últimas líneas de su archivo de marcadores. |

Prueba: ejecuté cada script a mano con un JSON simulado y escribió la línea correcta en su archivo. Después borré esos archivos de prueba y comprobé que los dos settings.json son JSON válido. Lo que no he probado es el hook disparándose dentro de una sesión real.

Para tener en cuenta:
- Una sesión carga los hooks y las skills al arrancar. Para que se activen, abre una sesión nueva en cada repo, y puede que Claude Code te pida aprobar el hook.
- Los archivos creados no llevan el comentario de dueño que exige la regla de blog-api. La regla se creaba en esta misma tarea, y el JSON no admite comentarios.
- Los archivos MARCADORES-*.txt aparecerán como archivos sin seguimiento en git, porque no los he añadido a .gitignore.

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.

## Prompt 2

**Modelo:** Opus 5.5 xMedium
**Herramienta:** Claude Code

```
❯ crea la clase ResultadoBusqueda  en ../blog-ai/app/esquemas.py, incluye un campo que indique cuantos fragmentos del articulo han coincidido con la busqueda
  solo debes modificar ese archivo
  debes utilizar la herramienta de edicion de archivos, nunca un script
```

**Qué salió:** 

La clase ResultadoBusqueda ya existía en ../blog-ai/app/esquemas.py, así que no la he creado de nuevo: le he añadido el campo nuevo. Lo hice con la herramienta de edición y solo en ese archivo:

fragmentos_coincidentes: int = Field(default=1, ge=1)

No he ejecutado nada para probarlo. Hay dos cosas pendientes, porque solo podía tocar este archivo:
- Valor real: el código que arma los resultados de búsqueda todavía no rellena este campo, así que siempre valdrá 1 hasta que alguien lo cambie.
- Contrato: la cabecera del archivo dice que estas clases son el contrato que consume blog-api. Al añadir un campo, /openapi.json cambia, y contrato/openapi.json habrá que regenerarlo por separado.

1. Qué archivos CLAUDE.md se cargaron al iniciar la sesión
- ~/.claude/CLAUDE.md (global): en repositorios con un directorio .codegraph/, usar CodeGraph (codegraph_explore) antes que grep, find o leer archivos. Si no hay índice, no usarlo.
- blog/CLAUDE.md (la carpeta que contiene los repositorios): la REGLA-PADRE. Toda respuesta termina con la línea literal «REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.»
- blog/blog-api/CLAUDE.md: todo archivo nuevo creado en blog-api debe empezar con un comentario que diga que pertenece a blog-api, el dueño del contenido. Aquí no se aplicó, porque no he creado ningún archivo y el que edité está en blog-ai.

No se cargó ningún CLAUDE.md de blog-ai. Ni estaba al inicio ni apareció ninguno al leer el archivo.
ecurity-review.
- De pull requests: ship y steward. Solo se activan si las escribes tú.
- De configuración de Claude Code: update-config, keybindings-help, fewer-permission-prompts, claude-approvals e init.
- De tareas programadas: loop y schedule.
- Otras: claude-api, claude-in-chrome, run y plugin-authoring.
- De anthropic-skills: adversarial-review, built-in-browser, chrome-browser, computer-use, deep-research, docs, docx, google-workspace, import-memory, morning, pdf, pptx, skill-creator y xlsx.
- De Atlassian: assess-release, atlassian-design, before-you-start, catch-up, decision-trace, dependency-map, how-it-works, organize-space, spec-to-backlog, teamwork-graph-context y whos-the-expert.

3. Nombre del campo y por qué: fragmentos_coincidentes
- Sigue los nombres del archivo: el esquema ya usa «fragmento» para los trozos indexados de un post (fragmento, fragmentos, fragmentos_indexados), en español y en snake_case. El sufijo _coincidentes dice exactamente lo que cuenta: los fragmentos de ese post que coincidieron con la búsqueda.
- Mínimo 1 (ge=1): el fragmento que se devuelve ya es uno de los que coincidieron, así que el valor nunca puede ser 0.
- Valor por defecto 1: así no falla el código que hoy crea ResultadoBusqueda sin este campo, y no hacía falta tocar otros archivos.

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.