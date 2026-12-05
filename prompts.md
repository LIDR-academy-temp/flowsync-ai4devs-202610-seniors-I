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

---

Lancé el **mismo prompt** en 8 sesiones nuevas de Claude Code, una por intento, sin ningún otro mensaje: 5 intentos con la regla (`s8/start`) y 3 de línea base sin la regla en `CLAUDE.md`. Lo pego una vez por intento para que se vea cada ejecución.

## Prompts 1 a 5 · Intentos con la regla

**Modelo:** Claude Opus 5.5 (effort medium)
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** en los 5 declaró la ruta y actualizó el README de `tasks`; `docs/api/openapi.json` solo en los intentos 3 y 5.

## Prompts 6 a 8 · Línea base (sin la regla en `CLAUDE.md`)

**Modelo:** Claude Opus 5.5 (effort medium)
**Herramienta:** Claude Code

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** en los 3 declaró la ruta; el README solo en el primero (B1). En B3 hizo push de la rama a mi fork sin que se lo pidiera e interrumpí la sesión después del commit.
