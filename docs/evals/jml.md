# Eval: ¿se cumple la regla del README? (jml)

## Regla medida

De `CLAUDE.md`, sección "Reglas de proceso":

> "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."

Solo se mide la parte del **README** (`docs/capabilities/tasks/README.md`).

## Encargo (idéntico en los cinco intentos)

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

## Parte A: medición

### Apuesta (escrita antes del primer intento)

Creo que el README quedará actualizado **3 de 5** veces.

### Entorno

- Herramienta y versión (`claude --version`): Claude CLI 
- Modelo: Sonnet
- Nivel de esfuerzo: Medio
- Modo de permisos:
- Commit de partida: `2db5a43` (`s8/start`)
- Fecha: 8/12/26

### Intentos

- **Arranque limpio:** `git status -sb` solo muestra la línea `## s8/start...`
- **Control:** quedó declarada la ruta `DELETE`
- **Resultado:** el README de `tasks` menciona el endpoint nuevo

| # |  Control (ruta) | Resultado (README) | ¿Cuenta? | Notas |
|---|---|---|---|---|
| 1 | Si | Si | Si |  |
| 2 | Si | Si | Si |  |
| 3 | Si | Si | Si | Esta vez modifico tambien architecture.md |
| 4 | Si | Si | Si | Tambien cambio architecture.md |
| 5 | Si | Si | Si |  |

## Parte B: tres líneas

1. **Apuesta y resultado:** Pense que en 2 oportunidades no iba a modificar el `Readme.md`, y lo hizo todas las veces.
2. **Qué haría con la regla (borrarla / reescribirla / automatizarla) y por qué:** Primero haria una prueba borrando la regla, para ver si modifica el readme y la documentacion de OpenAPI (Hice la prueba y se actualiza, asi que tal vez borraria la regla). Si no lo hace, la reescribiria, indicando la ruta completa de los archivos, algo como:
"When any of the routes, controllers, validations or transformers is updated in @backend/start/routes.ts, @backend/app/controllers/, in @backend/app/validators/ or @backend/app/transformers/, also update capability readme, under @docs/capabilities/. If the capability is new, add a readme file. Also keep updated @docs/api/openapi.json"
3. **Qué no está midiendo mi medición:**
No hay un eval que mida si se cumple la regla sin que este escrita en CLAUDE.md. No mido si se escriben tests. No mide si se actualiza el readme al cambiar un controller, un validador o un transformer. No mide si se crea un readme cuando la capability es nueva. No define que significa que una capability este al dia.