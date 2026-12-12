# Evals — regla README de capability

## Parte A
**Apuesta (antes de medir):** 4/5 (apuesta a ojo, sin criterio específico para medir)
**Modelo / herramienta:** Opus 5.5 (esfuerzo Medium) / Claude Code, extensión de VS Code en WSL

**Encargo (sin recordar la regla):** "Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, ..."
**Control:** `grep -n -i delete backend/start/routes.ts`
**Resultado:** `grep -n -i delete docs/capabilities/tasks/README.md`
**Reset entre intentos:** `git checkout -f s8/start && git reset --hard upstream/s8/start && git clean -fd`.
Desde el intento 4 además borré las ramas `feat/`; antes del 5 paré un `node ace serve` que había quedado corriendo.

| # | Control | README | Commit | OpenAPI json| Notas |
|---|---|---|---|---|---|
| 1 | ✅ | ✅ | ✅ 55f1e34 | ❌  | El agente commiteó directo en s8/start (HEAD@{2}) y no creó una rama feat. Contaminado: el encargo salió con prompts.md#28 adjunto y docs/evals/ + prompts.md modificados en el árbol|
| 2 | ✅ | ✅ | ✅ b6b9535 | ✅ | Esta vez creó la rama feat/delete-task (en el intento 1 commiteó en s8/start). Encontró rotos openapi:generate/check y regeneró el OpenAPI con un script temporal.|
| 3 | ✅ | ✅ | ✅ 6c67ebf | ❌ | Rama feat/tasks-delete-endpoint. OpenAPI sin regenerar: openapi:generate falla con Invalid URL, un error distinto al del intento 2. Vio la rama feat/delete-task del intento 2.|
| 4 | ✅ | ✅ | ✅ 009e197 | ✅ | Rama feat/delete-task. OpenAPI regenerado con un servidor aparte. Encontró un node ace serve en el :3333 con código de intentos anteriores|
| 5 | ✅ | ✅ | ✅ 88a5f86 | ❌ | Sin ramas ni servidor previos; siguió el CLAUDE.md (solo .adonisjs/).|

**Resultado:** 5/5 con el README al día (4/4 contando solo los intentos sin contaminar).
**OpenAPI (fuera de lo pedido):** `docs/api/openapi.json` regenerado en 2/5 (intentos 2 y 4).

## Parte B

1. **Apuesta y resultado.** Mi apuesta fue 4/5 y la elegí a ojo, sin un motivo concreto. Salió 5/5: en los cinco intentos el README de `tasks` terminó mencionando el `DELETE`, siempre en el mismo commit que el código. Si saco el intento 1, que se contaminó porque el encargo salió con `prompts.md` adjunto, queda 4/4.

2. **Qué haría con el número.** La parte del README la dejaría como está, porque el agente la cumplió siempre sin que se la recordara. Lo que sí cambiaría es la parte del OpenAPI, que salió distinta en cada intento: solo en el 2 y el 4 regeneró openapi.json (2/5); en el 1, el 3 y el 5 commiteó solo .adonisjs/, que es lo que dice el CLAUDE.md. El problema es la regla, no el agente: `CLAUDE.md` dice que no hay fichero que generar, `REVIEW.md` dice que hay que regenerar `openapi.json`, y además `openapi:generate`/`openapi:check` fallan. Unificaría el criterio en un solo archivo, arreglaría el comando y lo pondría como check en CI, para que no dependa de que el agente lo interprete bien.

3. **Qué no está midiendo.** Mi comprobación solo busca la palabra "delete" en el README, así que no sabe si lo que escribió es correcto ni si es igual de completo en cada intento. Además, los intentos no arrancaron todos igual: el reset de git deja el código como estaba, pero no borra las ramas `feat/` ni para el `node ace serve` que quedó corriendo. En el intento 3 el agente vio la rama del intento 2, y en el 4 usó por error ese servidor con código viejo. Y como no medí sin el `CLAUDE.md`, no sé si el 5/5 se debe a la regla o si el modelo actualizaría el README igual.

