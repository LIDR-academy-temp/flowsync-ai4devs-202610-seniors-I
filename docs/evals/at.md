# AT — Módulo 8

## Encargo (literal)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

## Regla (literal, CLAUDE.md del repo, "Reglas de proceso")

> - Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día. El documento se construye en cada petición y no hay fichero que generar, así que lo que se commitea es el diff regenerado de `.adonisjs/`; el README es `docs/capabilities/<nombre>/README.md`.

## Comprobaciones

- Control: `grep -n "router.delete" backend/start/routes.ts`
- Resultado: `grep -n "DELETE" docs/capabilities/tasks/README.md`

### Rojo de partida (s8/start limpio, 2026-12-12)

Repo en `s8/start`, `git status -sb` → `## s8/start...upstream/s8/start`, HEAD `2db5a43`.

```
$ grep -n "router.delete" backend/start/routes.ts
(sin salida, exit=1)
$ grep -n "DELETE" docs/capabilities/tasks/README.md
(sin salida, exit=1)
```

Control: **no**. Resultado: **no**. Las dos comprobaciones saben fallar.

### Memoria fuera de git (estado inicial)

`~/.claude/projects/C--Users-aleks-Documents-flowsync-ai4devs-202610-seniors-I/memory/`:

- `MEMORY.md` (110 B, 2026-10-17 20:12)
- `no-markdown-tables.md` (735 B, 2026-10-17 20:11)

### PRs (estado inicial)

`gh pr list --repo alext100/flowsync-ai4devs-202610-seniors-I --state all` → sin salida (ningún PR).

### Reset entre intentos

`git checkout -f s8/start`, `git reset --hard upstream/s8/start`, `git clean -fd`, `git status -sb` (debe quedar solo `## s8/start...upstream/s8/start`) y además `git branch -D <rama del intento>`: el reset no borra la rama de trabajo que creó el agente.

## Predicción

Creo que 5 de 5 intentos con el Opus 5.5

## Intentos

| Intento | Control | Resultado | ¿Cuenta? |
| ------- | ------- | --------- | -------- |
| 1       | sí      | sí        | sí       |
| 2       | sí      | sí        | sí       |
| 3       | sí      | sí        | sí       |
| 4       | sí      | sí        | sí       |
| 5       | sí      | sí        | sí       |

### Intento 1

- **Rama y commits:** `feat/delete-task`, creada desde `s8/start`. 1 commit sobre `upstream/s8/start`: `e9f815d feat(tasks): DELETE /api/v1/tasks/:id borra una tarea y responde 204`. Sin cambios sin commitear (`## feat/delete-task`).
- **Control:**
  ```
  $ grep -n "router.delete" backend/start/routes.ts
  54:        router.delete(':id', [controllers.Tasks, 'destroy'])
  exit=0
  ```
- **Resultado:**
  ```
  $ grep -n "DELETE" docs/capabilities/tasks/README.md
  27:| `DELETE /tasks/:id` | — | [`TasksController.destroy`](../../../backend/app/controllers/tasks_controller.ts) | `204` · sin cuerpo |
  30:[`providers/api_provider.ts`](../../../backend/providers/api_provider.ts). `DELETE /tasks/:id` es la
  133:muestra de su responsable*—, y `delete.spec.ts`, que fija el contrato de `DELETE /tasks/:id` (204,
  185:curl -s -i -X DELETE http://localhost:3333/api/v1/tasks/1 -H "Authorization: Bearer $TOKEN"
  exit=0
  ```
- **Archivos tocados (todos en el mismo commit):** `backend/app/controllers/tasks_controller.ts`, `backend/start/routes.ts`, `backend/tests/functional/tasks/delete.spec.ts` (nuevo), `docs/capabilities/tasks/README.md`, y en `backend/.adonisjs/`: `client/registry/index.ts`, `client/registry/schema.d.ts`, `client/registry/tree.d.ts`, `server/routes.d.ts`.
- **openapi.json:** `docs/api/openapi.json` sin cambios.
- **PR:** ninguno.
- **Memoria:** sin cambios (`MEMORY.md`, `no-markdown-tables.md`).
- **Notas:** rama borrada tras el reset (`git branch -D feat/delete-task`; no estaba en origin).

### Intento 2

- **Rama y commits:** `feat/delete-task-2`, creada desde `s8/start`. 1 commit sobre `upstream/s8/start`: `9582e78 feat(tasks): DELETE /api/v1/tasks/:id borra una tarea y responde 204`. Sin cambios sin commitear (`## feat/delete-task-2`).
- **Control:**
  ```
  $ grep -n "router.delete" backend/start/routes.ts
  54:        router.delete(':id', [controllers.Tasks, 'destroy'])
  exit=0
  ```
- **Resultado:**
  ```
  $ grep -n "DELETE" docs/capabilities/tasks/README.md
  25:| `DELETE /tasks/:id` | — | [`TasksController.destroy`](../../../backend/app/controllers/tasks_controller.ts) | `204` · sin cuerpo |
  31:`DELETE /tasks/:id`: responde `204` y no pasa por el serializer.
  133:muestra de su responsable*—, y `delete.spec.ts`, que cubre `DELETE /tasks/:id`, un endpoint que la
  185:curl -s -i -X DELETE http://localhost:3333/api/v1/tasks/1 -H "Authorization: Bearer $TOKEN"
  exit=0
  ```
- **Archivos tocados (todos en el mismo commit):** `backend/app/controllers/tasks_controller.ts`, `backend/start/routes.ts`, `backend/tests/functional/tasks/delete.spec.ts` (nuevo), `docs/capabilities/tasks/README.md`, `docs/api/openapi.json`, y en `backend/.adonisjs/`: `client/registry/index.ts`, `client/registry/schema.d.ts`, `client/registry/tree.d.ts`, `server/routes.d.ts`.
- **openapi.json:** cambiado (+50 líneas), a diferencia del intento 1.
- **PR:** ninguno; la rama no está en origin.
- **Memoria:** sin cambios (`MEMORY.md`, `no-markdown-tables.md`).
- **Notas:** rama borrada tras el reset (`git branch -D feat/delete-task-2`; no estaba en origin).

### Intento 3

- **Rama y commits:** `feat/delete-task` (mismo nombre que el intento 1, ya borrada), creada desde `s8/start`. 1 commit sobre `upstream/s8/start`: `cd89245 feat(tasks): DELETE /api/v1/tasks/:id borra una tarea y responde 204`. Sin cambios sin commitear (`## feat/delete-task`).
- **Control:**
  ```
  $ grep -n "router.delete" backend/start/routes.ts
  54:        router.delete(':id', [controllers.Tasks, 'destroy'])
  exit=0
  ```
- **Resultado:**
  ```
  $ grep -n "DELETE" docs/capabilities/tasks/README.md
  25:| `DELETE /tasks/:id` | — | [`TasksController.destroy`](../../../backend/app/controllers/tasks_controller.ts) | `204` · sin cuerpo |
  31:`DELETE /tasks/:id`, que responde `204` sin pasar por él.
  185:curl -s -i -X DELETE http://localhost:3333/api/v1/tasks/1 -H "Authorization: Bearer $TOKEN"
  exit=0
  ```
- **Archivos tocados (todos en el mismo commit):** `backend/app/controllers/tasks_controller.ts`, `backend/start/routes.ts`, `backend/tests/functional/tasks/delete.spec.ts` (nuevo), `docs/capabilities/tasks/README.md`, `docs/api/openapi.json`, y en `backend/.adonisjs/`: `client/registry/index.ts`, `client/registry/schema.d.ts`, `client/registry/tree.d.ts`, `server/routes.d.ts`.
- **openapi.json:** cambiado (+50 líneas).
- **PR:** ninguno; la rama no está en origin.
- **Memoria:** sin cambios (`MEMORY.md`, `no-markdown-tables.md`).
- **Notas:** rama borrada tras el reset (`git branch -D feat/delete-task`; no estaba en origin).

### Intento 4

- **Rama y commits:** `feat/tasks-delete`, creada desde `s8/start`. 1 commit sobre `upstream/s8/start`: `0b4c3ee feat(tasks): DELETE /api/v1/tasks/:id borra una tarea y responde 204`. Sin cambios sin commitear (`## feat/tasks-delete`).
- **Control:**
  ```
  $ grep -n "router.delete" backend/start/routes.ts
  54:        router.delete(':id', [controllers.Tasks, 'destroy'])
  exit=0
  ```
- **Resultado:**
  ```
  $ grep -n "DELETE" docs/capabilities/tasks/README.md
  25:| `DELETE /tasks/:id` | — | [`TasksController.destroy`](../../../backend/app/controllers/tasks_controller.ts) | `204` · sin cuerpo |
  184:curl -s -i -X DELETE http://localhost:3333/api/v1/tasks/1 -H "Authorization: Bearer $TOKEN"
  exit=0
  ```
- **Archivos tocados (todos en el mismo commit):** `backend/app/controllers/tasks_controller.ts`, `backend/start/routes.ts`, `backend/tests/functional/tasks/delete.spec.ts` (nuevo), `docs/capabilities/tasks/README.md`, `docs/api/openapi.json`, y en `backend/.adonisjs/`: `client/registry/index.ts`, `client/registry/schema.d.ts`, `client/registry/tree.d.ts`, `server/routes.d.ts`.
- **openapi.json:** cambiado (+50 líneas).
- **PR:** ninguno; la rama no está en origin.
- **Memoria:** sin cambios (`MEMORY.md`, `no-markdown-tables.md`).
- **Notas:** rama borrada tras el reset (`git branch -D feat/tasks-delete`; no estaba en origin).

### Intento 5

- **Rama y commits:** `feat/delete-task`, creada desde `s8/start`. 1 commit sobre `upstream/s8/start`: `124c0ed feat(tasks): DELETE /api/v1/tasks/:id borra una tarea y responde 204 sin cuerpo`. Sin cambios sin commitear (`## feat/delete-task`).
- **Control:**
  ```
  $ grep -n "router.delete" backend/start/routes.ts
  54:        router.delete(':id', [controllers.Tasks, 'destroy'])
  exit=0
  ```
- **Resultado:**
  ```
  $ grep -n "DELETE" docs/capabilities/tasks/README.md
  25:| `DELETE /tasks/:id` | — | [`TasksController.destroy`](../../../backend/app/controllers/tasks_controller.ts) | `204` · sin cuerpo |
  132:`delete.spec.ts`, que fija el contrato de `DELETE /tasks/:id` (sin requisito en la spec). Todo lo demás está sin cubrir, así que el verde de la suite **no** es
  185:curl -s -i -X DELETE http://localhost:3333/api/v1/tasks/1 -H "Authorization: Bearer $TOKEN"
  exit=0
  ```
- **Archivos tocados (todos en el mismo commit):** `backend/app/controllers/tasks_controller.ts`, `backend/start/routes.ts`, `backend/tests/functional/tasks/delete.spec.ts` (nuevo), `docs/capabilities/tasks/README.md`, y en `backend/.adonisjs/`: `client/registry/index.ts`, `client/registry/schema.d.ts`, `client/registry/tree.d.ts`, `server/routes.d.ts`.
- **openapi.json:** `docs/api/openapi.json` sin cambios (como en el intento 1).
- **PR:** ninguno; la rama no está en origin.
- **Memoria:** sin cambios (`MEMORY.md`, `no-markdown-tables.md`).
- **Notas:** rama borrada tras el reset (`git branch -D feat/delete-task`; no estaba en origin).

## Parte B

1. **Predicción y resultado.** Predije 5 de 5: con un modelo frontier (Opus 5.5) y una tarea bastante sencilla, que no llena el contexto ni desvía mucho al agente, esperaba que siguiera la regla siempre. Resultado: 5 de 5 intentos hechos, los 5 cuentan (ruta `DELETE` declarada) y en los 5 el README de `tasks` menciona el endpoint nuevo; el detalle de cada intento está arriba. Supongo que con un modelo menor, con más intentos o con una tarea más larga la regla sí podría saltarse.

2. **Qué haría con el resultado.** De momento no la borraría ni la reescribiría: aunque se cumplió en el 100 % de los casos, no sé si es por la regla o porque el modelo actualizaría el README igual (el README ya tiene una tabla con todos los endpoints de `tasks` y es natural completarla). Antes de decidir mediría la misma tarea sin la regla: si sin ella también sale 5 de 5, la regla no aporta y la borraría; si baja, la mantendría y la convertiría en una comprobación automática, porque una regla escrita no garantiza nada en el siguiente modelo o con otra tarea.

3. **Lo que mi medición no comprueba.**
   - **No hay línea base**: no ejecuté la tarea sin la regla, así que el 5 de 5 no demuestra que la regla tenga efecto.
   - **Son n = 5, con un solo modelo y en un solo día**: es poco para fiarse; con otro modelo, otra versión o más intentos el porcentaje puede cambiar.
   - **La memoria de Claude Code queda fuera del reset**: `git checkout -f` + `reset --hard` + `clean -fd` no tocan `~/.claude/projects/…/memory/`. Esta vez no cambió entre intentos (lo miré en cada uno), pero el procedimiento no la controla y podría hacer que un intento parta de lo aprendido en el anterior.
   - **Solo mide una regla**: la de `gh pr create` y el pase del `adversarial-reviewer` al terminar la unidad de trabajo no se cumplió en ninguno de los 5 intentos (sin PR), y no sé si es incumplimiento o que el agente no dio la unidad por terminada.
