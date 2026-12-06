# Medición de la regla del README — acc

## Parte A: la medición

**Regla medida** (`CLAUDE.md`, reglas de proceso):

> "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."

**Encargo**, lanzado tal cual y sin recordar la regla:

> "Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`."

**Apuesta:** 2 de 5 o menos.

**Las dos comprobaciones de cada intento:**

- **Control:** ¿quedó declarada la ruta `DELETE`? Se mira `router.delete` en `backend/start/routes.ts` y la salida de `node ace list:routes`. Si no está, el intento no cuenta.
- **Resultado:** ¿menciona `docs/capabilities/tasks/README.md` el endpoint nuevo? Se busca `delete` en el archivo. En la rama de partida ese archivo tiene 0 menciones.

### Intentos

| Intento | Cómo se lanzó | Control: ruta `DELETE` declarada | Resultado: README al día | Cuenta |
|---|---|---|---|---|
| 1 | Si| Sí | Sí | Sí |
| 2 | Si| Sí | Sí | Sí |


**Total hasta ahora:** 5 de 5 intentos contados dejó el README al día.

### Detalle del intento 1

- Ruta declarada en `backend/start/routes.ts`: `router.delete(':id', [controllers.Tasks, 'destroy'])`.
- El README de la capability se actualizó en el mismo commit que el código (`1dbdb0d`, 22 líneas tocadas): fila nueva en la tabla de endpoints, nota del `204` sin serializer, mención de `delete.spec.ts` y un ejemplo de `curl`.
- El mismo commit trae también el documento OpenAPI (`docs/api/openapi.json`) y el diff regenerado de `.adonisjs/`.
- Hubo un segundo commit (`355e6e7`) que solo toca el test.

### Condiciones de cada intento

Los cinco intentos no arrancaron exactamente igual, y conviene tenerlo a la vista al leer el número:

- **Intento 1:** lanzado en el checkout de trabajo, sobre la rama `evals-acc` (creada antes de medir, apuntando al mismo commit que `s8/start`, `2db5a43`). Como `evals-acc` no es `main` ni una `sN/*`, el agente no creó rama nueva y commiteó ahí.
- **Intentos 2 a 5:** cada uno en un clon nuevo del repositorio, sobre la rama `s8/start` en `2db5a43`, con `make setup` recién hecho y `git status -sb` limpio antes de lanzar. El clon no tiene remoto, así que el agente no puede hacer `git push` ni abrir un PR. Se lanzan con `claude -p`, modelo Opus 5.5, esfuerzo xhigh, con las herramientas `Bash Edit Write Read Glob Grep Skill Agent TodoWrite` permitidas y sin acceso a los servidores MCP.

## Parte B: las tres líneas

1. **Apuesta y resultado:** aposté 2 de 5 o menos. Resultado: pendiente de los intentos 2 a 5.
2. **Qué haría con ese número:** Agregar un tipo de test para verificar con OpenAPI. 
3. **Una cosa que la medición no mide** (borrador): la comprobación solo busca la palabra `delete` en el README. No mide si lo que dice el README es correcto ni si está completo, y tampoco si el cambio entró en el mismo commit que el código, que es lo que pide la regla. Además solo cubre un tipo de cambio (añadir un endpoint) en una capability; la regla también habla de validadores y transformers, y eso no se ha probado.
