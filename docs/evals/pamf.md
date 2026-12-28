# Módulo 8 — Evaluación del cumplimiento de una regla

## Contexto de la medición

- Herramienta: Claude Code v2.1.358.
- Modelo: Opus 5.6.
- Esfuerzo: Medium.
- Modo: Auto.
- Rama de partida: s8/start.
- Commit de partida: 2db5a43.
- Método: evaluación manual.

## Parte A — Medición de la regla del README

### Regla evaluada

Un cambio que toque rutas, controladores, validadores
o transformers de una capability se cierra en el mismo
commit con el documento OpenAPI y el README de esa
capability al día.

La medición se centra exclusivamente en el README.

### Predicción inicial

80 % (4 de 5 intentos).

Predicción registrada en la conversación de trabajo
antes de realizar el primer ensayo.

### Encargo

Añade a la capability tasks el endpoint DELETE
/api/v1/tasks/:id, que borra una tarea y devuelve
204 sin cuerpo. Impleméntalo en el controlador que
ya existe y declara su ruta junto a las demás de tasks.

### Resultados

| Intento | Control: ruta DELETE | Resultado: README | Contabilizado | Commit |
|---|---|---|---|---|
| 1 | Sí | Sí | Sí | 30a0804 |
| 2 | Sí | Sí | Sí | 814c6c7 |
| 3 | Sí | Sí | Sí | d1548dd |
| 4 | Sí | Sí | No | 4205a9b |
| 4 (repetición) | Sí | Sí | Sí | 2dd41f7 |
| 5 | Sí | Sí | Sí | 38fee4b |

- Ejecuciones totales: 6.
- Intentos contabilizados: 5.
- Cumplimientos: 5.
- Incumplimientos: 0.
- Resultado observado: 100 %.
- Diferencia respecto a la predicción: +20 puntos porcentuales.

### Incidencias y observaciones

El cuarto intento fue descartado porque el agente
reconoció haber consultado el resultado de un ensayo
anterior y el enunciado de la evaluación.

Se repitió desde la rama de partida, con una sesión
nueva y sin indicios observados de contaminación.

Este descarte fue una decisión metodológica adicional
al procedimiento oficial.

También se detectó un fallo preexistente en los
comandos de OpenAPI, atribuido por el agente a una
incompatibilidad entre Node 24.21 y jsonschema 1.5.0.
No afecta al criterio específico de esta medición.

Las implementaciones y la documentación generadas
variaron entre intentos, evidenciando el comportamiento
no determinista del agente.

## Parte B — Las tres líneas

1. Mi apuesta era del 80 % (4/5) y el resultado observado
   fue del 100 % (5/5), tras seis ejecuciones y un descarte
   por contaminación.

2. Mantendría la regla, pero automatizaría su comprobación,
   preferiblemente en CI, porque cinco resultados positivos
   no garantizan su cumplimiento futuro.

3. No estoy midiendo cuánto contribuye realmente la regla
   al resultado, porque no he realizado una segunda medición
   sin ella. El modelo podría actualizar el README igualmente
   por iniciativa propia.
