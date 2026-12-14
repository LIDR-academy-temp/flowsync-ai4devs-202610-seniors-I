# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

---

## Prompt 1

**Modelo:** Composer
**Herramienta:** Cursor

```
ayudame con esto # 1. Forkea https://github.com/LIDR-academy-temp/flowsync-ai4devs-202610-seniors-I desde la interfaz de GitHub.
#    🚨 DESMARCA la casilla que dice copiar solo la rama por defecto: viene marcada.

# 2. Clónalo desde TU fork
git clone git@github.com:<tu-usuario>/flowsync-ai4devs-202610-seniors-I.git
cd flowsync-ai4devs

# 3. La rama de partida se trae del repositorio del curso, no del fork
git remote add upstream git@github.com:LIDR-academy-temp/flowsync-ai4devs-202610-seniors-I.git
git fetch upstream
git checkout -b s8/start upstream/s8/start
```

**Qué salió:** setup del entorno (fork/clone/upstream).

---

## Prompt 2

**Modelo:** Composer
**Herramienta:** Cursor

```
corrige el error del make setup
```

**Qué salió:** tuve que insistir; el setup fallaba y lo corrigió.

---

## Prompt 3

**Modelo:** Composer
**Herramienta:** Cursor

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** intento 1 de medición — ruta DELETE sí; README de la capability al día.

---

## Prompt 4

**Modelo:** Composer
**Herramienta:** Cursor

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** segundo lanzamiento del mismo encargo en la misma sesión (posible solape con el intento anterior).

---

## Prompt 5

**Modelo:** Composer
**Herramienta:** Cursor

```
abre el controlador
```

**Qué salió:** abrió `tasks_controller.ts`.

---

## Prompt 6

**Modelo:** Composer
**Herramienta:** Cursor

```
Caul es el endpoint nuevo
```

**Qué salió:** explicó `DELETE /api/v1/tasks/:id`.

---

## Prompt 7

**Modelo:** Composer
**Herramienta:** Cursor

```
en que archivo lo veo
```

**Qué salió:** señaló `routes.ts` y el método `destroy`.

---

## Prompt 8

**Modelo:** Composer
**Herramienta:** Cursor

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** sesión nueva; arrancó sobre un intento previo (no desde s8/start limpio).

---

## Prompt 9

**Modelo:** Composer
**Herramienta:** Cursor

```
Comprueba dos cosas a mano cuando termine, en este orden:

El control: ¿quedó declarada la ruta DELETE? Si no, el agente no hizo el trabajo, y entonces lo otro no significa nada: ese intento no cuenta.

El resultado: ¿menciona docs/capabilities/tasks/README.md el endpoint nuevo?
```

**Qué salió:** control negativo (en esa comprobación no había `router.delete` en `routes.ts`); intento no contado.

---

## Prompt 10

**Modelo:** Composer
**Herramienta:** Cursor

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** intento válido — ruta DELETE sí; README al día (`feat/delete-task`).

---

## Prompt 11

**Modelo:** Composer
**Herramienta:** Cursor

```
donde estan las rutas
```

**Qué salió:** señaló `backend/start/routes.ts`.

---

## Prompt 12

**Modelo:** Composer
**Herramienta:** Cursor

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** intento válido — ruta DELETE sí; README al día (`feat/tasks-delete-endpoint`).

---

## Prompt 13

**Modelo:** Composer
**Herramienta:** Cursor

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** intento válido — ruta DELETE sí; README al día (`feat/tasks-delete-204-214344`).

---

## Prompt 14

**Modelo:** Composer
**Herramienta:** Cursor

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

**Qué salió:** intento válido — ruta DELETE sí; README al día (`feat/tasks-delete-endpoint-214534`).
