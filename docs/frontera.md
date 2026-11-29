Para que se cumpliera la regla de anotar cada ruta nueva en CAMBIOS.md, le pedí al agente crear un CLAUDE.md en la raíz de blog-api que dice que aplica a blog-api y blog-ai.

Dejó de cumplirse, sin ningún aviso, cuando abrí la sesión desde blog-ai sin --add-dir y pedí GET /indice/estado solo en ese repositorio (antes, con --add-dir, se había cumplido porque el agente leyó el CLAUDE.md al explorar blog-api), y lo comprobé con git status --short, que mostró la ruta modificada, y cat CAMBIOS.md, que respondió que el archivo no existe.
