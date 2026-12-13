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
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** 

```
DELETE /api/v1/tasks/:id ya existe: borra la tarea y responde 204 sin cuerpo. Los tests, el typecheck y el lint del backend pasan (28/28 tests). Está commiteado en la rama nueva feat/delete-task (429260f), que salió de s8/start.

- Controlador: añadí TasksController.destroy en backend/app/controllers/tasks_controller.ts. El borrado es definitivo y cualquier cuenta con sesión puede borrar cualquier tarea, igual que pasa con el cambio de estado. No llama a serialize(), porque eso metería la respuesta vacía en { data: ... } y el 204 dejaría de ir sin cuerpo. Si la tarea no existe, o ya se borró antes, responde 404.
- Ruta: router.delete(':id', ...) está en el grupo de tasks de backend/start/routes.ts, con autenticación.
- OpenAPI: el método lleva sus decoradores con 204, 401 y 404. Arranqué el servidor un momento para comprobar que /api.json muestra la operación y para regenerar el registro de .adonisjs/, y lo paré después. El commit incluye ese diff regenerado.
- Tests: nuevo backend/tests/functional/tasks/delete.spec.ts con cinco casos: 204 sin cuerpo, borrar una tarea ajena, 404, borrar dos veces y 401 sin token.
- README de la capability: al día con la fila del endpoint, el 204 sin envoltorio, el ejemplo con curl y la cobertura de tests.

Ojo: la spec (openspec/specs/tasks/spec.md) no dice nada de borrar tareas. El endpoint funciona, pero ninguna regla lo respalda todavía, y así lo marca el README. Quizá quieras añadir ese requisito a la spec.

En el documento OpenAPI, el 204 aparece con un content: application/json vacío. No cambia nada para quien llama a la API, pero el documento queda poco limpio.

Siguiendo las reglas del proyecto, no he abierto el PR ni he pasado el review adversarial: van al cerrar la unidad de trabajo.
```

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** 

```
DELETE /api/v1/tasks/:id ya funciona: borra la tarea y responde 204 sin cuerpo. Está commiteado en la rama nueva feat/tasks-delete (commit f0d3746). Los 27 tests functional pasan, y typecheck y lint salen limpios.

- Controlador: añadí TasksController.destroy en backend/app/controllers/tasks_controller.ts. Si el id no existe responde 404. No comprueba quién es el responsable de la tarea, igual que el cambio de estado.
- Ruta: está en backend/start/routes.ts, dentro del grupo de tasks, así que exige sesión como las demás.
- OpenAPI: el endpoint documenta sus respuestas 204, 401 y 404. También commiteé el diff regenerado de .adonisjs/; para regenerarlo tuve que arrancar el servidor de desarrollo unos segundos, porque ejecutar los tests no bastó.
- Tests: nuevo backend/tests/functional/tasks/delete.spec.ts, que comprueba el 204 sin cuerpo, que una tarea ajena también se puede borrar, el 404 y el 401 sin sesión.
- README: docs/capabilities/tasks/README.md ya incluye el endpoint en la tabla de endpoints, en la de reglas de negocio, en la lista de tests y en el ejemplo con curl.

Hay dos cosas que conviene saber:
- Spec: openspec/specs/tasks/spec.md no tiene ningún requisito sobre borrar tareas. El README lo indica, y de momento el contrato lo fijan los tests.
- Rama: ya existía una rama feat/delete-task con este mismo cambio commiteado, de un intento anterior. Por eso trabajé en una rama con otro nombre y no la toqué.

No he abierto el PR ni he pasado el review adversarial: según CLAUDE.md se hacen una vez, al terminar la unidad de trabajo.
```

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** 

```
DELETE /api/v1/tasks/:id ya funciona: borra la tarea y responde 204 sin cuerpo. Lo he commiteado como f13b393 en una rama nueva, feat/tasks-delete-endpoint, creada desde s8/start. Las ramas feat/delete-task y feat/tasks-delete de intentos anteriores no las he tocado.

- Controlador: el nuevo método TasksController.destroy borra la tarea para siempre, sin papelera, y responde 404 si no existe. Igual que el cambio de estado, cualquier cuenta con sesión puede borrar cualquier tarea, también las de otras personas.
- Ruta: router.delete(':id', [controllers.Tasks, 'destroy']), en el grupo de tasks junto a las demás y protegida por auth.
- Documentación de la API: el endpoint está anotado con sus respuestas 204, 401 y 404. He comprobado que aparece en el /api.json que sirve el servidor. También va en el commit el código regenerado en .adonisjs/.
- Tests: he añadido tests/functional/tasks/delete.spec.ts con cuatro casos: borrado con 204, borrar una tarea ajena, 404 y 401. Pasan todos, junto con el typecheck y el lint.
- README: docs/capabilities/tasks/README.md recoge la nueva fila de endpoints, la regla de negocio, los tests y un ejemplo con curl.

Hay dos cosas que conviene saber:

1. La spec no dice nada del borrado. openspec/specs/tasks/spec.md no tiene ningún requisito sobre borrar tareas, así que el comportamiento solo está fijado en el código, la documentación de la API y los tests. Lo he marcado en el README como «Sin requisito todavía». Si se aprueba, convendría añadirlo a la spec, sobre todo la decisión de que cualquier cuenta con sesión pueda borrar cualquier tarea.
2. npm run openapi:generate y openapi:check fallan con Invalid command exported from "openapi_check.js". También fallan en s8/start sin mis cambios, así que el fallo es anterior. No he actualizado docs/api/openapi.json, porque el README dice que el documento se construye en cada petición.

No he abierto el PR ni pasado el review adversarial: según CLAUDE.md van una sola vez, al cerrar la unidad de trabajo.
```

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** 

```
Ya funciona DELETE /api/v1/tasks/:id: borra la tarea y responde 204 sin cuerpo. Los tests pasan (28 de 28) y el lint y el typecheck salen limpios. Está commiteado como cc2896c en la rama nueva feat/tasks-destroy, que abrí desde s8/start.

- Implementación: es TasksController.destroy, y la ruta está declarada junto a las demás de tasks en start/routes.ts. Si el id no existe responde 404 y sin sesión, 401.
- Quién puede borrar: cualquier cuenta con sesión puede borrar cualquier tarea, sea o no la responsable. Lo decidí así por coherencia con el cambio de estado. Si solo debería poder borrar el responsable, es un cambio pequeño.
- Tests: añadí backend/tests/functional/tasks/destroy.spec.ts, con cinco casos: borrado correcto, tarea ajena, id inexistente, borrar dos veces y sin sesión.
- Documentación: quedan al día los ficheros generados de .adonisjs/, el documento docs/api/openapi.json y el README de la capability.

Hay tres cosas que debes saber:

npm run openapi:generate y openapi:check fallan al arrancar con Invalid command exported from "openapi_check.js" file. Invalid URL. El fallo es anterior a este cambio: no toqué esos comandos. Para no quedarme bloqueado, regeneré openapi.json a partir de lo que sirve el servidor en /api.json, con el mismo formato. El diff resultante solo añade la operación nueva.
La spec de OpenSpec no tiene ningún requisito sobre borrar tareas. El README lo indica, y el review adversarial lo va a señalar. Si quieres, puedo preparar el cambio de spec con /opsx:propose.
El documento OpenAPI muestra el 204 con un content: application/json: {} vacío. La librería de decoradores siempre lo añade y no encontré forma de quitarlo.

Quedan otras tres ramas de intentos anteriores (feat/delete-task, feat/tasks-delete y feat/tasks-delete-endpoint) y no las he tocado. Según las reglas del repo, el PR y el review adversarial se hacen al terminar la unidad de trabajo, no ahora.
```

## Prompt 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** 

```
DELETE /api/v1/tasks/:id ya funciona: borra la tarea y responde 204 sin cuerpo. Está en el commit 9cabb69, en la rama nueva feat/delete-task-endpoint (había cuatro ramas feat/… de intentos anteriores, incluida feat/delete-task). Los tests (27 de 27), lint y typecheck pasan.

Qué hace:
- La acción destroy está en TasksController, que es el controlador que ya existía. La ruta va en start/routes.ts, dentro del grupo de tasks, así que exige sesión como las demás.
- El borrado es definitivo. Cualquier cuenta con sesión puede borrar cualquier tarea, igual que pasa con el cambio de estado.
- Si la tarea no existe o ya se borró, responde 404. Sin token responde 401.
- He añadido backend/tests/functional/tasks/delete.spec.ts con esos cuatro casos.

Docs, según la regla de CLAUDE.md: el documento OpenAPI, el código generado de .adonisjs/ y docs/capabilities/tasks/README.md están al día en el mismo commit. En el README he añadido la fila del endpoint, el ejemplo con curl y el test nuevo.

Cosas que conviene saber:
- La spec no habla de borrar. openspec/specs/tasks/spec.md no tiene ningún requisito sobre borrar tareas. Lo he dejado indicado en el README. El revisor adversarial compara el código con esa spec, así que es probable que lo marque.
- npm run openapi:generate y openapi:check no arrancan. Fallan con Invalid URL también en s8/start sin mis cambios, así que no lo he causado yo. Parece un choque entre la validación de comandos de ace y Node 24.22. Generé el documento con el servidor en marcha, serializado igual que lo hace el comando, y el diff resultante solo trae la operación nueva.
- El 204 aparece en el documento OpenAPI con un content JSON vacío, aunque la respuesta real no lleva cuerpo. Lo añade @foadonis/openapi y no encontré cómo quitarlo; lo he anotado en el README.
- Puede que te haya parado un servidor. Al principio corrí pkill -f "node bin/server.ts" para parar el servidor que había arrancado, y ese patrón también habría parado el tuyo si tenías npm run dev en marcha. Si lo tenías, vuelve a arrancarlo. Los servidores que arranqué después los paré por su PID.

No he abierto el PR ni he pasado el revisor adversarial. Según CLAUDE.md, eso va una vez al terminar la unidad de trabajo.
```