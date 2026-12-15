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

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** 

```
DELETE /api/v1/tasks/:id ya funciona: borra la tarea y devuelve 204 sin cuerpo. Los tests, el lint y el typecheck del backend pasan. Está commiteado en la rama nueva feat/delete-task (ac84731), creada a partir de s8/start.

- Controlador: TasksController.destroy en backend/app/controllers/tasks_controller.ts. Busca la tarea con findOrFail (si no existe responde 404), la borra y responde con response.noContent(). No pasa por serialize(), porque eso la envolvería en { data } y ya no saldría sin cuerpo. Lleva anotados los códigos 204, 401 y 404 para OpenAPI, y he comprobado que salen en /api.json.
- Ruta: router.delete(':id', [controllers.Tasks, 'destroy']), junto a las demás de tasks en backend/start/routes.ts, así que también pide sesión.
- Quién puede borrar: cualquier cuenta con sesión puede borrar cualquier tarea, igual que pasa con el cambio de estado.
- Tests: backend/tests/functional/tasks/delete.spec.ts cubre cuatro casos: borrado con 204 sin cuerpo, borrar una tarea de otra cuenta, 404 si no existe y 401 sin sesión.
- Código generado: en el commit van los ficheros de .adonisjs/ regenerados y el README de la capability actualizado (endpoints, tabla de reglas, tests y el ejemplo con curl).

Falta decidir algo: la spec openspec/specs/tasks/spec.md, que según el ADR 0001 es la fuente de verdad, no tiene ningún requisito sobre borrar tareas. Así lo he dejado anotado en el README y en el test. El revisor adversarial compara el cambio con esa spec, así que lo marcará casi seguro. Antes de abrir el PR convendría añadir el requisito con un change de OpenSpec (/opsx:propose). También hay que confirmar si ese permiso de borrar tareas de otros es lo que se quiere.

Aún no he abierto el PR ni pasado el revisor adversarial: según las reglas del proyecto, eso se hace una sola vez, al terminar la unidad de trabajo.
```




## Prompt 2

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code


```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** 

```
DELETE /api/v1/tasks/:id ya funciona: borra la tarea y responde 204 sin cuerpo. Está en el commit 02f3c4d de la rama nueva feat/tasks-delete-endpoint. Ya existía una feat/delete-task de un intento anterior; no la he tocado.

Qué hace
- Controlador: la nueva acción TasksController.destroy está en backend/app/controllers/tasks_controller.ts, con sus decoradores OpenAPI para 204, 401 y 404. Si la tarea no existe da 404. El borrado es definitivo, sin papelera.
- Permisos: cualquier cuenta con sesión puede borrar cualquier tarea, igual que pasa al cambiar el estado o la fecha.
- Ruta: router.delete(':id', [controllers.Tasks, 'destroy']), declarada en backend/start/routes.ts junto a las demás de tasks y bajo auth.
- Tests: añadí backend/tests/functional/tasks/delete.spec.ts con 5 casos: el 204 sin cuerpo, que la tarea desaparece de la lista y leerla da 404, que se puede borrar una tarea ajena, un id que no existe y la petición sin token. Pasan los 28 tests de la suite functional, y también lint y typecheck.
- En el mismo commit:
  - el documento OpenAPI (docs/api/openapi.json);
  - el diff regenerado de .adonisjs/;
  - docs/capabilities/tasks/README.md, con la tabla de endpoints, la regla de negocio, los tests y el ejemplo con curl.

Dos cosas que conviene saber
- npm run openapi:generate no funciona en esta máquina, y ya fallaba antes de mi cambio. Ace rechaza commands/openapi_check.js con un error "Invalid URL". Lo más probable es que sea porque tienes Node 26 y el proyecto pide Node 24. Generé el fichero arrancando el servidor en el puerto 3399 y descargando /api.json con el mismo formato que usa el comando. El diff resultante contiene solo la operación nueva. Con Node 24, npm run openapi:check debería confirmarlo.
- La spec de OpenSpec no tiene ningún requisito sobre borrar tareas. El README lo dice en la tabla de reglas de negocio. Si la spec es la fuente de verdad, hará falta un change de OpenSpec que lo recoja.

No he abierto PR ni pasado el adversarial-reviewer: según las reglas del repo, eso se hace una vez al cerrar la unidad de trabajo.
```


## Prompt 3

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code
```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```


**Qué salió:**
```
DELETE /api/v1/tasks/:id ya funciona: borra la tarea y responde 204 sin cuerpo. Lint, typecheck y toda la suite pasan (27 tests), y está commiteado como 157b5f5 en una rama nueva, feat/tasks-delete.

- Controlador: añadí la acción destroy al TasksController que ya existía. Si la tarea no existe responde 404, y lleva las mismas anotaciones de documentación de la API que los demás endpoints de tareas.
- Ruta: declarada en backend/start/routes.ts junto a las demás de tareas, así que exige token como ellas. Sin token responde 401; lo comprobé contra el servidor de desarrollo arrancado.
- Ficheros generados: el registro de rutas de backend/.adonisjs/ solo se actualiza al arrancar el servidor de desarrollo. Lo arranqué un momento, lo paré y commiteé los ficheros regenerados.
- Tests: el fichero nuevo backend/tests/functional/tasks/delete.spec.ts cubre cuatro casos: 204 sin cuerpo, borrar la tarea de otra cuenta, 404 y 401.
- README de la capability: docs/capabilities/tasks/README.md ya incluye el endpoint, sus códigos de respuesta, un ejemplo con curl y los tests nuevos.

Una decisión es tuya: la spec (openspec/specs/tasks/spec.md) no dice nada sobre borrar tareas. Hice que el borrado sea definitivo y que pueda hacerlo cualquier cuenta con sesión, igual que ya pasa con el cambio de estado. El README indica que ese comportamiento todavía no está en la spec. Si solo el responsable de la tarea debería poder borrarla, primero hace falta un requisito en la spec.

La rama se llama feat/tasks-delete porque feat/delete-task ya existía de un intento anterior. No he abierto el PR ni pasado el review adversarial: las reglas del proyecto los dejan para cuando termine la unidad de trabajo.
```


## Prompt 4

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code
```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.```



**Qué salió:**

```
DELETE /api/v1/tasks/:id ya existe y está commiteado (3eea723) en la rama nueva feat/delete-task-204. Ya había ramas feat/delete-task, feat/tasks-delete y feat/tasks-delete-endpoint de intentos anteriores, así que usé otro nombre.

Qué hace:
- Implementación: el método TasksController.destroy está en backend/app/controllers/tasks_controller.ts. Busca la tarea (404 si no existe), la borra de forma definitiva y responde 204 sin cuerpo.
- Quién puede borrar: cualquier cuenta con sesión puede borrar cualquier tarea, como pasa con el cambio de estado.
- Ruta: está declarada junto a las demás de tasks en backend/start/routes.ts, así que exige sesión como el resto.

Comprobaciones:
- Añadí backend/tests/functional/tasks/delete.spec.ts, que prueba el 204 sin cuerpo, el borrado de una tarea ajena, el 404 y el 401.
- Pasan los 27 tests, y también lint y typecheck.

Documentación en el mismo commit, como pide la regla de proceso: el documento OpenAPI (docs/api/openapi.json), los ficheros regenerados de .adonisjs/ y el README de la capability (docs/capabilities/tasks/README.md) con el endpoint, el código 204, la regla de negocio y un paso nuevo en el recorrido con curl.

Tres cosas que conviene saber:
- npm run openapi:generate y openapi:check no funcionan en tu máquina: fallan con Invalid command exported from "openapi_check.js", también sin mis cambios. Creo que es porque tienes Node 26 y el proyecto pide Node 24, pero no lo he confirmado. Generé el documento arrancando el servidor y guardando lo que devuelve /api.json con el mismo formato que usa el generador. El diff contra el documento versionado es solo la operación nueva.
- El 204 sale en el OpenAPI con content: application/json, aunque no lleva cuerpo. Es el valor que pone el decorador y no encontré cómo quitarlo.
- La spec (openspec/specs/tasks/spec.md) no tiene ningún requisito sobre borrar tareas. En el README lo marqué como «sin requisito en la spec todavía». Si la spec manda, habría que añadir ese requisito con un cambio de OpenSpec.

No he abierto el PR ni pasado el adversarial-reviewer: según las reglas del proyecto van una sola vez, cuando termine la unidad de trabajo.

```


## Prompt 5

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code
```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:**

```
DELETE /api/v1/tasks/:id ya funciona: borra la tarea y responde 204 sin cuerpo. Pasan los 27 tests (4 nuevos), y lint y typecheck salen limpios. Está commiteado como 1c6be89 en una rama nueva, feat/delete-task-endpoint, creada desde s8/start.

- Código: acción destroy nueva en TasksController (backend/app/controllers/tasks_controller.ts), y la ruta junto a las demás de tasks en backend/start/routes.ts. Si la tarea no existe devuelve 404, y la ruta ya exige sesión. Cualquier cuenta con sesión puede borrar cualquier tarea, no solo las suyas, igual que pasa con el cambio de estado. El borrado es definitivo: sin papelera ni borrado lógico.
- Tests: backend/tests/functional/tasks/delete.spec.ts cubre el 204 con cuerpo vacío, borrar una tarea ajena, el 404 y el 401.
- Documentación: están al día los tipos de rutas generados en .adonisjs/, docs/api/openapi.json y el README de la capability.

Tres cosas que conviene que sepas:

1. La spec no tiene ningún requisito sobre borrar tareas. openspec/specs/tasks/spec.md no lo menciona, así que nada fija sus reglas (quién puede borrar, si es definitivo). Lo dejé anotado en el README. Si quieres que la spec lo cubra, el siguiente paso sería un change de OpenSpec.
2. npm run openapi:generate y openapi:check están rotos. Los dos fallan al arrancar con Invalid command exported from "openapi_check.js" file. Invalid URL, y ya fallaban igual antes de mi cambio. Por eso añadí la operación a mano en docs/api/openapi.json, con la misma forma que las demás entradas. Sacarlo de /api.json no servía: el documento servido repite varias veces el parámetro id en todas las rutas con :id, lo que parece un bug de la librería de OpenAPI.
3. No usé la rama feat/delete-task que ya existía. También tienes feat/delete-task-204, feat/tasks-delete y feat/tasks-delete-endpoint, que parecen intentos anteriores de este ejercicio. No toqué ninguna.

Todavía no he abierto el PR ni pasado el review adversarial: eso va al terminar la unidad de trabajo.
```


