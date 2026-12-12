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

1. **Apuesta y resultado.** Aposté 5/5 y salió 5/5 en el README, con los cinco intentos válidos. Leída
   al pie de la letra, la regla completa también sale 5/5. Pero el intento 5 dejó sin actualizar
   `docs/api/openapi.json`, que es lo que comprueba la CI, así que "la regla se cumple" depende de qué
   lectura de la regla se use.

2. **Qué haría con el número.** Reescribiría la regla y convertiría en algo ejecutable la parte que
   todavía no lo es.
   - **Reescribirla:** el `CLAUDE.md` se contradice a sí mismo. La regla dice que el OpenAPI "no tiene
     fichero que generar", mientras que la sección de comandos del mismo archivo y la CI
     (`.github/workflows/openapi.yml`, que ejecuta `openapi:check` en cada PR) tratan
     `docs/api/openapi.json` como un fichero versionado que hay que regenerar. Con dos versiones de la
     regla, el agente tiene permiso para seguir cualquiera de las dos, y en el intento 5 siguió la que
     no pide regenerar el fichero.
   - **Hacerla ejecutable:** la mitad del OpenAPI ya está en la CI, pero solo salta al abrir el PR, no
     durante la sesión del agente. Un hook local que ejecute `openapi:check` antes de commitear cerraría
     ese hueco. Para el README no hay ningún check. Uno mínimo comprobaría que cada ruta de
     `start/routes.ts` del grupo `tasks` aparece en la tabla de endpoints del README.
   - Un 5/5 en una muestra de cinco no demuestra que la regla sea fiable: solo dice que todavía no la
     he visto fallar.

3. **Lo que mi medición no mide.**
   - **Qué regla se aplica:** la casilla del README no vio que la propia regla es ambigua. El intento 5
     cumple la regla escrita y aun así rompe la CI, y eso solo apareció al mirar más allá de las dos
     casillas.
   - **Calidad:** la casilla solo mira si el README *menciona* el endpoint, no si lo que dice es cierto.
     En el intento 5, el README afirma que el contrato está al día y el `openapi.json` versionado lo
     contradice.
   - **Ediciones de más:** no detecta cambios que nadie pidió, como el párrafo reescrito en el intento 3.
   - **Línea base:** no hay comparación sin la regla en el `CLAUDE.md`. Este README tiene una tabla de
     endpoints muy estructurada, y es posible que el modelo la actualice igual aunque la regla no
     estuviera escrita. Sin esa línea base, el 5/5 no se puede atribuir a la regla.
