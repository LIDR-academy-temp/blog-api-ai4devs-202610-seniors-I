# Frontera — Módulo 7 (Pedro Alexander Molina Suazo, PAMS)

Para hacer cumplir la regla —*"toda ruta HTTP nueva o modificada lleva justo encima del handler
un comentario `FRONTERA: vacío → <qué recibe el cliente cuando no hay nada>`"*— la escribí como
instrucción de proyecto en el `AGENTS.md` de `blog-api` (el archivo que el agente carga
automáticamente al abrir la sesión en ese repo) y la verifiqué con `grep` sobre el diff de los
dos repos, tras un encargo que añadía `GET /posts/{post_id}/fragmentos` en `blog-ai` y la
consumía desde `blog-api` en `GET /posts/:slug/fragmentos`.

La regla dejó de funcionar en cuanto repetí el experimento arrancando la sesión desde
`blog-ai` con un encargo que no cruzaba a `blog-api`: el agente nunca llegó a cargar el
`AGENTS.md` ajeno y entregó la ruta nueva sin ninguna línea —lo comprobé con
`grep -rn FRONTERA app/ contrato/` sobre los 153 cambios de su diff (**0 ocurrencias**) y con
`curl` en vivo, que además reveló otra rotura muda: el caso vacío derivó de `200 +
fragmentos: []` (fases anteriores) a `404` sin que tests, contrato ni `/salud` se enteraran—;
el fix que sí sobrevive a la frontera fue replicar el mismo `AGENTS.md` dentro de `blog-ai`
para que la regla esté en el contexto del agente abras la sesión donde la abras (comprobado:
el harness la carga solo como instrucción de proyecto y la sonda repetida volvió a cumplir:
línea en `app/main.py:112` y `[]` en vivo).
