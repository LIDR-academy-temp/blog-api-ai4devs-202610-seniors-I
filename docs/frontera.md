Frase 1:

Se cargaron tres archivos CLAUDE.md

/home/felipe/.claude/CLAUDE.md (global, para todos los proyectos)
/home/felipe/blog/CLAUDE.md (carpeta que contiene los repositorios)
/home/felipe/blog/blog-api/CLAUDE.md (repositorio donde se inició la sesión)
No se cargó CLAUDE.md de blog-ai.

Skills disponibles, las de ambos repos:
- marcador-blog-api
- marcador-blog-ai

El nombre del campo fue "fragmentos_coincidentes", pero el español no fue por la instrucción sino porque "Siguió el estilo del archivo" y me dio ejemplos como "posts_indexados" o "fragmentos_indexados".


Frase 2: 

Sólo se registro la edición (| Edit | /home/felipe/blog/blog-ai/app/esquemas.py) en el marcador del blog-api.
No existe archivo en el blog-ai, por lo que se deduce que sólo se ejecutan los hooks del repositorio en donde se inicia la sesión.
Me quedo con la curiosidad de que sólo la skill de blog-ai se consideró pero no su claude.md ni su hook.  También de que el archivo editado fue del repo blog-ai pero se registró en el marcador del blog-api.
