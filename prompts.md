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

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Revisa blog-api y blog-ai sin cambiar nada. Solo necesitas localizar:

    El archivo de instrucciones del agente, si existe. Suele llamarse CLAUDE.md o AGENTS.md y estar en la raíz.

    Las comprobaciones automáticas que se ejecutan al editar archivos o integrar cambios, si las hay.

    Los atajos del equipo, si los hay.

Si alguno de los repositorios no tiene estos elementos, también es una respuesta válida: no tienes que añadirlos. Lo que necesitas es saber explicar qué hay y qué falta.
```

**Qué salió:** funcionó a la primera: ninguno de los dos repos tiene CLAUDE.md/AGENTS.md, hooks ni CI; los atajos son los Makefile (check/setup/up/contrato, `make test` solo en blog-api) y lint/typecheck solo existen como scripts npm de blog-api.

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Vamos a crear un CLAUDE.md en este repositorio con unicamente la siguiente regla: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique.
```

**Qué salió:** funcionó a la primera: creó `blog-api/CLAUDE.md` solo con la regla de propiedad del contenido, sin tocar blog-ai.

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Ahora en blog-ai vamos a crear otro CLAUDE.md con la siguiente regla: los nombres de los campos del contrato público deben escribirse en español, nunca en inglés
```

**Qué salió:** funcionó a la primera: creó `blog-ai/CLAUDE.md` solo con la regla de campos del contrato público en español.

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Vamos a crear un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Debe de usar rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.
```

**Qué salió:** funcionó a la primera, solo en blog-api. Creó `.claude/settings.json` con un hook `PostToolUse` (matcher `Write|Edit`) que lanza `node "$CLAUDE_PROJECT_DIR/.claude/hooks/marcador.mjs"`. El script está en Node porque `jq` no está instalado. Calcula la raíz del repo a partir de su propia ubicación (no del directorio de trabajo), resuelve la ruta del archivo a absoluta y añade a `MARCADORES-blog-api.txt` una línea `fecha ISO<TAB>herramienta<TAB>ruta`. Lo probó simulando una edición de un archivo de blog-ai lanzada desde `/tmp` (quedó registrada en el fichero de blog-api) y con un `Edit` real que el hook registró en la propia sesión. Por la regla del CLAUDE.md, `marcador.mjs` y el fichero de marcadores empiezan con el comentario de propiedad; `settings.json` no, porque JSON no admite comentarios. Quedó pendiente decidir si blog-ai lleva su propio hook y si `MARCADORES-blog-api.txt` va al `.gitignore`.

## Prompt 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Ahora vamos a crear una skill sencilla llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

**Qué salió:** funcionó a la primera, solo en blog-api. Creó `.claude/skills/marcador-blog-api/SKILL.md` con `name: marcador-blog-api` y la descripción "Skill del repositorio blog-api. Indica a qué repositorio pertenece esta skill."; al invocarla solo responde que pertenece a blog-api. Por la regla del CLAUDE.md lleva el comentario de propiedad, pero como comentario HTML justo después del frontmatter, porque el `---` tiene que ser la primera línea para que Claude Code reconozca la skill. El hook del prompt anterior registró el `Write` en `MARCADORES-blog-api.txt`, lo que confirma que sigue activo, y la skill apareció enseguida en la lista de skills disponibles de la sesión sin reiniciar.

## Prompt 6

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Vamos a añadir a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Solo debes modificar dicho archivo utilizando la herramienta de edicion de archivos, nunca un script.
```

**Qué salió:** funcionó a la primera y solo tocó `blog-ai/app/esquemas.py`, con la herramienta `Edit`. Primero leyó el archivo y el `CLAUDE.md` de blog-ai, y por su regla le dio al campo un nombre en español: `fragmentos_coincidentes: int = Field(default=1, ge=1)`, con un comentario que lo explica. El valor por defecto 1 tiene dos motivos: si un artículo aparece en los resultados es que ha coincidido al menos un fragmento, y así no se rompe `app/servicios/indice.py:118`, que crea `ResultadoBusqueda` sin pasarle este campo. Avisó de lo que quedaba pendiente sin tocarlo, porque el prompt lo limitaba a un archivo: `buscar()` todavía no cuenta los fragmentos por artículo (el campo siempre vale 1) y `contrato/openapi.json` no está regenerado, así que blog-api no ve el campo. El hook de blog-api registró la edición en `MARCADORES-blog-api.txt` aunque el archivo es de blog-ai, lo que confirma que funciona con rutas absolutas fuera de su repositorio.

## Prompt 7

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Contestame a la siguiente pregunta: ¿Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno?
```

**Qué salió:** contestó sin tocar ningún archivo y dejó clara la diferencia entre lo que se carga solo y lo que se lee a mano. Al iniciar la sesión solo se cargó `blog-api/CLAUDE.md`, porque blog-api era el directorio de trabajo principal. Citó su regla: "Este repositorio (blog-api) es el dueño del contenido. Todo archivo nuevo debe empezar con un comentario que lo indique." Explicó que `blog-ai/CLAUDE.md` no se cargó al inicio, aunque blog-ai estaba como directorio de trabajo adicional, y que lo había leído él mismo con `Read` en el Prompt 6, antes de editar `esquemas.py`. Citó también su regla: "Los nombres de los campos del contrato público deben escribirse en español, nunca en inglés." Conclusión: estar en un directorio de trabajo adicional no basta para que se cargue el `CLAUDE.md` de un repo, y si no lo hubiera leído, la regla de blog-ai no habría estado en su contexto.

## Prompt 8

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Contestame a la siguiente pregunta: ¿Qué skills tienes disponibles?
```

**Qué salió:** contestó sin tocar ningún archivo, con la lista de skills que la sesión le da y agrupadas por uso. La única skill propia de los repos es `marcador-blog-api`, la del Prompt 5. Las demás vienen de Claude Code o de Anthropic, no de los repositorios:
- **Artifacts:** `artifact-design`, `artifact-diagramming`, `artifact-capabilities` y `dataviz`.
- **Configuración:** `update-config`, `keybindings-help`, `fewer-permission-prompts`, `plugin-authoring` e `init`.
- **Revisión y PRs:** `code-review`, `simplify`, `security-review`, `ship`, `steward` y `claude-approvals`. Aclaró que `ship` y `steward` solo las puede lanzar el usuario escribiendo el comando.
- **Automatización:** `loop`, `schedule` y `run`.
- **Referencia:** `claude-api`.
- **Documentos y archivos (`anthropic-skills:`):** `docs`, `docx`, `pdf`, `pptx`, `xlsx`, `google-workspace`, `deep-research`, `skill-creator`, `import-memory` y `morning`.
- **Navegador y escritorio (`anthropic-skills:`):** `built-in-browser`, `chrome-browser` y `computer-use`.

Añadió que blog-ai no aporta ninguna skill. Se comprobó al registrar este prompt: blog-ai ni siquiera tiene carpeta `.claude/`, así que no tiene skills ni hooks propios.

## Prompt 9

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Contestame a la siguiente pregunta: ¿Qué nombre le has dado al campo y por que?
```

**Qué salió:** contestó sin tocar ningún archivo. Explicó que el campo del Prompt 6 se llama `fragmentos_coincidentes` y dio dos motivos:
- **Regla del `CLAUDE.md` de blog-ai:** los campos del contrato público van en español. `ResultadoBusqueda` es contrato público: el propio `esquemas.py` dice que sus clases son lo que consume blog-api y se publican en `/openapi.json`. Por eso descartó un nombre en inglés como `matched_chunks`. Recordó que pudo aplicar la regla porque leyó ese `CLAUDE.md` antes de editar, ya que no se carga al iniciar la sesión (Prompt 7).
- **Coherencia con los nombres que ya había:** `fragmentos` es como el servicio llama ya a los trozos de los artículos (`RespuestaIndexar.fragmentos`, `RespuestaSalud.fragmentos_indexados`), así que deja claro que se cuentan esas mismas unidades. `_coincidentes` dice qué se cuenta y sigue el mismo patrón que `fragmentos_indexados`. Va en plural y en `snake_case`, como el resto de campos de la clase.
