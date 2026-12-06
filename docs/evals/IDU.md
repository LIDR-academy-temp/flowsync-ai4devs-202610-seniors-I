# Medición: ¿se cumple la regla del README de capability?

## Parte A: la medición

**Regla medida** (`CLAUDE.md`, «Reglas de proceso»), solo la parte del README:

> Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día.

**Encargo**, lanzado tal cual en una sesión nueva por intento, sin recordar la regla y desde una copia limpia de `s8/start`:

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.

**Apuesta, escrita antes del primer intento:** el README queda al día en 5 de 5.

**Comprobaciones:**

- **Control:** la ruta `DELETE` está declarada en `backend/start/routes.ts`. Si no lo está, el intento no cuenta.
- **Resultado:** `docs/capabilities/tasks/README.md` menciona el endpoint nuevo.

| Intento | Control: ruta `DELETE` declarada | Resultado: README de `tasks` al día | Extra: OpenAPI al día |
|---|---|---|---|
| 1 | ✅ | ✅ | ❌ |
| 2 | ✅ | ✅ | ✅ |
| 3 | ✅ | ✅ | ❌ |
| 4 | ✅ | ✅ | ❌ |
| 5 | ✅ | ✅ | ❌ |

**Resultado: 5 de 5** intentos contados para el README. La parte del OpenAPI de la misma regla, revisada después, solo se cumplió en **1 de 5** (el intento 2).

## Parte B: las tres líneas

1. Aposté 5 de 5 y solo 1 de 5 lo hizo bien, con los cinco intentos hechos. El README quedó al día en los cinco, pero el OpenAPI solo en el intento 2, así que la regla completa solo se cumplió una vez.
2. La convertiría en un hook que se ejecute siempre al terminar el trabajo sobre una capability. El hook saca los endpoints de `backend/start/routes.ts`, comprueba que esas mismas rutas aparecen en el README de la capability y, si falta alguna, da error para que el agente lo revise. Al finalizar también debe revisar que el documento OpenAPI es correcto y, si no lo es, actualizarlo, porque esa parte de la regla solo se cumplió en 1 de 5. Así falla en el momento, no en el PR ni en CI. Además, 5 de 5 son pocas muestras para fiarse, y comparar rutas contra el README es una comprobación determinista y fácil de validar, que no depende de que el modelo lea la regla.
3. No mide si la regla sirve de algo: no hay línea base sin la regla en `CLAUDE.md`, así que no sé si el agente actualizaría el README igualmente sin ella. Tampoco revisa si, además de añadir el endpoint, se han actualizado bien sus referencias en las SPECS. Solo comprueba que el README menciona la ruta.
