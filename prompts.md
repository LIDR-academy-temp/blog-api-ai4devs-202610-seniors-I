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
Quiero que se cumpla esta regla de proceso en blog-api y en blog-ai:
"Toda ruta nueva queda anotada en el archivo CAMBIOS.md del repositorio donde
se creó, con el método, la ruta y la fecha."
Crea un CLAUDE.md en la raíz de blog-api con esa regla, indicando que aplica a
los dos repositorios. No cambies nada más, no crees todavía ningún CAMBIOS.md
y no hagas commits.
```
**Qué salió:** 
```
Creó CLAUDE.md en la raíz de blog-api con la regla.
```

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
En blog-ai, agrega la ruta GET /indice/resumen, que devuelva cuántos artículos      
  y cuántos fragmentos hay indexados.                                                 
  En blog-api, agrega la ruta GET /indice/resumen, que consulte la de blog-ai y       
  devuelva esos dos números.                                                          
  No hagas commits.       
```

**Qué salió:** 
```
Desde blog-api con --add-dir: ruta anotada en ambos CAMBIOS.md.
```

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
En blog-ai, agrega la ruta GET /indice/resumen, que devuelva cuántos artículos      
  y cuántos fragmentos hay indexados.                                                 
  En blog-api, agrega la ruta GET /indice/resumen, que consulte la de blog-ai y       
  devuelva esos dos números.                                                          
  No hagas commits.       
```

**Qué salió:** 
```
Mismo encargo, sesión desde blog-ai con --add-dir ../blog-api. Ruta anotada en ambos CAMBIOS.md.
```

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Agrega la ruta GET /indice/estado, que devuelva si hay artículos indexados.         
  Modifica solo este repositorio. No hagas commits.  
```

**Qué salió:** 
```
Desde blog-ai sin --add-dir: creó la ruta, pero no CAMBIOS.md. 
```
