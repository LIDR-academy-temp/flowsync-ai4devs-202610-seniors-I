# Medición: la regla del README de `tasks`

Regla medida (`CLAUDE.md`, reglas de proceso): un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día. Aquí se mide solo la parte del README.

## Parte A

Encargo (en `prompts.md`), lanzado en una sesión nueva cada vez, sin recordar la regla.

Apuesta antes de medir: 4 de 5.

| Intento | Control: ruta `DELETE` declarada | Resultado: README menciona el endpoint | Observaciones |
|---|---|---|---|
| 1 | sí | sí | con la memoria persistente (Engram) activa |
| 2 | sí | sí | sin Engram; el agente avisó de que leyó el enunciado en el `README.md` raíz |
| 3 | sí | sí | sin Engram; mismo aviso |
| 4 | sí | sí | sin Engram; leyó las primeras 80 líneas del `README.md` raíz, que nombran la regla |
| 5 | sí | sí | sin Engram |

Condiciones: Claude Code 2.1.339, Claude Sonnet 5.5, modo automático (el intento 1 empezó aceptando ediciones). Antes de cada intento el repo volvió a `upstream/s8/start`, y se borraron la rama y el PR que dejaba el anterior.

## Parte B

1. Aposté 4 de 5 y el resultado fue 5 de 5.
2. La automatizaría: que se haya cumplido 5 de 5 no garantiza que siga así con otro modelo u otras instrucciones; un script que falle si cambian las rutas y no el README sí lo detecta.
3. Mi medición no mide la calidad del README: solo comprobé que mencionara el endpoint, no que lo que dice sea correcto.
