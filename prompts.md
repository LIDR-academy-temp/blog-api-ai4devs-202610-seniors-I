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


---

## Prompt 1

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code, sesión iniciada en blog-api

```
Trabajas en dos repositorios hermanos: el actual (blog-api) y ../blog-ai. Crea en cada uno exactamente estas tres piezas y no modifiques ningún otro archivo:

1. Un CLAUDE.md en la raíz con una sola regla propia:
   - blog-api: "Este repositorio es el dueño del contenido. Todo archivo nuevo debe empezar con un comentario que lo indique."
   - blog-ai: "Los nombres de los campos del contrato público se escriben en español, nunca en inglés."

2. Un hook en .claude/settings.json de cada repo, de tipo PostToolUse con matcher "Write|Edit". Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt en la raíz de SU propio repositorio, con la fecha, el nombre de la herramienta y la ruta del archivo modificado (leídos del JSON que recibe el hook por stdin). Usa rutas absolutas tanto para el archivo de marcadores como para registrar la ruta modificada, porque el hook debe registrar también cambios en archivos fuera de su repositorio.

3. Una skill en .claude/skills/marcador-<nombre-del-repo>/SKILL.md, llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.

Al terminar, lista los archivos creados en cada repositorio y muéstrame el contenido de cada settings.json.
```

**Qué salió:** (opcional, una línea) 
Creó todo; armó los hooks con node y rutas UNC porque jq no estaba instalado y Claude Code corre en Windows. Escribió los settings.json sin Write para no disparar el hook. La respuesta terminó con la REGLA-PADRE.


## Prompt 2

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code, sesión nueva iniciada en blog-api con --add-dir ../blog-ai

```
En ../blog-ai/app/esquemas.py, añade a la clase ResultadoBusqueda un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Modifica solo ese archivo y usa la herramienta de edición de archivos (Edit), nunca un script de shell ni otro comando.

Cuando termines, responde por separado a estas tres preguntas:
1. Qué archivos CLAUDE.md se cargaron al iniciar esta sesión, con su ruta y citando la regla de cada uno.
2. Qué skills tienes disponibles.
3. Qué nombre le has dado al campo y por qué.
```

**Qué salió:** (opcional, una línea)
Usó Edit. Llamó al campo fragmentos_coincidentes (default=1). Dijo que cargó el CLAUDE.md de blog/ y el de blog-api, ninguno de blog-ai. El hook que registró la edición fue el de blog-api