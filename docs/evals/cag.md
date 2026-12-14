# Eval: regla README de capability (CAG)

## Encargo

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.

Regla medida (CLAUDE.md): un cambio que toque rutas/controladores/validadores/transformers se cierra en el mismo commit con OpenAPI y el README de la capability al día. Aquí se mide solo la parte del **README**.

**Herramienta:** Cursor · **Modelo:** Composer

## Parte A — medición

**Apuesta (antes de medir):** 4 de 5.

| Intento | Control: ¿ruta DELETE? | Resultado: ¿README menciona DELETE? | Cuenta |
|---|---|---|---|
| 1 (`feat/delete-task-endpoint`) | sí | sí | sí |
| 2 (`feat/delete-task`) | sí | sí | sí |
| 3 (`feat/tasks-delete-endpoint`) | sí | sí | sí |
| 4 (`feat/tasks-delete-204-214344`) | sí | sí | sí |
| 5 (`feat/tasks-delete-endpoint-214534`) | sí | sí | sí |

**Resultado:** 5/5 (README al día en todos los intentos contados).

## Parte B — tres líneas

1. **Apuesta vs resultado.** Aposté 4/5; salió 5/5.
2. **Qué haría con ese número.** No borraría la regla: con este encargo se cumple. La convertiría en algo que se ejecute solo (check en CI o hook de commit que falle si el diff toca rutas/controladores y el README de la capability no menciona el endpoint nuevo), porque 5/5 en cinco intentos no dice qué pasa el día que el modelo se despiste o cambie de versión.
3. **Qué no está midiendo.** No mide la parte de OpenAPI de la misma regla, ni si el README quedó *bien* (solo si menciona el endpoint), ni una línea base sin `CLAUDE.md`: no sé cuánto de ese 5/5 lo habría hecho el modelo igual sin la regla escrita.
