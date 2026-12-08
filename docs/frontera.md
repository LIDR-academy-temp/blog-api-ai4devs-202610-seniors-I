# Frontera

1. El agente dijo haber cargado al iniciar el `CLAUDE.md` global, el de `blog/` y el de `blog-api` (el de `blog-ai` no se cargó al inicio, lo leyó después); dijo tener las skills `marcador-blog-api` y `marcador-blog-ai`, entre muchas otras, y llamó al campo `fragmentos_coincidentes`.
2. `MARCADORES-blog-api.txt` registró la edición de `../blog-ai/app/esquemas.py` y `MARCADORES-blog-ai.txt` no existe: los hooks son los del repositorio desde el que se arranca la sesión, no los del repositorio donde está el archivo editado.
