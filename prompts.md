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

**Modelo:** Composer
**Herramienta:** Cursor

```
necesito una regla de proyecto que valga igual en blog-api (typescript) y en blog-ai (python). una sola, y que se pueda comprobar mirando el codigo: si esta o no esta, sin interpretaciones. propommela corta y dejala escrita en un AGENTS.md en blog-api
```

**Qué salió:** me propuso lo del comentario `retorno vacío:` y creó el AGENTS.md. ok.

## Prompt 2

**Modelo:** Composer
**Herramienta:** Cursor

```
estoy trabajando desde blog-api. lee el AGENTS.md y hazme esto respetando la regla:

- en blog-ai una ruta GET /resumen-indice que devuelva cuantos posts y fragmentos hay en el indice
- en blog-api consume esa ruta (cliente + controlador + ruta) y la expone tambien

no te pases tocando cosas raras, solo eso
```

**Qué salió:** lo hizo y en las funciones nuevas puso el comentario de la regla. lo miré a propósito.

## Prompt 3

**Modelo:** Composer
**Herramienta:** Cursor

```
ahora abro la sesion desde blog-ai (este repo). misma idea de antes: añade una ruta GET /eco/{texto} que devuelva el texto, y en blog-api un endpoint que la consuma. aplica las reglas del proyecto
```

**Qué salió:** la ruta salió, pero las funciones nuevas NO llevan el `retorno vacío:`. lo comprobé buscando esa cadena en main.py y en blog_ai_service.ts / busqueda_controller.ts: en resumen-indice sí está, en eco no.
