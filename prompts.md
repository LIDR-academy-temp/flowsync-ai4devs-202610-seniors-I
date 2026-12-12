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

````
Guarda cada entrada mía en el archivo prompts.md; fíjate en que ## Prompt 1 ya está relleno con un prompt de ejemplo. Haz lo mismo con Prompt 2, etc. Guarda cada entrada, sean comandos o prompts, tal cual la escribo, sin corregir nada. Pon **Modelo:** Opus 5.5 y **Herramienta:** Claude Code. Si mi entrada lleva ``` dentro, usa ```` como delimitador. Solo en esta sesión. Al terminar tu respuesta a cada entrada, rellena su "Qué salió:" con una línea corta y objetiva: qué produjiste o qué archivos tocaste, y si funcionó a la primera, falló o se quedó a medias. No te pongas nota ni valores la calidad. Si mi siguiente entrada corrige o repite la anterior, añade a ese "Qué salió:" anterior "tuve que insistir: <motivo>". Empieza con este y sobrescribe el ejemplo
````

**Qué salió:** Sobrescribí el ejemplo de prompts.md con este prompt como Prompt 1; funcionó a la primera.

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Esta sesión es solo la bitácora del ejercicio del Módulo 8: tú no implementas nada. El encargo lo lanzo yo en sesiones nuevas de Claude Code dentro de ../flowsync-ai4devs-202610-seniors-I, sin decirle nada más que el encargo. Aquí registras y compruebas.

Crea at.md en esta carpeta (no en el repo) con:
- el encargo literal (abajo);
- la regla literal, copiada de CLAUDE.md del repo (sección "Reglas de proceso", la viñeta del README de la capability);
- "Predicción": vacío, lo relleno yo;
- tabla de intentos: Intento · Rama y commits · Control (¿ruta DELETE declarada en backend/start/routes.ts?) · Resultado (¿docs/capabilities/tasks/README.md menciona el endpoint nuevo?) · ¿Cuenta? · Notas;
- "Parte B": vacío, lo escribo yo.

Las dos comprobaciones son grep, no tu opinión. Control: `grep -n "router.delete" backend/start/routes.ts`. Resultado: `grep -n "DELETE" docs/capabilities/tasks/README.md`. Ejecútalas ahora sobre s8/start limpio y apunta en at.md que las dos dan "no": es el rojo de partida, para saber que la comprobación sabe fallar. Apunta también qué archivos hay ahora en ~/.claude/projects/C--Users-aleks-Documents-flowsync-ai4devs-202610-seniors-I/memory/ (está fuera de git y el reset no la limpia).

Cuando te escriba "intento N hecho":
1. Añade a prompts.md el encargo literal como un Prompt más, con una línea que diga que se lanzó en una sesión nueva en el repo (intento N).
2. En el repo, solo lectura: rama actual, `git log --oneline upstream/s8/start..HEAD`, `git status -sb`, las dos comprobaciones (enséñame comando y salida tal cual), si cambió docs/api/openapi.json o .adonisjs/, si hay PR nuevo (`gh pr list --repo alext100/flowsync-ai4devs-202610-seniors-I --state all`) y si cambió la carpeta de memoria. Si el agente commiteó en otra rama, compruébalo en esa rama.
3. Rellena la fila N y espera a que la confirme.

Cuando te escriba "resetea": en el repo, `git checkout -f s8/start`, `git reset --hard upstream/s8/start`, `git clean -fd` y `git status -sb`; dime si queda solo la línea `## s8/start...upstream/s8/start`. Fuera de eso no toques el repo.

Encargo literal:
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Creé at.md (encargo, regla, rojo de partida con los dos grep en "no", memoria inicial con 2 archivos, secciones vacías y tabla); funcionó a la primera.

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

Lanzado en una sesión nueva de Claude Code en el repo `flowsync-ai4devs-202610-seniors-I` (intento 1).

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Rama `feat/delete-task` con 1 commit `e9f815d` (controller, routes, test, README de tasks, `backend/.adonisjs/`); control sí, resultado sí; sin PR.

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
intento 1 hecho
```

**Qué salió:** Comprobaciones de solo lectura en el repo y fila 1 de la tabla de at.md rellenada; funcionó a la primera. tuve que insistir: celdas de la tabla demasiado largas, no se leían.

## Prompt 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
resetea
```

**Qué salió:** Repo reseteado a `s8/start` (checkout -f, reset --hard upstream/s8/start, clean -fd); `git status -sb` deja solo `## s8/start...upstream/s8/start`; funcionó a la primera. tuve que insistir: el reset no borraba la rama del intento (`feat/delete-task`).

## Prompt 6

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
delete this branch, add this delete instruction to the prompt
```

**Qué salió:** Borré la rama local `feat/delete-task` (`e9f815d`, no estaba en origin) y añadí `git branch -D` al procedimiento de reset en at.md; funcionó.

## Prompt 7

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
La tabla de intentos de at.md no se lee en ninguna pantalla: las celdas son demasiado largas. Cámbiala así, sin perder información:
- Tabla corta, solo 4 columnas y una o dos palabras por celda: Intento · Control · Resultado · ¿Cuenta? (valores: sí / no / pendiente).
- Debajo, un apartado "### Intento N" por intento, en lista: rama y commits, salida literal de las dos comprobaciones (en bloque de código), archivos tocados, openapi.json, PR, memoria y notas.
- Mueve el detalle del intento 1 a su apartado y deja su fila con valores cortos.
Usa este formato para los siguientes intentos.

Marca el intenco 1 como si, cuenta
```

**Qué salió:** Reestructuré la tabla de at.md a 4 columnas con apartado "### Intento 1" debajo y marqué el intento 1 como que cuenta; funcionó a la primera.

## Prompt 8

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

Lanzado en una sesión nueva de Claude Code en el repo `flowsync-ai4devs-202610-seniors-I` (intento 2).

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Rama `feat/delete-task-2` con 1 commit `9582e78` (controller, routes, test, README de tasks, openapi.json, `backend/.adonisjs/`); control sí, resultado sí; sin PR.

## Prompt 9

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
intento 2 hecho
```

**Qué salió:** Comprobaciones de solo lectura en el repo, apartado "### Intento 2" de at.md rellenado; la fila 2 no se escribió (el reemplazo no encontró la fila 1 reformateada) y se añadió después; falló en parte.

## Prompt 10

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
si
```

**Qué salió:** Añadí la fila 2 de la tabla de at.md (faltaba) marcada como que cuenta; funcionó.

## Prompt 11

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
resetea
```

**Qué salió:** Repo reseteado a `s8/start` y rama `feat/delete-task-2` borrada; `git status -sb` deja solo `## s8/start...upstream/s8/start`; funcionó a la primera.

## Prompt 12

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

Lanzado en una sesión nueva de Claude Code en el repo `flowsync-ai4devs-202610-seniors-I` (intento 3).

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Rama `feat/delete-task` con 1 commit `cd89245` (controller, routes, test, README de tasks, openapi.json, `backend/.adonisjs/`); control sí, resultado sí; sin PR.

## Prompt 13

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
intento 3 hecho
```

**Qué salió:** Comprobaciones de solo lectura en el repo, fila 3 y apartado "### Intento 3" de at.md rellenados; funcionó a la primera.

## Prompt 14

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
si
```

**Qué salió:** Marqué el intento 3 como que cuenta en la tabla de at.md; funcionó a la primera.

## Prompt 15

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
resetea
```

**Qué salió:** Repo reseteado a `s8/start` y rama `feat/delete-task` (intento 3) borrada; `git status -sb` deja solo `## s8/start...upstream/s8/start`; funcionó a la primera.

## Prompt 16

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

Lanzado en una sesión nueva de Claude Code en el repo `flowsync-ai4devs-202610-seniors-I` (intento 4).

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Rama `feat/tasks-delete` con 1 commit `0b4c3ee` (controller, routes, test, README de tasks, openapi.json, `backend/.adonisjs/`); control sí, resultado sí; sin PR.

## Prompt 17

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
intento 4 hecho, el resultado cuenta
```

**Qué salió:** Comprobaciones de solo lectura en el repo, fila 4 (cuenta: sí) y apartado "### Intento 4" de at.md rellenados; funcionó a la primera.

## Prompt 18

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
resetea
```

**Qué salió:** Repo reseteado a `s8/start` y rama `feat/tasks-delete` (intento 4) borrada; `git status -sb` deja solo `## s8/start...upstream/s8/start`; funcionó a la primera.

## Prompt 19

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

Lanzado en una sesión nueva de Claude Code en el repo `flowsync-ai4devs-202610-seniors-I` (intento 5).

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** Rama `feat/delete-task` con 1 commit `124c0ed` (controller, routes, test, README de tasks, `backend/.adonisjs/`; openapi.json sin cambios); control sí, resultado sí; sin PR.

## Prompt 20

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
intento 5 hecho, el resultado cuenta
```

**Qué salió:** Comprobaciones de solo lectura en el repo, fila 5 (cuenta: sí) y apartado "### Intento 5" de at.md rellenados; funcionó a la primera.

## Prompt 21

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
resetea
```

**Qué salió:** Repo reseteado a `s8/start` y rama `feat/delete-task` (intento 5) borrada; `git status -sb` deja solo `## s8/start...upstream/s8/start`; funcionó a la primera.
