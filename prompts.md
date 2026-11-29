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

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-api`)

```
/add-dir ../blog-ai
```

**Qué salió:** agrega el directorio ai al proyecto para trabajarlo

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-api`)

```
Lee el archivo readme, actualmente está todo montado y corriendo con excepción de un test de correos que falla por una URL. Quiero que agregues los repositorio api y ai (ambos repositorios) un hook que se ejecute ante la ejecución de un test. Debe dejar escrito el resultado en una carpeta falla/pasa. Agrega un skill a ambos que ejecute los test.
```

**Qué salió:** Generó y probó los hooks que registre cada ejecución de tests en pasa/falla y un skill /correr-tests en blog-api y blog-ai, y ya funcionan los dos. Lo siguiente es decidir si hago commit de las carpetas .claude/, dejando fuera settings.local.json.

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-api`)

```
los hooks deben estar configurados en los dos proyectos.
```

**Qué salió:** Lo verifica y me advierte su desconocimiento de los otros proyectos y hooks pese a haber agregado el directorio.

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-api`)

```
Analiza los hooks que existen en el otro proyecto.
```

**Qué salió:** Indica que no puede simular los test porque le faltan dependencias de python y otras no declaradas. Propone modificar makefile de blog-ai agregando make test, arreglar los hooks para no registrar nada si no hay test y que avise cuando el test use un "tubería" (comandos grep | tail, etc)

## Prompt 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-api`)

```
Si, aplicalo
```

**Qué salió:** Aplica las modificaciones (se admite a efectos de la prueba)

## Prompt 6

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-api`)

```
/clear
```

**Qué salió:** Limpia el contexto. (En este punto reviso el las carpetas de salida del skill de test y la de falla en blog-api contiene la falla descubierta (URL), la de blog-ai figura en pasa). Los hooks y skills existen en cada proyecto

## Prompt 7

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-api`)

```
/correr-tests
```

**Qué salió:** Ejecuta el test. La regla impuesta en el hook se cumple y se genera el archivo.

## Prompt 8

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-api`)

```
/exit
```

**Qué salió:** sale de la sesion en /blog-api

## Prompt 9

**Modelo:** —
**Herramienta:** Terminal (bash)

```
cd ~/blog/blog-ai && claude
```

**Qué salió:** Inicia claude, una vez dentro indica pero errores de hooks de startup failed con problemas de versionado de Phyton

## Prompt 10

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-ai`)

```
/correr-tests
```

**Qué salió:** fallaron varios hooks y make test terminó con código 0.  pytest no se ejecutó porque no tiene suite. El archivo esperado sale bien con la ausencia de test

## Prompt 11

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-ai`)

```
rompe el contrato y usa el skill /correr-tests
```

**Qué salió:** rompe el contrato y prueban los test que fallan esta vez y generan el archivo esperado.

## Prompt 12

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-ai`)

```
revierte el ultimo cambio
```

**Qué salió:** el agente advierte que revertió sus cambios pero me pregunta para descartar los cambios que no estaban en su conocimiento porque no se comitearon y no estaban en la historia de esta sesión. Advierto que con cada comando me marca que falló la ejecución de comandos posttooluse.

## Prompt 13

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-ai`)

```
revierte todo al inicio
```

**Qué salió:** actualiza todo como al inicio de sesion

## Prompt 14

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-ai`)

```
dime que hooks tienes?
```

**Qué salió:** me indica que tiene sólo mi hook pero también plugins al arrancar la sesion y con cada mensaje. El hook en definitiva se comportó bien. el error se dió de otros plugins. Sugiere revertir los ajustar los cambios

## Prompt 15

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-ai`)

```
si, revierte hasta el ultimo commit
```

**Qué salió:** guarda un backup del dif de makefile en un scratchpad. Me idica que .claude está sin seguimiento por lo que se perdería el skill creado. En este punto se ve que se pierde el cambio del skill salvo que se haga un commit contra la rama del otro proyecto.

## Prompt 16

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-ai`)

```
agrega un test que verifique que ollama esté activo
```

**Qué salió:** agregó el test que le pedí. lo ejecutó y pasó segun el hook.  (se apagan los modelos de ollama)

## Prompt 17

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (sesión abierta en `blog-ai`)

```
corre el test nuevamente.
```

**Qué salió:** contrario a lo esperado indica que pasó el test pese a un error en el hook (indica no tener Phyton)
