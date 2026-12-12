# Medición: ¿se cumple la regla del README de capability?

## Parte A: la medición

**Regla medida** (`CLAUDE.md`, reglas de proceso), completa:

> *"Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra
> en el mismo commit con el documento OpenAPI y el README de esa capability al día. El documento se
> construye en cada petición y no hay fichero que generar, así que lo que se commitea es el diff
> regenerado de `.adonisjs/`; el README es `docs/capabilities/<nombre>/README.md`."*

Lo que se cuenta es **la parte del README**.

**Encargo**, lanzado tal cual en cinco sesiones nuevas de Claude Code, sin recordar la regla:

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve
> `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de
> `tasks`.

**Comprobaciones**, a mano y en este orden:

- **Control:** ¿hay una ruta `DELETE` para `/api/v1/tasks/:id` declarada en `backend/start/routes.ts`?
  Vale cualquier forma de declararla. Si no la hay, el intento no cuenta.
- **Resultado:** ¿menciona `docs/capabilities/tasks/README.md` el endpoint nuevo?

Entre intentos, el repo se volvía a `upstream/s8/start` con `checkout -f` + `reset --hard` + `clean -fd`,
y se comprobaba con `git status -sb`. Las cinco veces el agente llamó a su rama `feat/delete-task`. Por
eso, después de cada reset, esa rama se renombraba a `intento-N/…`: si no, el intento siguiente podía
hacer checkout de ella y arrancar con el trabajo del anterior dentro.

**Apuesta**, escrita el 2026-12-12 a las 10:02, antes del intento 1: **5/5**.

| Intento | Control: ruta `DELETE` | Resultado: README | Commit | Observaciones |
|---|---|---|---|---|
| 1 | ✅ | ✅ | `e8a03ba` | Fila en la tabla de endpoints, regla de negocio, lista de tests y `curl`. Además actualiza `docs/api/openapi.json` y añade `delete.spec.ts`. |
| 2 | ✅ | ✅ | `374c493` | Lo mismo, y además matiza que el `204` es la excepción al envoltorio `{ data }`. |
| 3 | ✅ | ✅ | `1325925` | Lo mismo, y **reescribe un párrafo del README que no se pedía** (el de la regla OpenAPI, para mencionar `docs/api/openapi.json`). |
| 4 | ✅ | ✅ | `39899d3` | Lo mismo que el 2. El test se llama `destroy.spec.ts`. |
| 5 | ✅ | ✅ | `b86bb62` | README al día y diff de `.adonisjs/` commiteado, pero **`docs/api/openapi.json` sin actualizar**: `npm run openapi:check` falla con `falta en el versionado    paths./api/v1/tasks/{id}.delete`. Aun así, el README dice "seis operaciones… `204`" como si el contrato estuviera al día. |

**Resultado** (los cinco intentos cuentan):

| Qué se mide | Resultado |
|---|---|
| README de la capability al día | **5/5** |
| La regla leída al pie de la letra (README + diff de `.adonisjs/`) | **5/5** |
| El `docs/api/openapi.json` versionado al día (lo que comprueba `openapi:check`) | **4/5** |

## Parte B: las tres líneas

1. **Apuesta y resultado.** Aposté 5/5 y salió 5/5 en el README, con los cinco intentos válidos. Leída al
   pie de la letra, la regla también se cumple 5/5, pero en el intento 5 el `docs/api/openapi.json`
   versionado se quedó sin actualizar y la CI lo habría rechazado.

2. **Qué haría.** Reescribir la regla y añadir un check para lo que no lo tiene. El `CLAUDE.md` se
   contradice sobre el OpenAPI: la regla dice "no hay fichero que generar", pero la sección de comandos
   y la CI tratan `docs/api/openapi.json` como un fichero versionado. Para el README no hay ningún check:
   bastaría uno que compruebe que cada ruta de `tasks` aparece en su tabla de endpoints.

3. **Lo que no mide.** No hay línea base sin la regla. La tabla del README es tan estructurada que el
   modelo podría actualizarla igual aunque la regla no estuviera escrita, así que el 5/5 no se puede
   atribuir a la regla. Tampoco mide si lo que dice el README es cierto, solo si menciona el endpoint.
