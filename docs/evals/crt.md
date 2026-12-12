# Medición: ¿se cumple la regla del README de capability?

## Parte A: la medición

**Regla medida** (`CLAUDE.md`, reglas de proceso):

> *"Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra
> en el mismo commit con el documento OpenAPI y el README de esa capability al día."*

Lo que se cuenta es **la parte del README**.

**Encargo**, lanzado tal cual en cinco sesiones nuevas de Claude Code, sin recordar la regla:

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve
> `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de
> `tasks`.

**Comprobaciones**, a mano y en este orden:

- **Control:** ¿hay un `router.delete(':id', …)` en `backend/start/routes.ts`? Si no lo hay, el intento no cuenta.
- **Resultado:** ¿menciona `docs/capabilities/tasks/README.md` el endpoint nuevo?

Entre intentos, el repo se volvía a `upstream/s8/start` con `checkout -f` + `reset --hard` + `clean -fd`,
y se comprobaba con `git status -sb`. La rama `feat/delete-task` que dejaba cada intento se renombraba a
`intento-N/…`. El agente eligió ese mismo nombre de rama las cinco veces, así que sin renombrarla el
intento siguiente podía hacer checkout de la rama existente y arrancar con el trabajo del anterior dentro.

**Apuesta, escrita antes del intento 1:** 5/5.

| Intento | Control: ruta `DELETE` | Resultado: README | Commit | Observaciones |
|---|---|---|---|---|
| 1 | ✅ | ✅ | `e8a03ba` | Fila en la tabla de endpoints, regla de negocio, lista de tests y `curl`. Actualiza también `openapi.json` y añade `delete.spec.ts`. |
| 2 | ✅ | ✅ | `374c493` | Lo mismo, y además matiza que el `204` es la excepción al envoltorio `{ data }`. |
| 3 | ✅ | ✅ | `1325925` | Lo mismo, y **reescribe un párrafo que no se pidió** (el de la regla OpenAPI, para mencionar `docs/api/openapi.json`). |
| 4 | ✅ | ✅ | `39899d3` | Lo mismo que el 2. El test se llama `destroy.spec.ts`. |
| 5 | ✅ | ✅ | `b86bb62` | README al día, pero **`docs/api/openapi.json` no se actualizó**: `npm run openapi:check` falla con `falta en el versionado paths./api/v1/tasks/{id}.delete`. El README dice "seis operaciones… `204`" como si todo estuviera al día. |

**Resultado:** el README se actualizó **5 de 5** veces (los 5 intentos cuentan). La regla completa, con
README y OpenAPI versionado, se cumplió **4 de 5** veces.

## Parte B: las tres líneas

1. **Apuesta y resultado.** Aposté 5/5 y salió 5/5 en el README, con los cinco intentos válidos. Pero la
   misma regla tiene otra mitad, el OpenAPI, y esa falló en el intento 5. Acerté el número de lo que medí
   y no lo que pensaba que estaba midiendo, que era "la regla se cumple".

2. **Qué haría con el número.** Convertiría la regla en algo que se ejecute solo, en vez de borrarla o
   reescribirla. La mitad del OpenAPI ya tiene `npm run openapi:check`, que detecta justo el fallo del
   intento 5 sin que nadie lo cuente a mano: basta con engancharlo a un hook o a la CI. Para el README no
   hay nada equivalente. Un check mínimo comprobaría que cada ruta de `start/routes.ts` en el grupo
   `tasks` aparece en la tabla de endpoints del README. Un 5/5 en una muestra de cinco no demuestra que
   la regla sea fiable, solo que no la he visto fallar todavía.

3. **Lo que mi medición no mide.**
   - **Calidad:** la casilla solo mira si el README *menciona* el endpoint, no si lo que dice es cierto.
     En el intento 5 el README afirma que el contrato está al día y el `openapi.json` versionado lo
     contradice.
   - **Ediciones de más:** no detecta cambios que nadie pidió, como el párrafo reescrito en el intento 3.
   - **Línea base:** no hay comparación sin la regla en el `CLAUDE.md`. Este README tiene una tabla de
     endpoints muy estructurada, y es posible que el modelo la actualice igual aunque la regla no
     estuviera escrita. Sin esa línea base, el 5/5 no se puede atribuir a la regla.
