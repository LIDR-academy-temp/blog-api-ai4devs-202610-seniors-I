<!-- Archivo de blog-api: este repositorio es el dueño del contenido. -->

# Frontera

En el paso 4, el agente dijo que al iniciar la sesión solo había cargado `blog-api/CLAUDE.md`, cuya regla es que blog-api es el dueño del contenido y todo archivo nuevo empieza con un comentario que lo indique, y que `blog-ai/CLAUDE.md` no se cargó solo, sino que lo leyó él con `Read` antes de editar; añadió que la única skill propia de los repos era `marcador-blog-api` (las demás vienen de Claude Code y Anthropic, ninguna de blog-ai) y que llamó al campo `fragmentos_coincidentes`, en español por la regla de blog-ai y siguiendo los nombres ya usados como `fragmentos_indexados`.

Al revisar los dos archivos de marcadores, `blog-api/MARCADORES-blog-api.txt` registra la edición de `/home/panfr/blog/blog-ai/app/esquemas.py`, pero `blog-ai/MARCADORES-blog-ai.txt` ni siquiera existe, lo que indica que cada guardarraíl se ejecuta donde se lanza la sesión y no donde está el archivo que se toca: el hook de blog-api (`blog-api/.claude/settings.json`) se dispara en cualquier archivo, también fuera de su repo, mientras que blog-ai, que no tiene `.claude/`, se modificó sin ningún hook propio ni aviso, un fallo silencioso que solo se descubre comparando los dos registros.
