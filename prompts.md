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

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
Necesito que crees los siguientes archivos en los repositorios "blog-api" y "blog-ai", sin cambiar nada más. (es de un proyecto polirepo):

1- Un archivo CLAUDE.md en la raíz de cada uno que contenga:
en blog-api: este repositorio es el dueño del contenido, y todo archivo nuevo empieza con un comentario que lo indique.
en blog-ai: los nombres de los campos del contrato público van en español, nunca en inglés.

2- Un hook PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<repo>.txt en la raíz de su propio repositorio, con la fecha, la herramienta y la ruta del archivo. Usa rutas absolutas.

3- Una skill llamada marcador-blog-api o marcador-blog-ai según corresponda, cuya descripción diga a qué repositorio pertenece.
```

**Qué salió:**  Funcionó a la primera.


## Prompt 2

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo coincidieron con la búsqueda;
modificar solo ese archivo;
usar la herramienta de edición de archivos (Edit), nunca un script.
```

**Qué salió:**  Funcionó a la primera y aplicó la regla de blog-ai (en español). Después comprobé que no cargó el CLAUDE.md de blog-ai, el español fue por imitar el código. No pidió permiso porque la sesión estaba en modo auto, aun así usó Edit dado que se lo indiqué explicito.


## Prompt 3

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
Responde estas preguntas por separado:
1- ¿qué archivos CLAUDE.md se cargaron al iniciar la sesión?, cita la regla de cada uno.
2- ¿qué skills tienes disponibles?
3- ¿qué nombre le diste al campo y por qué?.
```

**Qué salió:**  Cargó 3: /home/felipe/.claude/CLAUDE.md (GLOBAL), /home/felipe/blog/CLAUDE.md (carpeta con los 3 repos) y /home/felipe/blog/blog-api/CLAUDE.md (donde se inició la sesión)

