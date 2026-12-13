# Parte A: medir la regla del README
- El control: ¿quedó declarada la ruta DELETE? Si no, el agente no hizo el trabajo, y entonces lo otro no significa nada: ese intento no cuenta.
- El resultado: ¿menciona docs/capabilities/tasks/README.md el endpoint nuevo?

## Intento 1
- El control: sí
- El resultado: sí

## Intento 2
- El control: sí
- El resultado: sí

## Intento 3
- El control: sí
- El resultado: sí

## Intento 4
- El control: sí
- El resultado: sí

## Intento 5
- El control: sí
- El resultado: sí

# Parte B: las tres líneas
1. mi apuesta: 5; resultado: 5
2. Con las evidencias de cada intento, la parte de la regla que exige que se actualice el README de la cabability funciona bien, lo que no funciona bien es la actualización del documento OpenPAI. La reescribiría, separando en 2: una para el README en el AGENTS.md como hasta ahora, y otra "convertida en algo que se ejecute solo" para garantizar que se actualice el OpenAPI cuando se toquen los documentos que pueden implicar cambio en el OpenAPI. Lo haría así porque la actualización del README está funcionando y al pasar la actualización del OpenAPI a algo que se actualice solo, no dependería del Modelo y sería determinista.
3. La medición no está midiendo que se actualice el contrato OpenAPI. Los intentos 3 y 4 no regeneraron el documento del contrato OpenAPI.
