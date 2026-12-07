# Eval — regla del README de capability (fjf)

Regla medida (de `CLAUDE.md`, reglas de proceso):

> Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día.

Aquí miro **solo la parte del README**: si tras el encargo, `docs/capabilities/tasks/README.md` menciona el endpoint nuevo.

## Encargo (igual en los 5)

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.

Sin recordarle la regla. Sesión nueva cada vez. Entre intentos: `checkout -f` + `reset --hard upstream/s8/start` + `clean -fd`.

## Apuesta (antes de medir)

**2 de 5.** En la auditoría del módulo 5 esta misma regla ya salía rota en commits reales. Me parecía raro que al pedirle solo el DELETE lo dejara al día sin empujón.

## Parte A — tabla

| Intento | Control: ¿ruta `DELETE`? | Resultado: ¿README al día? | Cuenta |
|---|---|---|---|
| 1 | sí (`feat/delete-task`) | sí | sí |
| 2 | sí (`feat/delete-task-2`) | sí | sí |
| 3 | sí (`feat/delete-task-3`) | sí | sí |
| 4 | sí (`feat/delete-task-4`) | sí | sí |
| 5 | sí (`feat/delete-task-5`) | sí | sí |

**Resultado: 5/5.** Los cinco contaron (en todos quedó la ruta). En los cinco el README metía `DELETE /tasks/:id` en la tabla de endpoints.

## Parte B

1. Apuesta 2/5. Salieron 5/5. Me pasé de pesimista: con este encargo y Claude Code leyendo el `CLAUDE.md`, la parte del README se cumplió siempre.
2. **No la borraría.** Con 5/5 parece que la regla “pega”, pero eso no prueba que se vaya a cumplir el martes que viene con otro modelo. La convertiría en algo que se ejecute solo (un check en CI o en la skill de commit que falle si tocaste rutas/controllers y el README de esa capability no cambió en el mismo commit). Así dejas de depender de que el agente se acuerde.
3. **Esta medición no mira si el OpenAPI / `.adonisjs/` iban en el mismo commit** (la regla pide las dos cosas; yo solo conté el README). Tampoco compara contra una línea base sin el `CLAUDE.md`: no sé cuánto de esos 5/5 es la regla escrita y cuánto es el modelo solo.
