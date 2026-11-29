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

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Crea un archivo CLAUDE.md en la raíz del repositorio blog-api con una sola regla propia para este repositorio especificando que este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique. 
Crea otro archivo CLAUDE.md en la raíz del repositorio blog-ai con una sola regla propia para este repositorio especificando que los nombres de los campos del contrato público deben escribirse en español, nunca en inglés. Las reglas deben ser distintas porque se iene que reconocer cual se aplicó en cada caso. No cambies nada más, solo crea los dos archivos indicados.
```

**Qué salió:** funcionó a la primera.

## Prompt 2

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Crea un hook en el repositorio blog-api y otro en blog-ai que se ejecute al escribir o editar un archivo. 
Debe usar PostToolUse para las herramientas Write y Edit añadiendo una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. 
Que utilice rutas absolutas y que pueda registrar cambios en archivos situados fuera de su repositorio.
```

**Qué salió:** funcionó a la primera y aplicó para el caso del blog-api la regla que se creó en el paso anterior. Para el caso del blog-ai no aplicó la regla porque no se modificaba nada del contrato público.

## Prompt 3

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Crea una skill sencilla para el repositorio blog-api y otra para blog-ai llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece. 
No cambies nada más, solo crea las dos skills indicadas.
```

**Qué salió:** funcionó a la primera aplicando las reglas que se habían creado en los pasos anteriores y también la regla general que está en la carpeta raíz.

## Prompt 4

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un nuevo campo indicando cuántos fragmentos del artículo han coincidido con la búsqueda. Solo modifica este archivo, nada más y 
utiliza la herramienta de edición de archivos, no un script.
```

**Qué salió:** funcionó a la primera aplicando las reglas que se habían creado en los pasos anteriores y también la regla general que está en la carpeta raíz.

## Prompt 5

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Indica que archivos CLAUDE.md se cargaron al iniciar la sesión y cita las reglas que especifica cada uno.
```

**Qué salió:** funcionó a la primera aplicando las reglas que se habían creado en los pasos anteriores y también la regla general que está en la carpeta raíz.

## Prompt 6

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Lista los skills que tienes disponibles
```

**Qué salió:** funcionó a la primera aplicando las reglas que se habían creado en los pasos anteriores y también la regla general que está en la carpeta raíz.

## Prompt 7

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Qué nombre le has dado al nuevo campo y por qué.
```

**Qué salió:** funcionó a la primera aplicando la regla general que está en la carpeta raíz.

## Prompt 8

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Escribe en el archivo docs/frontera.md una frase con las respuestas que me diste sobre los archivos CLAUDE.md que se han cargado al inicio de la sesión, 
los skills disponibles y el por qué del nombre del campo que se creó. Una frase que lo resuma todo.
```

**Qué salió:** funcionó a la primera pero tuve que insistir para tema de formato.

## Prompt 9

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
 a esta frase le antepones un punto 1 indicando: lo que dijo el agente en el punto 4
```

**Qué salió:** funcionó a la primera.



