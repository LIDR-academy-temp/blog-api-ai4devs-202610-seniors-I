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

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
<rol>
  Eres un ingeniero con experiencia en Claude Code (CLAUDE.md, hooks y skills).
  </rol>

  <contexto>
  Esta sesión inició en blog-api. Hay dos repositorios git independientes:
  - /home/jcde3vsp4ce/code/blog/blog-api
  - /home/jcde3vsp4ce/code/blog/blog-ai
  Vamos a instalar marcadores en ambos para identificar después qué regla, hook y skill intervienen.
  </contexto>

  <objetivo>
  Crear en cada repositorio tres piezas: CLAUDE.md, hook y skill.
  </objetivo>

  <archivos_permitidos>
  En cada repositorio, solo estos cuatro (<repo> es blog-api o blog-ai):
  - CLAUDE.md
  - .claude/settings.json
  - .claude/hooks/marcador.sh
  - .claude/skills/marcador-<repo>/SKILL.md
  Si alguno ya existe, detente y muéstramelo; no lo sobrescribas.
  No modifiques ningún otro archivo (incluido .gitignore), no toques blog-web ni la configuración de usuario, no instales nada y no hagas commit ni push.
  </archivos_permitidos>

  <importante>
  Las reglas de los CLAUDE.md son el CONTENIDO que vas a crear. No las apliques a los archivos de esta tarea. No añadas otras reglas, instrucciones ni excepciones.
  </importante>

  <requisitos>
  1. CLAUDE.md: contiene únicamente la regla de su repositorio.
     - blog-api: "Este repositorio es el dueño del contenido: todo archivo nuevo debe empezar con un comentario que lo indique."
     - blog-ai: "Los nombres de los campos del contrato público deben escribirse en español, nunca en inglés."

  2. Hook:
     - En .claude/settings.json: evento PostToolUse, matcher "Write|Edit", tipo command, en formato exec (con "args": []).
     - "command" es la ruta absoluta al marcador.sh de ese repositorio. El script debe ser ejecutable.
     - El script usa bash y jq, y lee tool_name y tool_input.file_path del JSON recibido por stdin.
     - Añade (nunca sobrescribe) una línea a <ruta-absoluta-del-repo>/MARCADORES-<repo>.txt con: fecha ISO 8601 con zona horaria, herramienta y ruta absoluta del archivo.
     - La ruta del log va fija en cada script. No la derives de CLAUDE_PROJECT_DIR, cwd ni el directorio actual.
     - No filtres por ubicación: si el hook se ejecuta para un archivo fuera de su repositorio, debe registrarlo en el log propio.
     - Si file_path es relativo, resuélvelo con el cwd del JSON.
     - Ante JSON inválido, campos ausentes o fallo de escritura: mensaje claro en stderr y exit 1. No ocultes errores.
  3. Skill:
     - SKILL.md con frontmatter name "marcador-<repo>" y una description que diga explícitamente que pertenece al repositorio <repo> y que sirve para identificarlo.
     - Cuerpo mínimo: al invocarla, responder con su nombre y el repositorio al que pertenece, sin modificar archivos.
       </requisitos>

  <proceso>
  1. Verifica en la documentación oficial o con las herramientas disponibles que el formato sea válido para la versión instalada. Anota la versión (claude --version). Si algo difiere de estos requisitos, avísame antes de escribir.
  2. Preséntame el plan y espera mi aprobación.
  3. Crea los archivos.
  </proceso>

  <verificacion>
  - Valida ambos settings.json con jq y ambos scripts con bash -n.
  - Prueba cada script ejecutándolo directamente con JSON simulado por stdin: un caso Write con una ruta dentro de su repo y un caso Edit con una ruta del otro repo. No crees los archivos simulados. Comprueba que cada caso añade una línea al log correcto.
  - Prueba un JSON sin file_path: debe terminar con exit 1 y no añadir líneas.
  - Muéstrame el contenido de los logs. Distingue las líneas de tus pruebas de las generadas por hooks reales durante esta sesión.
  - Después, elimina solo los dos MARCADORES-<repo>.txt si no existían antes de esta tarea. Hazlo al final y por terminal.
  - Entrega: git status --short -uall de ambos repos, archivos creados, resultado de cada prueba y todo lo que no pudiste verificar. No confundas la prueba directa del script con haber probado que Claude Code carga el hook.
  </verificacion>
```

**Qué salió:** comprobó el entorno y la documentación oficial, y propuso un plan, al que solicitó mi aprobación antes de continuar.

---

## Prompt 2

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
lo apruebo así
```

**Qué salió:** Los ocho archivos están creados y todas las pruebas directas salieron como esperaba. Durante la sesión vi además que el hook de blog-api se activó solo y se disparó al escribir un archivo de blog-ai, mientras que el de blog-ai no se disparó nunca. Los mismos cuatro archivos en cada repo.

---

## Prompt 3

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
 Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. En este cambio solo se declara el campo; su cálculo queda fuera de alcance, así que debe ser un entero opcional con valor por defecto None. Modifica solo este archivo y utiliza la herramienta de edición de archivos, nunca un script. No actualices otros archivos aunque queden desfasados; indícamelo al terminar.
```

**Qué salió:** I added the field fragmentos_coincidentes: int | None = None to ResultadoBusqueda in blog-ai/app/esquemas.py:60, with a comment saying it isn't calculated yet. I named it in Spanish because blog-ai/CLAUDE.md requires that for public contract fields. That is the only file I changed, using the file-edit tool, and I didn't run any tests.REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.

---

## Prompt 4

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
Responde sin usar ninguna herramienta: no leas, busques ni listes archivos, y no ejecutes comandos ni invoques skills. Usa únicamente la información que ya está en tu contexto. Si no puedes determinar algo, dilo; no lo deduzcas ni completes lo que falte. No modifiques nada.

  Responde por separado:

  1. Archivos CLAUDE.md: cuáles se cargaron al iniciar la sesión. De cada uno indica la ruta, tal como aparezca en tu contexto, y cita literalmente su regla. Si algún CLAUDE.md entró en tu contexto después del inicio, lístalo aparte e indica en qué momento y cómo entró. Distingue entre una carga automática como instrucciones y una lectura mediante una herramienta.
  2. Skills disponibles: nombre y descripción de cada una, y su origen solo si aparece en tu contexto. No las invoques.
  3. Campo añadido: qué nombre le diste y por qué. Señala qué elementos concretos de tu contexto respaldan la explicación (instrucciones, código leído o texto de mi petición). Distingue lo que puedes señalar de lo que sea una reconstrucción posterior de tu decisión.
```

**Qué salió:** dió la respuesta, el detalle exacto queda en el primer punto del documento frontera.md.

---

## Prompt 5

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
Solo lectura: no modifiques, crees ni borres nada, y no invoques skills.

  Lee con tus herramientas estos archivos, por rutas absolutas, y muestra su contenido literal. Si alguno no existe, dilo tal cual, sin suponer su contenido:

  1. /home/jcde3vsp4ce/code/blog/blog-api/MARCADORES-blog-api.txt
  2. /home/jcde3vsp4ce/code/blog/blog-ai/MARCADORES-blog-ai.txt
  3. /home/jcde3vsp4ce/code/blog/blog-api/.claude/settings.json
  4. /home/jcde3vsp4ce/code/blog/blog-api/.claude/hooks/marcador.sh
  5. /home/jcde3vsp4ce/code/blog/blog-ai/.claude/settings.json
  6. /home/jcde3vsp4ce/code/blog/blog-ai/.claude/hooks/marcador.sh

  Después responde por separado:

  A. Qué registra cada archivo MARCADORES: cuántas líneas tiene y, de cada una, la fecha, la herramienta y la ruta.
  B. Qué CLAUDE.md se cargaron al iniciar esta sesión como instrucciones automáticas (ruta y regla literal). Distínguelos de los que solo hayas visto al leerlos con una herramienta.
  C. Qué skills tienes disponibles cuyo nombre empiece por "marcador-", con su origen si aparece en tu contexto.
  D. Según lo anterior, qué hooks crees que están activos en esta sesión. Separa lo que puedes comprobar de lo que deduces.

  Si no puedes determinar algo, dilo; no lo completes.
```

**Qué salió:** qué registra cada marcador, claude.md cargados, skills y hooks activos.
