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

**Modelo:** Opus 5 High
**Herramienta:** Claude Code

```
Crea un CLAUDE.md en el raiz con una sola regla propia del repositorio con lo siguiente "Este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique". Luego en el directorio raiz de blog-ai, otro archivo CLAUDE.md con lo siguiente: "los nombres de los campos del contrato público deben escribirse en español, nunca en inglés"
```

**Qué salió:** creó un CLAUDE.md en la raíz de cada repositorio, cada uno con su regla.

---

## Prompt 2

**Modelo:** Opus 5 High
**Herramienta:** Claude Code

```
En ambos proyectos, crea un hook que se ejecute al escribior o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debes añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Pide que use rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.
```

**Qué salió:** creó un hook en cada repositorio.

---

## Prompt 3

**Modelo:** Opus 5 High
**Herramienta:** Claude Code

```
 En ambos proyectos, crea una skill llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

**Qué salió:** creó el skill solicitado en cada repositorio.

---

## Prompt 4
 
**Modelo:** Opus 5 High
**Herramienta:** Claude Code

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Modifica solo ese archivo y utiliza la herramienta de edición de archivos, nunca un script.
```

**Qué salió:** añadió fragmentos_coincidentes con default=1 en esquemas.py, y avisó de que el valor real no se calcula todavía y de que contrato/openapi.json queda desactualizado.

---

## Prompt 5

**Modelo:** Opus 5 High
**Herramienta:** Claude Code

```
Responder por separado lo siguiente:
1) Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.
2) Qué skills tienes disponibles.
3) Qué nombre has dado al campo y por qué.
```

**Qué salió:** dijo haber cargado el CLAUDE.md de blog/ y el de blog-api, pero no el de blog-ai; listó las skills y llamó al campo fragmentos_coincidentes en español no por haber leído la regla de blog-ai, sino por deducirlo del estilo del resto del código
