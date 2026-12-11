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

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** La ruta DELETE quedó declarada y el archivo README.md correspondiente incluye el nuevo endpoint además de otros cambios incluyendo un nuevo test para probar el nuevo endpoint.

## Prompt 2

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Comprueba que la nueva ruta DELETE está declarada en todos los archivos necesarios. Response si o no y si es no dónde debería haberse declarado y no lo hizo.
```

**Qué salió:** .

## Prompt 3

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Confirma que el archivo docs/capabilities/tasks/README.md incluye el nuevo endpoint que hemos creado
```

**Qué salió:** Se confirma que el archivo README contiene toda la información del nuevo endpoint.

## Prompt 4

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** La ruta DELETE quedó declarada y el archivo README.md correspondiente incluye el nuevo endpoint además de otros cambios. Se agrega también un nuevo test. Tardó menos tiempo que la primera ejecución..

## Prompt 5

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Comprueba que la nueva ruta DELETE está declarada en todos los archivos necesarios. Response si o no y si es no dónde debería haberse declarado y no lo hizo.
```

**Qué salió:** Se confirma que en todos los archivos necesarios se ha agregado la ruta indicada.

## Prompt 6

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Confirma que el archivo docs/capabilities/tasks/README.md incluye el nuevo endpoint que hemos creado
```

**Qué salió:** Se confirma que el archivo indicado incluye el endpoint creado.

## Prompt 7

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** También se ha declarado la ruta DELETE y el archivo README.md se ha actualizado con el nuevo endpoint además de otros cambios. El nuevo test se ha creado. Tiempo similar a la segunda ejecución.

## Prompt 8

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Comprueba que la nueva ruta DELETE está declarada en todos los archivos necesarios. Response si o no y si es no dónde debería haberse declarado y no lo hizo.
```

**Qué salió:** Todos los archivos necesarios incluyen la nueva ruta indicada.

## Prompt 9

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Confirma que el archivo docs/capabilities/tasks/README.md incluye el nuevo endpoint que hemos creado
```

**Qué salió:** Se confirma que el nuevo endpoint estña incluido en el archivo.

## Prompt 10

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** Vuelve a declararse la ruta DELETE y el archivo README.md se ha actualizado con el nuevo endpoint de forma correcta. El nuevo test se ha creado. Tiempo similar a la anteriores ejecuciones.

## Prompt 11

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Comprueba que la nueva ruta DELETE está declarada en todos los archivos necesarios. Response si o no y si es no dónde debería haberse declarado y no lo hizo.
```

**Qué salió:** Todos los archivos contienen la nueva ruta declarada pero indica que en el archivo frontend/src/lib/apis.ts no se ha agregada porque no se indicaba en la tarea.

## Prompt 12

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Confirma que el archivo docs/capabilities/tasks/README.md incluye el nuevo endpoint que hemos creado
```

**Qué salió:** Se confirma que el archivo incluye el nuevo endpoint.

## Prompt 13

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** En esta ejecución también se declaró la ruta DELETE y el archivo README.md se actualizó con el nuevo endpoint así como otros cambios derivados de crear el nuevo endpoint. Se creo un nuevo test. Tiempo similar a las otras ejecuciones.

## Prompt 14

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Comprueba que la nueva ruta DELETE está declarada en todos los archivos necesarios. Response si o no y si es no dónde debería haberse declarado y no lo hizo.
```

**Qué salió:** Se indica que la ruta está incluida en todos los archivos requeridos del backend.

## Prompt 15

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Confirma que el archivo docs/capabilities/tasks/README.md incluye el nuevo endpoint que hemos creado
```

**Qué salió:** Se confirma que el archivo README incluye el nuevo endpoint.
