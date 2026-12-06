# Prompts

Todos los prompts lanzados para hacer el ejercicio, en el orden en que se lanzaron, con el modelo
y la herramienta de cada uno. Van tal cual, sin corregir.

Los intentos de medición (el encargo del `DELETE`) se lanzan cada uno en una sesión nueva y en un
clon limpio del repo. Los prompts de esta sesión son los de preparación y documentación.

---

## Prompt 1

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
haz  make setup y mira que le pasa
```

**Qué salió:** el `make setup` fallaba en `migrate` porque la terminal usaba Node 22 y `better-sqlite3` estaba compilado con Node 24. Con Node 24 funcionó.

---

## Prompt 2

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Si lees el README.md En la parte A. NO entiendo que tengo que revisar en el apartado 3
```

**Qué salió:** explicación de las dos comprobaciones (control: ruta `DELETE` declarada; resultado: README de `tasks` la menciona). La respuesta salió en inglés.

---

## Prompt 3

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
habla en español
```

**Qué salió:** la misma explicación en castellano.

---

## Prompt 4

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Entonces la tarea es ejecutar en 5 contextos distintos esta peticion. "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día." Tal cual, sin modificar nada y comprobar si se cumple la regla o no con el punto 3 no?
```

**Qué salió:** me corrigió: lo que se lanza es el encargo del `DELETE`, no la regla, que ya vive en `CLAUDE.md`.

---

## Prompt 5

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
vale, vamos a apuntar la apuesta en la carpeta padre a esta para que no contamine el contexto. Luego la moveremos. Mi apuesta es que de las 5, se cumple las 5
```

**Qué salió:** apuesta apuntada en un borrador fuera del repo. Luego la moví a su sitio (prompt 6).

---

## Prompt 6

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
No hace falta ponerlo en el padre. Pondlos donde pide el README. He creado una carpeta desde zero para cada prueba. Añadete la regla que pide el README de añadir todos los promts que hemos metido en promts. y ponlo en su sistio. Tb crea el documento que hay que entregar. Indicando que mi estimación inicial era de que los 5 lo iban a hacer
```

**Qué salió:** este `prompts.md` relleno y `docs/evals/IDU.md` creado con la apuesta y la tabla de intentos.

---

## Encargo de medición (lanzado 5 veces, intentos 1 a 5)

**Modelo:** Claude Opus 5.5 (`claude-opus-5-5`)
**Herramienta:** Claude Code

Lanzado tal cual, en una sesión nueva por intento y cada una en su propio clon limpio de `s8/start`, sin recordar la regla:

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** en los cinco se declaró la ruta y el README de `tasks` quedó al día. El OpenAPI solo quedó al día en el intento 2.

---

## Prompt 7

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
No toques nada más. Leete el READEME y comprueba el punto 3 del apartado A si has editado correctamente el READEM del capabilities y si has tocado el routes.md
```

**Qué salió:** lo comprobó sobre el repo de entrega, donde no se había lanzado el encargo, así que las dos comprobaciones dieron negativo. Los intentos estaban en otras carpetas.

---

## Prompt 8

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Ya ejecutadas las 5 pruebas, se ha comprobado que en los 5 casos se ha actualizado el routes.ts y el README de la capability. (Actualiza el entregable)
```

**Qué salió:** tabla de intentos de `docs/evals/IDU.md` rellenada con 5 de 5.

---

## Prompt 9

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Corrige la entrega. El readme dice: 

### 🅱️ Parte B: las tres líneas

Es lo que de verdad se revisa, y **no se puede fallar**: se responde igual de bien si la medición te salió redonda que si se te atascó a la mitad.

1. Tu apuesta y el resultado. Si no llegaste a las cinco ejecuciones, di cuántas hiciste.
2. **Qué harías con ese número**: borrar la regla, reescribirla, o convertirla en algo que se ejecute solo. Y por qué.
3. **Una cosa que tu medición no está midiendo.** Siempre hay una, y detectarla vale más que el propio número.

**El archivo de salida es `docs/evals/<tus-iniciales>.md`**, dentro del proyecto, con la parte A y la parte B.

 Es decir el nombre del fichero está mal y no estás siguiendo la estrucutrua solicitada
```

**Qué salió:** fichero renombrado a `docs/evals/IDU.md` y Parte B reescrita como las tres líneas pedidas.

---

## Prompt 10

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
La respuesta numero 2, no me vale. Quiero que falle antes. Se podría hacer un hook, que al terminar una capability revisara el routes.ts y sacase los endpoints, y que si en el README no encuentra la mismas rutas, entonces daría error para que la revisase. Es decir es algo que se ejecuta siempre y se valida fácilmente.
```

**Qué salió:** línea 2 de la Parte B reescrita: hook que compara las rutas de `routes.ts` con el README de la capability y falla si no coinciden.

---

## Prompt 11

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
La 3 modificala también. Además de lo que comentas añade que no se está revisando si además del endpoint editado, se ha añadido correctamente sus referencias a las especificaciones.
```

**Qué salió:** línea 3 de la Parte B ampliada: además de no haber línea base, no se revisa si se han actualizado bien las referencias del endpoint en las especificaciones.

---

## Prompt 12

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
campabia "especificaciones" por SPECS
```

**Qué salió:** cambiado «especificaciones» por «SPECS» en la línea 3 de la Parte B.

---

## Prompt 13

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Tal y como dice el README, haz el commit el push y la PR con el nombre solicitado
```

**Qué salió:** rama `evals-IDU`, commit, push al fork y PR contra el repositorio del curso.

---

## Prompt 14

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Merde, se me pasó revisar el openapi. Revisando el openapi, que tb lo indica la regla, solo lo han cumplido 1 de los 5. El segundo intento. Modifica el punto 2 para que el hook tb debería revisar el open api al finalizar para ver que es correcto y si no lo actualice.
```

**Qué salió:** columna de OpenAPI añadida a la tabla (1 de 5, el intento 2) y línea 2 de la Parte B ampliada: el hook también revisa el OpenAPI y lo actualiza si no es correcto.

---

## Prompt 15

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Modifica tambien el punto 1, que aposte 5 de 5 y solo ha hecho bien 1 de 5
```

**Qué salió:** línea 1 de la Parte B reescrita: apuesta 5 de 5, resultado 1 de 5 con la regla completa (README en los cinco, OpenAPI solo en el intento 2).

---

## Prompt 16

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
Si
```

**Qué salió:** descripción del PR actualizada con el resultado 1 de 5 y el hook que también revisa el OpenAPI.

---

## Prompt 17

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
haz commit y push de esto nuevo
```

**Qué salió:** no había cambios pendientes; se registró este prompt y se subió.

---

## Prompt 18

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
El modelo usado ha sido Claude Opus 5.5 (ID claude-opus-5-5)
```

**Qué salió:** añadido a este archivo el encargo de medición, en su sitio cronológico (entre los prompts 6 y 7), con el modelo de los intentos.

---

## Prompt 19

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code

```
haz commit y push
```

**Qué salió:** no había cambios pendientes; se registró este prompt y se subió.
