# Evaluación: regla del README en `tasks`

## Parte A: medición

**Apuesta (antes del primer intento):** 3 de 5
**Resultado (README al día):** 5 de 5
**Herramienta y modelo:** Claude Code, modelo Opus 5.5

| Intento | Control: ruta `DELETE` | Resultado: README | OpenAPI (extra) | Commit |
|---|---|---|---|---|
| 1 | sí | sí | sin verificar con diff | 78accdd |
| 2 | sí | sí | sin verificar con diff | no anotado |
| 3 | sí | sí | sin verificar con diff | 3c0fa96 |
| 4 | sí | sí | **no** | bcfc2d1 |
| 5 | sí | sí | sí | no anotado |

Notas:

- Hubo un intento interrumpido antes de terminar. No se cuenta.
- Cada intento contado partió de `s8/start`, en una sesión nueva. Entre intentos borré la rama `feat/…` que dejaba el agente.

## Parte B: tres líneas

1. Aposté 3 de 5 y el README quedó al día en 5 de 5 ejecuciones.
2. Convertiría la regla en una comprobación automática, sin borrarla todavía: cinco aciertos no la garantizan y en el intento 4 faltó el OpenAPI, que la misma regla exige.
3. La medición no tiene línea base: no sé si el README se actualiza por la regla o si el agente lo haría igual sin ella.
