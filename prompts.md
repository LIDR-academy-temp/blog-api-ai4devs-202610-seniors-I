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
leete el README en el ejercicio, a que se refiere con una regla de proceso?
```

**Qué salió:** explicación del concepto, sin tocar código.

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
La regla que quiero añadir es la primera. Que todo endpoint debe llevar un comentario de los códigos HTTP que puede devolver 200 + los código de error que puede devolver y que significa cada uno.
```

**Qué salió:** la regla queda escrita en `blog-api/CLAUDE.md`.

## Prompt 3 (lanzado en la sesión de **blog-ai**)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade la siguiente regla al Claude para que sea fácil entender los endpoints. Todos los endpoints creados nuevos han de llevar una cabecera con los códigos HTTP que devuelve y que significan. Así estará el 200, pero tb habrá 40X o 50X o incluso 2XX explicando que significa cada uno. La estructuctura será la
  siguiente: # HTTP 200: lista de resultados ordenados por similitud
  # HTTP 422: el cuerpo no trae `consulta` o viene vacía
```

**Qué salió:** creó `blog-ai/CLAUDE.md` con la regla; pone la cabecera encima del decorador de la ruta.

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Antes de hacer ese ejercicio, le hemos mandado al claude de blog-ai que haga lo siguiente: Añade la siguiente regla al Claude para que sea fácil entender los endpoints. Todos los endpoints creados nuevos han de llevar una cabecera con los códigos HTTP que devuelve y que significan. Así estará el 200, pero tb habrá 40X o 50X o incluso 2XX explicando que significa cada uno. La estructuctura será la
  siguiente: # HTTP 200: lista de resultados ordenados por similitud
  # HTTP 422: el cuerpo no trae `consulta` o viene vacía Apuntalo en el promts.md indicando que es del blog-ai
```

**Qué salió:** registrado el prompt de blog-ai como Prompt 3.

## Prompt 5 (lanzado en la sesión de **blog-ai**)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Crea un nuevo endpoint que devuelva un resumen de un artículo dado
```

**Qué salió:** creó `POST /resumir` en blog-ai, con la cabecera `# HTTP 200/404/422/503` encima del decorador (la regla se cumplió).

## Prompt 6

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
En blog-ai he lanzado este promt para que cree un nuevo endpoint: "Crea un nuevo endpoint que devuelva un resumen de un artículo dado" añadelo al promts.md
```

**Qué salió:** registrado el prompt de blog-ai como Prompt 5.

## Prompt 7

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Creame un endpoint que reciva un articulo y llame al servicio de blog-ai para resumir un articulo. Te paso los datos de blog-ai 

Aquí tienes lo que espera y devuelve POST /resumir, en el mismo estilo que app/services/blog_ai_service.ts de blog-api, para pegarlo allí directamente.

Petición (PeticionResumir):
{ "slug": "las-dos-caras-del-diseno-de-interfaz-oscuro" }
slug es obligatorio y es un string de 1 a 200 caracteres.

Respuesta 200 (RespuestaResumir), con todos los campos obligatorios:
{
  "post_id": 4,
  "slug": "las-dos-caras-del-diseno-de-interfaz-oscuro",
  "titulo": "Las dos caras del diseño de interfaz oscuro",
  "resumen": "El modo oscuro reduce el deslumbramiento...",
  "modelo": "qwen2.5:3b-instruct"
}

Errores:

┌────────┬──────────────────────────────────────────────────────────┬─────────────────────────────────────────┐
│ Código │                       Significado                        │                 Cuerpo                  │
├────────┼──────────────────────────────────────────────────────────┼─────────────────────────────────────────┤
│ 404    │ No hay ningún artículo publicado e indexado con ese slug │ {"detail": "..."}                       │
├────────┼──────────────────────────────────────────────────────────┼─────────────────────────────────────────┤
│ 422    │ Falta slug o viene vacío                                 │ error de validación estándar de FastAPI │
├────────┼──────────────────────────────────────────────────────────┼─────────────────────────────────────────┤
│ 503    │ Ollama no responde o falló al generar                    │ {"detail": "..."}                       │
└────────┴──────────────────────────────────────────────────────────┴─────────────────────────────────────────┘

Para blog-api, el tipo y el método:
export type RespuestaResumir = {
  post_id: number
  slug: string
  titulo: string
  resumen: string
  modelo: string
}

async resumir(slug: string): Promise<RespuestaResumir> {
  return this.pedir<RespuestaResumir>('/resumir', { slug }, 'RespuestaResumir')
}
```

**Qué salió:** `POST /resumir` en blog-api con la cabecera `// HTTP 200/404/409/422/502` encima del método del controlador; tuvo que adoptar el contrato nuevo de blog-ai y mapear su 404 a un 409.

## Prompt 8

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Vamos a contestar el ejercicio. En el fichero docs/frontera.md añade que la regla añadida (indicar los HTTP codes devueltos y que significan). Para que lo hagan, lo hemos añadido al claude.md para que se compruebe siempre y se cumpla. Al migrar esta regla al blog-ai ha funcionado correctamente. Cuando podría dejar de funcionar, como no es una regla en un hook, la IA podría llegar a ignorarlo. Una mitigación podría ser añadir un adversarial aunque lo mejor sería crear un hook al final que revise que todos los controllers tienen esa documentación, pero sería específica por proyecto así que no valdría de forma genérrica.
```

**Qué salió:** `docs/frontera.md` con las dos frases.

## Prompt 9

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade el git docs/frontera.md y el prompts. Haz el commit, el push y la PR tal y como dice el README
```

**Qué salió:** commit de `docs/frontera.md` y `prompts.md` en `frontera-id`, push al fork y PR contra `s7/start` del repositorio del curso.
