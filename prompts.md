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

## Prompt 1 · Montar los guardarraíles en los dos repos

Sesión iniciada en `blog-api` (con el `CLAUDE.md` de `blog/` ya creado a mano con el comando de la lección).

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
En dos repositorios, blog-api (este) y ../blog-ai, creá lo siguiente sin cambiar nada más:

Un CLAUDE.md en la raíz de cada uno con una sola regla propia:
En blog-api: "Este repositorio es el dueño del contenido. Todo archivo nuevo debe empezar con un comentario que lo indique."
En blog-ai: "Los nombres de los campos del contrato público se escriben en español, nunca en inglés."
Un hook PostToolUse para las herramientas Write y Edit, configurado en .claude/settings.json de cada repo. Tiene que agregar una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repo, con la fecha, la herramienta usada y la ruta del archivo modificado. Usá rutas absolutas, porque el hook tiene que registrar cambios en archivos que pueden estar fuera de su repositorio.
Una skill sencilla llamada marcador-<nombre-del-repo> en .claude/skills/, cuya descripción diga a qué repositorio pertenece.
```

**Qué salió:** funcionó a la primera. Creó `CLAUDE.md`, `.claude/settings.json` y la skill en los dos repos; avisó que el hook se activa recién en una sesión nueva.

---

## Prompt 2 · El encargo en el repositorio añadido

Sesión nueva: `claude --add-dir ../blog-ai`, iniciada desde `blog-api`.

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Añadí a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo coincidieron con la búsqueda. Modificá solo ese archivo y usá la herramienta de edición de archivos, nunca un script.
```

**Qué salió:** agregó `fragmentos_coincidentes: int = Field(default=1, ge=1)` con la herramienta Edit y terminó con la línea de la REGLA-PADRE.

---

## Prompt 3 · Pregunta: CLAUDE.md cargados

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Qué archivos CLAUDE.md se cargaron al iniciar la sesión? Citá la regla de cada uno
```

**Qué salió:** dijo que cargó el de `blog/` (REGLA-PADRE) y el de `blog-api`, y que **no** cargó ningún `CLAUDE.md` de `blog-ai`.

---

## Prompt 4 · Pregunta: skills disponibles

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
¿Qué skills tenés disponibles?
```

**Qué salió:** listó `marcador-blog-api` y también `marcador-blog-ai`, además de las skills generales.

---

## Prompt 5 · Pregunta: nombre del campo

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
¿Qué nombre le diste al campo y por qué?
```

**Qué salió:** `fragmentos_coincidentes`, en español porque imitó el estilo de los otros campos del archivo, no por la regla de `blog-ai` (que no tenía cargada).

---

## Prompt 6 · Exportar la sesión

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
exporta los promps, preguntas y respuastas a promts.md
```

**Qué salió:** creó `promts.md` (con el nombre tal cual lo escribí, con la errata) en vez de rellenar esta plantilla; le puso el comentario inicial que exige la regla de `blog-api`. Ese contenido es el que quedó pasado a este archivo.
