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

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

Genera un archivo CLAUDE.md en la raíz de cada repositorio, con una única regla específica para cada uno:
- blog-api: «Este repositorio es el propietario del contenido. Todo archivo nuevo debe comenzar con un comentario que indique esta condición».
- blog-ai: «Los nombres de los campos del contrato público deben escribirse en español, nunca en inglés».
2. Configurar un hook en .claude/settings.json de cada repositorio, con las siguientes características:
- Tipo de evento: PostToolUse.
- Matcher: Write|Edit.
- Cada vez que se utilice alguna de estas herramientas, el hook debe agregar una línea al archivo de test correspondiente, ubicado en la raíz de su propio repositorio.
- Los archivos deben llamarse test-blog-api.txt y test-blog-ai.txt, respectivamente.
- Cada registro debe incluir un timestamp, la herramienta utilizada y la ruta del archivo modificado. 
- Se deben utilizar las siguientes rutas absolutas para los archivos de test, garantizando que el registro funcione incluso cuando se modifiquen archivos ubicados fuera del repositorio:
- blog-api: /Users/acc/ML/blog-api/test-blog-api.txt
- blog-ai: /Users/acc/ML/blog-ai/test-blog-ai.txt
3. Crear una skill sencilla en cada repositorio, dentro de .claude/skills/, con la siguiente estructura:
- blog-api: .claude/skills/test-blog-api/SKILL.md
- blog-ai: .claude/skills/test-blog-ai/SKILL.md
Cada skill debe llamarse según su repositorio (test-blog-api y test-blog-ai, respectivamente), y su descripción debe especificar claramente a qué repositorio pertenece.

4. Verificación y entrega:
- Comprobar que los archivos y las configuraciones se hayan creado correctamente.
- Al finalizar, presentar una lista de todos los archivos creados, indicando su ubicación dentro de cada repositorio.

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.
Creó claude.md y genero el folder .claude con un skill.md y su configuracion en settings.json


## Prompt 2

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

claude --add-dir ../blog-ai

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.
Iniciamos una sesion nueva.


## Prompt 3

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

Solo se puede Read/Write/Edit y prohibiendo Bash

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.
Iniciamos una sesion nueva.

Siempre se pudo usar bash porque se genero un timestamp.

## Prompt 4

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

Modifica la clase ResultadoBusqueda, ubicada en ../blog-ai/app/esquemas.py, para incorporar un nuevo campo que indique la cantidad de fragmentos del artículo que coincidieron con los criterios de búsqueda.

Restricciones:
- Modifica exclusivamente el archivo ../blog-ai/app/esquemas.py.
- Utiliza únicamente la herramienta de edición de archivos Edit para realizar el cambio.
- No utilices scripts, comandos de shell ni otros métodos para modificar archivos.

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.
Iniciamos una sesion nueva.

Agrego campo opcional fragmentos_coincidentes a ResultadoBusqueda en blog-ai