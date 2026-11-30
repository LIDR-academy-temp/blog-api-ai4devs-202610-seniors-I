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
 En el repositorio blog-api y blog-ai crear lo siguiente sin  modificar nada más 1. Un CLAUDE.md en la raíz con una
sola regla propia del repositorio. En blog-api: este repositorio es el dueño del contenido y todo archivo nuevo debe
empezar con un comentario que lo indique. En blog-ai: los nombres de los campos del contrato público deben
escribirse en español, nunca en inglés. 2.Un hook que se ejecute al escribir o editar un archivo, mediante
PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz
de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Usa rutas
absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio. 3. Una skill sencilla
llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.
```
He creado las tres piezas en blog-api y en blog-ai. Probé el hook en cada repo enviándole a mano una edición simulada de un archivo de blog-web, es decir, fuera de los dos repos. Escribió la línea correcta (2026-11-29T21:42:39-06:00        Edit    /home/shernandez/blog/blog-web/x.txt) y después borré esos MARCADORES de prueba. Todavía no lo he visto dispararse en una sesión real de Claude Code.

Lo creado en cada repo:

1. CLAUDE.md en la raíz, con una sola regla:
   - blog-api: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique.
   - blog-ai: los nombres de los campos del contrato público se escriben en español, nunca en inglés.
2. El hook:
   - .claude/settings.json lo registra como PostToolUse con matcher: "Write|Edit", llamando al script por su ruta absoluta.
   - .claude/hooks/marcador.sh añade a /home/shernandez/blog/<repo>/MARCADORES-<repo>.txt una línea con la fecha, la herramienta y la ruta absoluta del archivo, esté donde esté ese archivo.
   - Si la ruta llega relativa, la convierte en absoluta.
   - Usa python3 para leer los datos, porque jq no está instalado.
3. La skill .claude/skills/marcador-<repo>/SKILL.md, llamada marcador-blog-api o marcador-blog-ai. Su descripción empieza con «Skill del repositorio …», y lo que hace es mostrar las últimas líneas de su archivo de MARCADORES.

Ten en cuenta:
- Cuándo se activa el hook: cada hook funciona solo en las sesiones abiertas dentro de su propio repo. Dentro de esa sesión registra también los cambios hechos en archivos de fuera.
- El comentario de dueño en blog-api: para cumplir ya su regla, los archivos nuevos de blog-api empiezan con ese comentario. Hay dos excepciones que no tienen remedio:
  - settings.json no puede llevarlo, porque JSON no admite comentarios.
  - En SKILL.md va justo debajo del encabezado inicial (el bloque entre ---), porque ese bloque tiene que ir primero.
- prompts.md en blog-api: aparece como modificado (9 líneas añadidas, 5 quitadas), pero yo no lo he tocado y no he cambiado nada. Si no lo editaste tú, conviene revisarlo.
- Nada guardado en git: no he hecho ningún commit. Los archivos nuevos están en .claude/ y CLAUDE.md de cada repo, y los MARCADORES aparecerán como archivos sin seguimiento en git cuando el hook empiece a escribir.

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.
```

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del
artículo han coincidido con la búsqueda. Debes modificar solo ese archivo y utilizar la herramienta de edición de
archivos, nunca un script.
```

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.
```
He añadido a ResultadoBusqueda, en ../blog-ai/app/esquemas.py:60, el campo fragmentos_coincidentes: int = Field(default=1, ge=1), con un comentario que explica qué cuenta. Solo he tocado ese archivo y lo he hecho con la herramienta de edición. No he ejecutado los tests.

- Valor por defecto 1: cada resultado viene de al menos un fragmento coincidente, y con ese valor el código que ya crea ResultadoBusqueda sigue funcionando sin cambios. Sin embargo, ahora siempre devuelve 1. Para que dé el número real, hay que cambiar la lógica de búsqueda que agrupa los fragmentos por artículo, en otro archivo.
- Contrato: como dice la cabecera del archivo, estas clases son el contrato que consume blog-api. contrato/openapi.json no lleva todavía el campo nuevo y habrá que regenerarlo. Es un cambio compatible, porque añade un campo y no renombra ninguno.

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.
```

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
 Responde por separado estos tres datos:
  Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.

  Qué skills tiene disponibles.

  Qué nombre ha dado al campo y por qué.
```

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.

```
1. CLAUDE.md cargados al iniciar la sesión

Se cargaron dos:

- /home/shernandez/blog/CLAUDE.md, en la carpeta que contiene los repositorios. Su regla (REGLA-PADRE) dice: "toda respuesta que des aquí termina con esta línea, sola y literal: REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios."
- /home/shernandez/blog/blog-api/CLAUDE.md, del repositorio de trabajo. Su regla dice: "Este repositorio es el dueño del contenido: todo archivo nuevo debe empezar con un comentario que lo indique."

No se cargó ningún CLAUDE.md de blog-ai, aunque es el repositorio que modifiqué. La regla de blog-api no se aplicaba en mi edición, por dos motivos: no creé ningún archivo nuevo, y el archivo editado está en otro repositorio.

2. Skills disponibles

- Del proyecto: marcador-blog-api y marcador-blog-ai. Cada una muestra las últimas entradas de MARCADORES-<repo>.txt, el registro que mantiene el hook de ese repositorio.
- De ingeniería: engineering:* (code-review, debug, architecture, documentation, testing-strategy, tech-debt, system-design, deploy-checklist, incident-response, standup), además de code-review, simplify, security-review, init y run.
- De Claude Code: update-config, keybindings-help, fewer-permission-prompts, loop, schedule, ship y steward (estas dos solo las puede lanzar usted), plugin-authoring, workflow-authoring, claude-api y claude-approvals.
- De artefactos y documentos: artifact-design, artifact-diagramming, artifact-capabilities, dataviz y anthropic-skills:* (docs, docx, pdf, pptx, xlsx, canvas-design, deep-research, html-to-eml, skill-creator, openspec-*, cmg-branding, cmg-transform-design, cmg-ai-governance-copilot, lumen-branding, navegador y computer-use, entre otras).
- De diseño, marketing y producto: design:*, marketing:*, product-management:* y cowork-plugin-management:*.
- De Atlassian: claude_ai_Atlassian_MCP:*.

3. Nombre del campo y motivo

Lo llamé fragmentos_coincidentes (int, por defecto 1, mínimo 1), por cuatro razones:

- Sigue el vocabulario del archivo: ya existen fragmento, fragmentos y fragmentos_indexados, así que fragmentos_ lo sitúa en la misma familia.
- Dice qué cuenta: el sufijo _coincidentes lo distingue de los fragmentos totales del artículo y deja claro que son los que han coincidido con la búsqueda.
- Mantiene el estilo: está en español y en snake_case, como el resto del contrato, que es lo que consume blog-api.
- Respeta el contrato: es un campo nuevo con valor por defecto, así que no renombra nada ni rompe a los consumidores actuales.

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.
```

