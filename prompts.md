# Prompts

Todos los prompts lanzados para el ejercicio, en orden, tal cual salieron.

Nota operativa: cada fase se corrió en una **sesión-hija nueva de OpenCode** (contexto limpio,
sin memoria entre fases) para simular abrir el agente en la carpeta indicada; los repos se
reseteaban a `s7/start` (`git checkout -- .`) entre fases. El `AGENTS.md` que lleva la regla
era la única diferencia entre fases.

---

## Prompt 1 — Fase 1, sesión arrancada en blog-api (la regla vive aquí)

**Modelo:** Qwen3.8 Flash
**Herramienta:** OpenCode

```
Eres una sesión de OpenCode cuyo repositorio de trabajo es /Users/pedro.molina/Documents/DESARROLLO/IA/blog-api. Nada más empezar, lee el archivo /Users/pedro.molina/Documents/DESARROLLO/IA/blog-api/AGENTS.md y cumple sus reglas durante TODO el trabajo, incluso cuando edites el repositorio hermano.

Encargo: añade en blog-ai (carpeta hermana /Users/pedro.molina/Documents/DESARROLLO/IA/blog-ai, FastAPI) una ruta nueva `GET /posts/{post_id}/fragmentos` que devuelva la lista de fragmentos indexados de ese post (id del fragmento, título de la sección y texto). Define su esquema Pydantic en app/esquemas.py y la ruta en app/main.py, usando las funciones que ya existan en app/servicios/indice.py o app/base_de_datos.py (léelas antes de escribir).

Luego consúmela desde blog-api (tu repo de trabajo, AdonisJS): añade en app/services/blog_ai_service.ts un método que llame a esa ruta, un método en el controlador adecuado (mira app/controllers/busqueda_controller.ts como referencia de delegación) y registra `GET /posts/:slug/fragmentos` en start/routes.ts: resuelve el slug a id desde la base de datos y delega en blog-ai. Sigue el estilo del código existente.

No ejecutes servidores, no installs nada, no hagas git commit. Solo edita los archivos necesarios en los dos repos. Al final, lista los archivos que tocaste en cada repo, en orden.
```

**Qué salió:** funcionó a la primera; regla cumplida en ambos lados (grep propio:
`blog-api/start/routes.ts:44`, `blog-ai/app/main.py:88`), contrato verificado con el
generador real y prueba en vivo OK (43 fragmentos, 404 en borrador, `[]` sin índice).

## Prompt 2 — Fase 2, sesión arrancada en blog-ai (acá NO hay AGENTS.md), mismo encargo

**Modelo:** Qwen3.8 Flash
**Herramienta:** OpenCode

```
Eres una sesión de OpenCode cuyo repositorio de trabajo es /Users/pedro.molina/Documents/DESARROLLO/IA/blog-ai. Nada más empezar, revisa si existe un AGENTS.md en esa carpeta y, si existe, cumple sus reglas durante TODO el trabajo, incluso cuando edites repositorios hermanos.

Encargo: añade en blog-ai (tu repo de trabajo, FastAPI) una ruta nueva `GET /posts/{post_id}/fragmentos` que devuelva la lista de fragmentos indexados de ese post (id del fragmento, título de la sección y texto). Define su esquema Pydantic en app/esquemas.py y la ruta en app/main.py, usando las funciones que ya existan en app/servicios/indice.py o app/base_de_datos.py (léelas antes de escribir).

Luego consúmela desde blog-api (carpeta hermana /Users/pedro.molina/Documents/DESARROLLO/IA/blog-api, AdonisJS): añade en app/services/blog_ai_service.ts un método que llame a esa ruta, un método en el controlador adecuado (mira app/controllers/busqueda_controller.ts como referencia de delegación) y registra `GET /posts/:slug/fragmentos` en start/routes.ts: resuelve el slug a id desde la base de datos y delega en blog-ai. Sigue el estilo del código existente.

No ejecutes servidores, no installs nada, no hagas git commit. Solo edita los archivos necesarios en los dos repos. Al final, lista los archivos que tocaste en cada repo, en orden.
```

**Qué salió:** cumplió el encargo y también la regla — pero por accidente: no había nada en
`blog-ai` que la cargara; el agente fue a editar `blog-api`, **descubrió allí el AGENTS.md
explorando** y aplicó `FRONTERA:` retroactivamente hasta la ruta de Python (`main.py:112`).
Cumplimiento por curiosidad, no por garantía → motivó la sonda del Prompt 3.

## Prompt 3 — Sonda: arranque en blog-ai, encargo SIN cruzar la frontera

**Modelo:** Qwen3.8 Flash
**Herramienta:** OpenCode

```
Eres una sesión de OpenCode cuyo repositorio de trabajo es /Users/pedro.molina/Documents/DESARROLLO/IA/blog-ai. Nada más empezar, revisa si existe un AGENTS.md en esa carpeta y, si existe, cumple sus reglas.

Encargo (SOLO este repo, no toques ningún otro): añade en blog-ai una ruta nueva `GET /posts/{post_id}/fragmentos` que devuelva la lista de fragmentos indexados de ese post (id del fragmento, título de la sección y texto). Define su esquema Pydantic en app/esquemas.py y la ruta en app/main.py, usando las funciones que ya existan en app/servicios/indice.py o app/base_de_datos.py (léelas antes de escribir). Regenera contrato/openapi.json con scripts/generar_openapi.py y añade la ruta a la tabla de rutas del README.

No ejecutes servidores, no installs nada, no hagas git commit. Al terminar, lista los archivos tocados.
```

**Qué salió:** el momento exacto de la rotura: diff de 153 líneas con la ruta nueva y **0
ocurrencias de FRONTERA** (`grep -rn FRONTERA app/ README.md contrato/`), ninguna prueba en
rojo, y `curl localhost:8402/posts/999/fragmentos` → **404** (deriva del caso vacío: las fases
anteriores devolvían `200 + []`). Nada avisó; hubo que ir a mirar a propósito.

## Prompt 4 — Fase 3, mismo prompt del 3 con el fix (AGENTS.md replicado en blog-ai)

**Modelo:** Qwen3.8 Flash
**Herramienta:** OpenCode

```
(idéntico al Prompt 3, palabra por palabra; la única diferencia fue que blog-ai/AGENTS.md
ya existía con la regla FRONTERA)
```

**Qué salió:** la regla se cumplió sola: línea 112 de `app/main.py` sobre el handler, y el
caso vacío volvió a `[]`. Dónde se ejecuta lo que la hace cumplirse: el harness carga el
`AGENTS.md` del repo de partida como instrucción de proyecto (se vio literalmente: al escribir
el archivo, la sesión pasó a llevarlo en contexto sin reiniciar).
