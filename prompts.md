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

**Modelo:** Composer
**Herramienta:** Cursor Agent

```
Cea una carpeta docs y dame la arquitectura de los proyectos adicionalmente dame el stack tecnologico.
```

**Qué salió:** creó `docs/` en la carpeta padre con arquitectura y stack.

---

## Prompt 2

**Modelo:** Composer
**Herramienta:** Cursor Agent (Ask)

```
Para que se usa el RAG
```

**Qué salió:** explicación del flujo RAG del blog.

---

## Prompt 3

**Modelo:** Composer
**Herramienta:** Cursor Plan

```
Vamos a escribir una regla de proceso que se cumpla en los repositorios blog-api y blog-ai "Toda funcion y clase nueva de be documentar el autor, fecha de creación, ultima fecha de modificacion autor de la modificacion su  pre y su post condicion", la forma de comprobarla es abrir el archivo y revisar si se añanden los campos en el archivo creado o modificado, la regla no depende del lenguaje de programación ni del framework.
```

**Qué salió:** plan con regla formalizada, `.mdc` en ambos repos, encargo `/version` y entrega.

---

## Prompt 4

**Modelo:** Composer
**Herramienta:** Cursor Agent

```
Regla de proceso: metadatos en funciones y clases nuevas

Implement the plan as specified, it is attached for your reference. Do NOT edit the plan file itself.

To-do's from the plan have already been created. Do not create them again. Mark them as in_progress as you work, starting with the first one. Don't stop until you have completed all the to-dos.
```

**Qué salió:** reglas `.mdc` en ambos repos, `GET /version` en blog-ai consumido desde blog-api con bloques de metadatos, `docs/frontera.md` y este `prompts.md`.

---

## Prompt 5

**Modelo:** Composer
**Herramienta:** Cursor Agent

```
Parte B: las dos frases
Escribe dos frases… CLAUDE.md… skills… archivos de marcadores…
```

**Qué salió:** se reescribió `docs/frontera.md` con observación real (sin CLAUDE.md ni marcadores; sí `.mdc` en ambos repos).
