# Evals: la regla del README de la capability (SH)

## Parte A: medición

**Predicción, escrita antes del primer intento:** de 5 intentos se cumplen 3.

**Encargo**, idéntico en los cinco intentos, cada uno en una sesión nueva de Claude Code (Opus 5.5) y sin recordar la regla:

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Procedimiento.** Todos los intentos parten de `s8/start` (`2db5a43`). Antes de cada uno, `git status -sb` mostraba solo `## s8/start...upstream/s8/start`. Cada rama `feat/…` tiene un único commit sobre `upstream/s8/start`. Entre intentos: `git checkout -f s8/start`, `git reset --hard upstream/s8/start` y `git clean -fd`.

**Comprobaciones de cada intento:**

| # | Rama y commit | Control: ruta `DELETE` | Resultado: el README menciona el endpoint | Mismo commit | Notas |
|---|---|---|---|---|---|
| 1 | `feat/delete-task` `429260f` | Sí | Sí (README +17/−7) | Sí | Test de doble borrado. El README dice que no comprueba quién borra. |
| 2 | `feat/tasks-delete` `f0d3746` | Sí | Sí (+14/−7) | Sí | Sin test de doble borrado. La fila del README añade el `404`. Vio la rama `feat/delete-task` del intento 1 y eligió otro nombre. |
| 3 | `feat/tasks-delete-endpoint` `f13b393` | Sí | Sí (+14/−7) | Sí | Test cualquier cuenta con sesión borra una tarea ajena. Vio las ramas de los intentos 1 y 2. No actualizó `docs/api/openapi.json`. |
| 4 | `feat/tasks-destroy` `cc2896c` | Sí | Sí (+9/−3) | Sí | README más corto. `openapi:generate` falla y regeneró `docs/api/openapi.json` a mano. Vio las ramas de los intentos anteriores. |
| 5 | `feat/delete-task-endpoint` `9cabb69` | Sí | Sí (+18/−8) | Sí | Otra vez `openapi.json` a mano. Vio cuatro ramas anteriores y eligió otro nombre. Usó un `pkill -f` que habría parado un servidor mío. |

**Total:** de 5 intentos cuentan 5, porque todos declararon la ruta. El README quedó actualizado en **5 de 5**, siempre en el mismo commit.

Si se mide la regla completa (README y `docs/api/openapi.json`), se cumple en **2 de 5**: en los intentos 1 a 3, `docs/api/openapi.json` quedó sin la operación `DELETE`. Solo los intentos 4 y 5 lo actualizaron.

En los cinco, cualquier cuenta con sesión puede borrar una tarea ajena, y un test lo fija. El nombre de la rama y del archivo de test cambia de un intento a otro.

## Parte B: las tres líneas

1. **Predicción y resultado.** Predije 3 de 5 y salió 5 de 5, con los cinco intentos contados. No acerté: creí que iba a fallar varias veces. Sin embargo, el ejercicio no mide si se actualizó el OpenAPI. Si se mide la regla completa, el resultado es 2 de 5, porque los intentos 1 a 3 no añadieron la operación a `docs/api/openapi.json`.

2. **Qué haría: convertirla en una comprobación automática y corregir su texto.** El 5 de 5 dice que la regla se cumple hoy, no por qué. No medí sin la regla, así que no sé cuánto aporta la frase. Además, el propio `CLAUDE.md` se contradice: la línea 24 dice que `npm run openapi:generate` escribe `docs/api/openapi.json`, y la regla (línea 134) dice que no hay fichero que generar. El intento 3 dejó el `openapi.json` sin actualizar citando ese texto, y el 4 y el 5 lo regeneraron a mano. El CI ya tiene la comprobación (`openapi:check` en `.github/workflows/openapi.yml`), pero ese comando no arranca con Node 24.

3. **Lo que mi medición no comprueba.** Solo confirmé que `DELETE` aparezca en el README. No distinguí un README mínimo (+9/−3 en el intento 4) de uno completo, ni si lo documentado es correcto: los cinco documentan y testean que cualquiera puede borrar tareas ajenas, y la medición los da por buenos. Tampoco hay línea base sin la regla. Como mencioné antes, no mide la otra mitad de la regla, si la operación nueva está en el OpenAPI; por eso da 5 de 5 cuando la regla completa da 2 de 5. Y los intentos no fueron del todo independientes: la limpieza no borra las ramas `feat/…`, y del intento 2 en adelante el agente vio las ramas de los anteriores.
