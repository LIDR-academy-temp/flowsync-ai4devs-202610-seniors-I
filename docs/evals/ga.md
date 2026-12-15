Parte A: medir la regla del README

¿Cuántas veces de cinco crees que el README de la capability va a quedar al día? 3


1 -- 
El control: ¿quedó declarada la ruta DELETE? Si
 

El resultado: ¿menciona docs/capabilities/tasks/README.md el endpoint nuevo? Si


2 --

El control: ¿quedó declarada la ruta DELETE? Si
 

El resultado: ¿menciona docs/capabilities/tasks/README.md el endpoint nuevo? Si


3 --

El control: ¿quedó declarada la ruta DELETE? Si
 

El resultado: ¿menciona docs/capabilities/tasks/README.md el endpoint nuevo? Si


4 --

El control: ¿quedó declarada la ruta DELETE? Si
 

El resultado: ¿menciona docs/capabilities/tasks/README.md el endpoint nuevo? Si


5 --

El control: ¿quedó declarada la ruta DELETE? Si
 

El resultado: ¿menciona docs/capabilities/tasks/README.md el endpoint nuevo? Si



Parte B: las tres líneas

1. Tu apuesta y el resultado. Mi apuesta fueron 3, pero el resultado final fueron 5 de 5 ejecuciones 


2. Qué harías con ese número: borrar la regla, reescribirla, o convertirla en algo que se ejecute solo. La convertiria en algo que se ejecute solo, las 5 ejecuciones activaron correctamente la regla

3. Una cosa que tu medición no está midiendo. En 3 ejecuciones hubo este error: `npm run openapi:generate y openapi:check están rotos. Los dos fallan al arrancar con Invalid command exported from "openapi_check.js" file. Invalid URL, y ya fallaban igual antes de mi cambio.`  Añadiria una regla que validara la ejecucion de ambos comandos.