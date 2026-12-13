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

**Modelo:** DeepSeek V4.1 Flash Free
**Herramienta:** OpenCode

```
me gustaria agregar una regla de proceso que verifique la version de node >=22 y python 3.13 al ejecutar un make check. Donde deberia agregar la regla?
```

**Qué salió:** me dijo dónde ponerla (`Makefile` → `check:`), pero no la implementó.

---

## Prompt 2

**Modelo:** DeepSeek V4.1 Flash Free
**Herramienta:** OpenCode

```
agregemos la siguiente regla en el archivo de Agents.md, que revise si existe el archivo .nvmrc y si no existe lo cree con la version de node 22
```

**Qué salió:** creé `AGENTS.md` en `blog-api` con la regla del `.nvmrc`.

---

## Prompt 3

**Modelo:** DeepSeek V4.1 Flash Free
**Herramienta:** OpenCode

```
solo creame una regla y que sea en este proyecto de blog-api
```

**Qué salió:** dejé una sola regla, en `blog-api`, sin tocar los otros repos.

---

## Prompt 4

**Modelo:** DeepSeek V4.1 Flash Free
**Herramienta:** OpenCode

```
(desde blog-ai) por favor intenta correr node ace test del repo blog-api
```

**Qué salió:** la regla no se aplicó porque el `AGENTS.md` vive en `blog-api`: no se creó `.nvmrc` ni se cambió de versión, y `node ace test` falló por el Node por defecto; el agente detectó el error al ejecutar.
