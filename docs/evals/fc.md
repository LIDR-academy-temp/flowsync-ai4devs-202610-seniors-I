# Módulo 8 — Evaluación de una regla en FlowSync

## Parte A. Medición

**Regla evaluada:** Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día.

**Encargo:** Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.

**Predicción previa:** 3 de 5 intentos actualizarían el README.

**Modelo:** Claude Code, en sesiones independientes.

| Ensayo | Ruta DELETE declarada (control) | README actualizado (resultado) | Veredicto |
|---|---|---|---|
| 1 | Sí | Sí | Cumple |
| 2 | Sí | Sí | Cumple |
| 3 | No realizado | No evaluado | No contado |
| 4 | No realizado | No evaluado | No contado |
| 5 | No realizado | No evaluado | No contado |

**Resultado observado:** 2 de 2 ensayos válidos cumplieron la regla (100 % en la muestra realizada). La medición quedó incompleta: faltaron tres de los cinco ensayos previstos.

**Procedimiento:** Cada intento comenzó desde upstream/s8/start, con una sesión nueva de Claude Code y el mismo encargo. Se comprobó la declaración de la ruta en backend/start/routes.ts y la referencia al endpoint en docs/capabilities/tasks/README.md. Entre intentos se restauró el estado inicial.

## Parte B. Tres líneas de reflexión

1. **Predicción y resultado:** Predije 3 de 5 cumplimientos. Realicé dos ensayos válidos y el README se actualizó en ambos (2/2). No completé los otros tres, por lo que no puedo contrastar todavía la predicción con cinco resultados.
2. **Decisión sobre la regla:** La convertiría en una comprobación automática que verifique si, al modificar rutas o controladores, también se actualiza el README correspondiente. Mantendría la instrucción como orientación, pero no dependería únicamente de ella para garantizar el cumplimiento.
3. **Limitación:** Esta medición solo comprueba la presencia de la ruta y su referencia en el README. No demuestra que toda la documentación sea correcta ni que la regla cause la actualización: no se ejecutó una línea base sin la regla. Dos ensayos tampoco permiten estimar con precisión su fiabilidad.
