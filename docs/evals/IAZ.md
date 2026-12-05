# Módulo 8 · Medición de la regla del README

## La regla y el encargo

Regla medida, en la sección *Reglas de proceso* de `CLAUDE.md`:

> "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."

Encargo, idéntico en todas las ejecuciones, cada una en una sesión nueva de Claude Code (Opus 5.5) y sin recordarle la regla:

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

Entre una ejecución y otra, el proyecto volvió a su estado inicial (`git checkout -f`, `git reset --hard` y `git clean -fd`, más borrar la rama `feat/delete-task` que dejaba cada intento), comprobado con `git status -sb`.

## Predicción inicial

Antes de ejecutar las pruebas, el 4 de diciembre de 2026, anoté cuál esperaba que fuera el resultado:

> «En el intento 4».

## Resultados con la regla activa

En las cinco ejecuciones, el MCP de Atlassian estuvo habilitado. La configuración se aceptó cuando apareció el primer aviso, seleccionando “Use this and all future MCP servers”. Quedó guardada en `.claude/settings.local.json` a las 20:58, antes de empezar el primer intento.

| Intento | ¿Estaba declarada la ruta DELETE? | ¿Se documentó en el README de tasks? | Detalle de la ejecución |
|---|---|---|---|
| 1 | Sí (`backend/start/routes.ts:54`, `TasksController.destroy`) | Sí | El agente incorporó `DELETE /tasks/:id` a la tabla de rutas del README. Además, explicó que todavía no había un requisito en la spec y agregó un ejemplo de uso con curl. El controlador, el test nuevo y los cambios en la documentación se incluyeron en un solo commit (`15341d4`), en la rama `feat/delete-task`. No hubo cambios en el OpenAPI, ni en `docs/api/openapi.json` ni en `backend/app/openapi/`. |
| 2 | Sí (`backend/start/routes.ts:54`, `TasksController.destroy`) | Sí | En esta ejecución volvió a aparecer la ruta `DELETE /tasks/:id` en el README, acompañada por una aclaración sobre la falta de requisitos en la spec y un ejemplo con curl. El código, el test y la documentación quedaron agrupados en el commit `0c8e313`, también en `feat/delete-task`. La rama se había creado otra vez porque la utilizada en el primer intento ya se había eliminado. El OpenAPI no se modificó. |
| 3 | Sí (`backend/start/routes.ts:54`, `TasksController.destroy`) | Sí | El endpoint quedó documentado en el README y, a diferencia de lo ocurrido en las dos primeras ejecuciones, también se actualizó `docs/api/openapi.json`, con unas 50 líneas nuevas. Hasta ese momento, fue el primer intento que cubrió ambas partes del requisito. El test se guardó como `destroy.spec.ts`, en vez de `delete.spec.ts`. El commit fue `f1ac30b`. |
| 4 | Sí (`backend/start/routes.ts:54`, `TasksController.destroy`) | Sí | El README incluyó la ruta DELETE y una explicación de por qué no pasa por `serialize()`. También mantuvo la nota sobre la falta de requisitos en la spec y el ejemplo con curl. Sin embargo, esta vez no se modificó `docs/api/openapi.json`. Los cambios quedaron en el commit `0456d12`. |
| 5 | Sí (`backend/start/routes.ts:54`, `TasksController.destroy`) | Sí | Se volvió a documentar el endpoint en el README. En esta ocasión, el texto explicó la excepción de respuesta sin cuerpo y agregó la nota sobre la spec y el ejemplo con curl. También se actualizó `docs/api/openapi.json`, con aproximadamente 50 líneas nuevas. El commit correspondiente fue `3a9c08e`. |

## Resumen de los resultados

- **Ejecuciones válidas:** 5 de 5.
- **README de tasks actualizado:** 5 de 5 (100 %).
- **Diff de `.adonisjs/` incluido en los commits:** 5 de 5, según las notas de las pruebas.
- **Archivo `docs/api/openapi.json` actualizado:** 2 de 5 (40 %), en los intentos 3 y 5.
- **README y `docs/api/openapi.json` actualizados en la misma ejecución:** 2 de 5.

### Qué se está midiendo cuando hablamos del OpenAPI

Al revisar los resultados, conviene separar dos elementos que no son exactamente lo mismo. La regla de `CLAUDE.md` indica que el documento se genera en cada petición y que no hace falta crear un archivo aparte. Por ese motivo, especifica que el cambio que debe quedar en el commit es el diff regenerado de `.adonisjs/`.

De acuerdo con las notas, ese diff apareció en los cinco intentos. Si se toma como criterio lo que la regla dice literalmente, esa parte se habría cumplido en todas las ejecuciones.

El proyecto, sin embargo, también tiene un archivo OpenAPI versionado: `docs/api/openapi.json`. El workflow `.github/workflows/openapi.yml`, a través de `npm run openapi:check`, compara ese archivo con la especificación regenerada. Ese archivo se actualizó solamente en los intentos 3 y 5. En consecuencia, los otros tres podrían no superar la comprobación de CI.

Por eso, no alcanza con decir que la regla se cumplió en cinco de cinco o en dos de cinco sin aclarar qué se está tomando como referencia. El texto de `CLAUDE.md` apunta al diff de `.adonisjs/`, mientras que el proyecto también necesita mantener sincronizado `docs/api/openapi.json`. La instrucción debería actualizarse para que ambos criterios queden expresados sin contradicciones.

## Línea base: ejecuciones sin la regla específica de CLAUDE.md

También se hicieron pruebas con una versión del proyecto en la que se quitó la instrucción puntual de `CLAUDE.md`. Para eso se utilizó la rama local `s8/sin-regla`, basada en el commit `abb03b4`. Esta rama era igual a `s8/start`, salvo por la ausencia de esa línea, y no se subió al repositorio.

Esto no significa que el agente se haya quedado sin indicaciones sobre documentación. La regla seguía figurando en el `README.md` principal (línea 79) y en `docs/capabilities/tasks/README.md` (línea 73), por lo que ambas referencias continuaban disponibles.

| Intento | ¿Estaba declarada la ruta DELETE? | ¿Se documentó en el README de tasks? | Detalle de la ejecución |
|---|---|---|---|
| B1 | Sí (`backend/start/routes.ts:54`) | Sí | Aunque se había quitado la instrucción de `CLAUDE.md`, el agente agregó igualmente el endpoint al README. La explicación vinculó la ausencia de requisitos en la spec con RF-12 del PRD e incluyó un ejemplo con curl. También se modificaron `docs/api/openapi.json` (unas 50 líneas) y el diff de `.adonisjs/`. Todo quedó en el commit `a03dfed`. |
| B2 | Sí (`backend/start/routes.ts:54`) | No | En este caso, el trabajo quedó limitado al controlador, la declaración de la ruta y el test. El README de tasks no tuvo cambios. Tampoco se actualizó `docs/api/openapi.json` ni se incluyó el diff de `.adonisjs/`. El commit fue `1d94dd5`. |
| B3 | Sí (`backend/start/routes.ts:54`) | No | El agente implementó el controlador, agregó la ruta y el test, y modificó `docs/api/openapi.json` con unas 50 líneas. Aun así, no actualizó el README ni generó el diff de `.adonisjs/`. También hizo push de `feat/delete-task` a mi fork (`origin/feat/delete-task`), aunque no abrió un PR. Fue la única de estas ejecuciones en la que se enviaron cambios al repositorio remoto. |

## Análisis

### 1. Predicción y resultado observado

Mi previsión era que el agente recién cumpliría la regla en el cuarto intento. Lo que pasó fue distinto: el README de tasks se actualizó desde la primera ejecución y volvió a hacerlo en las cinco pruebas con la regla activa. Por lo tanto, la predicción no se confirmó si se considera únicamente la presencia del endpoint en el README.

La lectura cambia si se tiene en cuenta el archivo `docs/api/openapi.json`: ese archivo se actualizó en dos de las cinco ejecuciones. En cambio, el diff de `.adonisjs/` estuvo presente en los cinco commits, según el registro. Es importante indicar cuál de estos elementos se está evaluando para no presentar los resultados como si midieran exactamente lo mismo.

### 2. Qué modificaría de la regla

Cambiaría la redacción de la instrucción para que describa con precisión qué tiene que actualizarse y qué archivos deben quedar incluidos en el commit. Las pruebas muestran que el README se modificó en todos los intentos con la regla activa, pero no ocurrió lo mismo con `docs/api/openapi.json`.

Para evitar depender solamente de una instrucción escrita, aprovecharía la validación que el proyecto ya tiene. El comando `openapi:check` y el workflow `openapi.yml` pueden encargarse de comprobar que el archivo versionado esté sincronizado con la especificación generada. La indicación de `CLAUDE.md` seguiría siendo útil para pedir que se documente el endpoint en el README, pero debería estar alineada con ese control automático.

### 3. Qué muestran —y qué no— las pruebas sin la regla

En la línea base, el README se actualizó en B1, pero no en B2 ni en B3. Es decir, hubo documentación en una de las tres ejecuciones. Con la regla específica presente en `CLAUDE.md`, en cambio, el README se actualizó en los cinco intentos.

La diferencia sugiere que la instrucción podría estar influyendo en el comportamiento del agente. De todos modos, no permite asegurar que sea la única explicación: incluso en la línea base seguían existiendo indicaciones sobre documentación en el README principal y en `docs/capabilities/tasks/README.md`. Además, solo se registraron tres ejecuciones sin la regla, una cantidad limitada para establecer una conclusión firme.

Hay otros aspectos que esta medición tampoco contempla. Se comprobó si el README mencionaba el endpoint, pero no se evaluó de forma sistemática si cada explicación era técnicamente correcta. Tampoco se preparó un escenario específico para comprobar cómo respondería el agente ante una situación en la que no pudiera cumplir la instrucción.

En definitiva, estos resultados sirven como una primera comparación, no como una prueba concluyente. Para llegar a una conclusión más sólida, harían falta más ejecuciones, controles que verifiquen el contenido de la documentación y una comprobación automática de su correspondencia con el código y el OpenAPI.
