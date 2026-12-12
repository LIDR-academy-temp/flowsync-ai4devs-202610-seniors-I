# Prompts

Todos los prompts del ejercicio, en el orden en que los lancé.

Hay dos tipos de sesión:

- **Sesión de apoyo**: una única sesión de Claude Code donde cambié de rama, leí el ejercicio, revisé cada
  intento y escribí la entrega. Ahí nunca lancé el encargo.
- **Sesión de intento**: cinco sesiones nuevas de Claude Code, una por intento. En cada una solo lancé el
  encargo, tal cual, sin recordar la regla.

---

## Prompt 1 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
vamos a esta rama git checkout -b s8/start upstream/s8/start
```

**Qué salió:** creó `s8/start` desde `upstream/s8/start`. A continuación lancé `/loop` sin argumentos y lo paró enseguida, porque no había nada pendiente.

## Prompt 2 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
ya estamos en la rama que te dije ?
```

**Qué salió:** lo confirmó con `git status -sb`.

## Prompt 3 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
lee el README de s8 tengo que hacer el ejercicio
```

**Qué salió:** resumió el ejercicio y avisó de que los intentos tenían que ir en sesiones nuevas, porque esta sesión ya conocía la regla.

## Prompt 4 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
sí, pasa los tests
```

**Qué salió:** `npm test` en verde, 23/23, y el repo siguió limpio.

## Prompt 5 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
las 5
```

**Qué salió:** dejó escrita la apuesta, 5/5, con hora, antes del primer intento.

## Prompt 6 — intento 1, sesión nueva

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** ruta ✅, README ✅ (commit `e8a03ba`).

## Prompt 7 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
revisa el intento 1
```

**Qué salió:** comprobó las dos casillas, reseteó el repo y renombró la rama del agente a `intento-1/…` para que el intento siguiente no pudiera reusarla.

## Prompt 8 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
que le digo para el intento 2?
```

**Qué salió:** el mismo encargo, sin tocarlo, en una sesión nueva.

## Prompt 9 — intento 2, sesión nueva

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** ruta ✅, README ✅ (commit `374c493`).

## Prompt 10 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
revisa el intento 2
```

**Qué salió:** comprobó las casillas, reseteó y renombró la rama.

## Prompt 11 — intento 3, sesión nueva

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** ruta ✅, README ✅ (commit `1325925`); además reescribió un párrafo del README que no se pedía.

## Prompt 12 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
revisa el intento 3
```

**Qué salió:** comprobó las casillas, reseteó y renombró la rama.

## Prompt 13 — intento 4, sesión nueva

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** ruta ✅, README ✅ (commit `39899d3`).

## Prompt 14 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
revisa el intento 4
```

**Qué salió:** comprobó las casillas, reseteó y renombró la rama.

## Prompt 15 — intento 5, sesión nueva

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** ruta ✅, README ✅ (commit `b86bb62`), pero no actualizó `docs/api/openapi.json`.

## Prompt 16 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
revisa el intento 5
```

**Qué salió:** comprobó las casillas y detectó que `openapi:check` fallaba (no se había actualizado el OpenAPI versionado). Reseteó y renombró la rama.

## Prompt 17 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
sí, crt, prepárame un borrador de la parte B
```

**Qué salió:** creó la rama `evals-crt` y escribió `docs/evals/crt.md` con la Parte A y un borrador de la Parte B.

## Prompt 18 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
sí, rellena prompts.md, usé Opus 5.5
```

**Qué salió:** este archivo.

## Prompt 19 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
commit y PR
```

**Qué salió:** commit en `evals-crt`, push al fork y PR #190 contra el repo del curso. Después lanzó el subagente `adversarial-reviewer` sobre el PR.

## Prompt 20 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
¿qué dice el review adversarial?
```

**Qué salió:** todavía no había terminado.

## Prompt 21 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
avísame cuando termine el review
```

**Qué salió:** el review ya había acabado: la Parte B daba por hecho que `openapi:check` no estaba en la CI, y el "4/5" no correspondía a la regla literal, porque el `CLAUDE.md` se contradice sobre el OpenAPI.

## Prompt 22 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
sí, corrígelo y empújalo al PR
```

**Qué salió:** corrigió `docs/evals/crt.md` (regla completa, tres lecturas del resultado y Parte B reescrita) y lo empujó al PR #190.

## Prompt 23 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
enséñame cómo queda la parte B
```

**Qué salió:** mostró la Parte B y avisó de que se había alargado mucho para ser "tres líneas".

## Prompt 24 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
sí, déjala más compacta y empújalo al PR
```

**Qué salió:** dejó la Parte B en tres puntos de dos o tres frases cada uno y lo empujó al PR #190.

## Prompt 25 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
enséñame cómo ha quedado crt.md entero
```

**Qué salió:** mostró `docs/evals/crt.md` completo y comprobó que coincidía con lo empujado al PR.

## Prompt 26 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
enséñame cómo ha quedado prompts.md
```

**Qué salió:** mostró el índice de los 24 prompts y avisó de que faltaban los dos de revisión, este y el anterior.

## Prompt 27 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
sí, añádelos y empújalo al PR
```

**Qué salió:** añadió los prompts 25 a 27 y los empujó al PR #190.

## Prompt 28 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
borra las ramas intento-1 a intento-5
```

**Qué salió:** borró las cinco ramas locales, que nunca se habían subido. Sus commits se pueden recuperar desde el reflog.

## Prompt 29 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
añade este prompt a prompts.md y empújalo al PR
```

**Qué salió:** añadió los prompts 28 y 29 y los empujó al PR #190.

## Prompt 30 — sesión de apoyo

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
añade este prompt a prompts.md y empújalo al PR
```

**Qué salió:** el mismo texto que el prompt 29, lanzado otra vez. Lo añadió como prompt 30 y lo empujó al PR #190.
