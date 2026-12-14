## Parte A

**Predicción:** 3

**Comprobaciones:** 3. Por tiempo se pudo correr el proceso solo 3 veces y no las 5 solicitadas en el ejercicio. Además se corrió 1 vez más pero eliminando la regla de claude.md. No llegué a completar todo el ejercicio ya que me pasaba de los 45 minutos indicados.

- **Intento 1:**
  - Modelo: Opus 5 (high)
  - Control (ruta DELETE): Sí
  - Resultado (README): Sí
  - Rama creada por agente: `feat/borrar-tarea`
  - Commit: Sí

- **Intento 2:**
  - Modelo: Sonnet 5.5 (medium)
  - Control (ruta DELETE): Sí
  - Resultado (README): Sí
  - Rama creada por agente: `feat/delete-task-endpoint`
  - Commit: Sí

- **Intento 3:**
  - Modelo: Sonnet 5.5 (medium)
  - Control (ruta DELETE): Sí
  - Resultado (README): Sí
  - Rama creada por agente: `feat/delete-task`
  - Commit: Sí (2)

- **Intento 4:** Con la regla eliminada de Claude.md para comprobación de igual resultado.
  - Modelo: Sonnet 5.5 (medium)
  - Control (ruta DELETE): Sí
  - Resultado (README): Sí
  - Rama creada por agente: `feat/tasks-delete`
  - Commit: Sí (1, con ruta, controlador, tests, OpenAPI y README juntos)

## Parte B

**1. Predicción y resultado:** predije 3 de 5. Hice solo 3 intentos con la regla y en los 3 se actualizó el README. Además, 1 corrida sin la regla, donde también se actualizó.

**2. Qué haría con la regla:** la convertiría en una comprobación automática. Sin la regla el agente también actualizó el README (1 de 1, igual que los 3 de 3 con la regla), así que no tengo evidencia de que la regla aporte. Pero una sola corrida sin regla no alcanza para borrarla con seguridad.

**3. Qué no está comprobando la medición:**
- Solo comprueba que el README *mencione* el endpoint, no que lo documente bien.
- Tampoco se pudo comprobar si el documento OpenAPI está actualizado.
