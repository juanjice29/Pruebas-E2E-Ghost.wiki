# Estrategias utilizadas

## Estrategia para la estructura del proyecto
Lo primero que definimos fue , ¿Cómo organizamos las carpetas de nuestro proyecto?, entonces primero seguimos trabajando sobre la carpeta `cypress/e2e` y tenemos un folder por cada funcionalidad, sobre cada folder de cada funcionalidad creamos un archivo para cada estrategia de generación de datos como se muestra en la siguiente imagen:

![image](https://github.com/juanjice29/Pruebas-E2E-Ghost/assets/123905839/36621cd2-af44-4f22-8066-dcff67b1e235)

Luego concluimos que debido a la naturaleza de estas pruebas y a la cantidad de escenarios, era necesario reutilizar muchas veces la misma función, por ejemplo: "voy a crear un tag, con datos aleatorios o con datos a priori", entonces creamos varias funciones para cada funcionalidad de ghost en el archivo `support/commands.js`, la idea de estas funciones es que sean reutilizables en cualquier escenario, volviendo al ejemplo de la creacion del tag, su funcionalidad luce de la siguiente manera:

![image](https://github.com/juanjice29/Pruebas-E2E-Ghost/assets/123905839/49d2a6d0-7c23-4199-bbef-e0d4e49ef371)

De esta manera la funcionalidad queda libre de los sets de datos que vamos a probar, tal ves una mejora a futuro seria no incluir los asserts en estas funciones globales ya que esto puede limitar un poco la utilidad de la misma. Observemos que esta función recibe los parámetros que se van a probar para crear tag (nombre,slug,descripcion,color) y es indiferente del set de datos que le enviemos. La utilidad se ve representada en la siguiente imagen, donde observamos que podemos llamar muchas veces a esta función como si fueran escenarios diferentes, enviándole diferentes escenarios de datos , los cuales recordemos están definidos en la planeación de los 120 escenarios:

![image](https://github.com/juanjice29/Pruebas-E2E-Ghost/assets/123905839/e8979500-1e6d-4440-9a77-3bb1c57e28fb)

(Este ejemplo del for, solo fue posible para los escenarios con generación de data a priori)

## Estrategia para la generación de datos 

Primero definimos una fuente de datos en nuestro caso para la estrategia a priori y dinámico es un archivo json que generamos con la herramienta de mockaroo, para la generación aleatoria utilizamos faker.js, utilizamos una carpeta llamada data donde guardamos los archivos json `cypress/e2e/data`

![image](https://github.com/juanjice29/Pruebas-E2E-Ghost/assets/123905839/399c2a9a-4b45-43f5-a30b-cb4b6e0a9a36)

El archivo `a_priori_data.json` contiene el set de datos a priori y `data_mockaroo.json` contiene el set de datos a priori. Lo cual nos lleva a la siguiente pregunta, **¿En que se diferencia para nosotros a priori y dinámico?** , nuestro set a priori, tiene un registro por cada escenario especial que queremos ejecutar, como se ve en la siguiente imagen, cada escenario tiene un set de datos con la combinación previamente predefinida y por consiguiente el escenario siempre será el mismo:

![image](https://github.com/juanjice29/Pruebas-E2E-Ghost/assets/123905839/125eca2b-cd31-4f6f-a4c2-7bb7b0093256)

Mientras que nuestro set de datos dinámico (pseudo aleatorio), tiene 1000 registros donde cada registro es un objeto que contiene una combinación de los datos que superan fronteras o casos especiales e incluso también datos que pertenecen al conjunto **happy path**. Nosotros utilizamos el siguiente conjunto de datos:

![image](https://github.com/juanjice29/Pruebas-E2E-Ghost/assets/123905839/85cb9e6b-0815-4429-9920-80f603f1cccc)

Luego al momento de necesitar un dato lo que hacemos es con ayuda de un numero aleatorio, llamar a un ejemplo de el pool de datos dinámico, de la siguiente forma:

![image](https://github.com/juanjice29/Pruebas-E2E-Ghost/assets/123905839/d250f06d-a38a-4337-af03-6c0e0272a3ca)

Finalmente para la estrategia de datos totalmente aleatoria se construyeron los mismos casos de prueba(escenarios) pero con la librería faker, y utilizando las funciones definidas en commons.js se pasaban por parámetros los datos generados: 

![image](https://github.com/juanjice29/Pruebas-E2E-Ghost/assets/123905839/0360eeb0-a8b7-457d-b065-f4e3c28760f4)


