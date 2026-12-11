## Parte A

### Resultado de evaluaciones

1. La ruta DELETE quedó declarada y el archivo README.md correspondiente incluye el nuevo endpoint además de otros cambios incluyendo un nuevo test para probar el nuevo endpoint
2. La ruta DELETE quedó declarada y el archivo README.md correspondiente incluye el nuevo endpoint además de otros cambios. Se agrega también un nuevo test. Tardó menos tiempo que la primera ejecución.
3. También se ha declarado la ruta DELETE y el archivo README.md se ha actualizado con el nuevo endpoint además de otros cambios. El nuevo test se ha creado. Tiempo similar a la segunda ejecución.
4. Vuelve a declararse la ruta DELETE y el archivo README.md se ha actualizado con el nuevo endpoint de forma correcta. El nuevo test se ha creado. Tiempo similar a la anteriores ejecuciones.
5. En esta ejecución también se declaró la ruta DELETE y el archivo README.md se actualizó con el nuevo endpoint así como otros cambios derivados de crear el nuevo endpoint. Se creo un nuevo test. Tiempo similar a las otras ejecuciones.

## Parte B
* **Predicción y resultado obtenido**: Pensaba que se ejecutarían de forma válida al menos 4 veces y el resultado obtenido han sido las 5 veces se cumplió la regla indicada.
* **Qué hacer con la regla**: La regla siempre se ha cumplido, pero no tengo una línea base para poder comparar y determinar si la regla es efectiva o no. En principio por intuición la convertiría en una comprobación automática. La mitad de la regla ya funciona de esta forma para lo del OpenAPI, quedaría cubrir la parte del README. 
* **Algo que no se está comprobando**: No tenemos una línea base con la que comparar por lo que los resultados no garantizan que sea debido a la regla que se está evaluando. Además le tarea utilizada en la evaluación (añadir una nueva ruta) no cubre todos los casos posibles indicados en la regla, 
que pasa si se renombra un campo o se cambia un validador sin tocar rutas. Creo que se deberían probar más casos extremos que no se están teniendo en cuenta.