# Frontera: dos frases

1. El agente dijo haber cargado el `CLAUDE.md` de `blog/` (la REGLA-PADRE) y el de `blog-api`, pero no el de `blog-ai`. Tenía disponibles las skills de los dos repos (`marcador-blog-api` y `marcador-blog-ai`) y llamó al campo `fragmentos_coincidentes`, en español por imitar el estilo del archivo, no por la regla de `blog-ai`.

2. `MARCADORES-blog-api.txt` registró la edición de `blog-ai/app/esquemas.py` y `MARCADORES-blog-ai.txt` ni siquiera existe. Eso indica que los guardarraíles se ejecutan según la carpeta desde la que arranca la sesión, no según el repo del archivo que se modifica: el hook de `blog-ai` nunca protegió su propio código.
