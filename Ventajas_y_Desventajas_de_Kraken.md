## Aplicación bajo pruebas Ghost 3.41.1

A continuación se data una explicación de cuales fueron las ventajas y desventajas del uso de la api de automatización Kraken para realizar pruebas E2E en la aplicación de ghost(aplica para otras aplicaciones)

### Ventajas
1. Es una api compacta y sencilla de instalar, además de que ofrece una amplia cobertura y compatibilidad con lenguajes de programación. Esto facilita el trabajo de los desarrolladores, en nuestro caso trabajamos con JavaScript.
2. Ejecución de escenarios en paralelo, esto da la posibilidad de crear escenarios de prueba sofisticados, además por lo que pudimos entender también soporta diferentes dispositivos.
3. La API de automatización de Kraken utiliza una narrativa sólida basada en el patrón Given-When-Then, lo que facilita la comprensión de los escenarios de prueba, incluso para personas que no tienen experiencia en desarrollo de software. Esta estructura clara y organizada hace que el código sea más legible y fácil de entender, lo que a su vez mejora la mantenibilidad y escalabilidad de los escenarios de prueba.
4. Kraken cuenta con una interfaz de reportes integrada muy útil, que proporciona informes detallados y valiosos sobre los resultados de las pruebas. Los reportes generados son claros y fáciles de entender, lo que permite identificar rápidamente los errores y fallas, así como también comprender lo que se está probando.

### Desventajas
1. Aunque Kraken es una herramienta potente, en nuestro caso encontramos algunas dificultades para realizar múltiples escenarios de prueba en una misma funcionalidad. No pudimos probar diferentes escenarios en una sola iteración y tampoco fue posible probar varias funcionalidades en un solo proceso. Como resultado, tuvimos que ejecutar cada escenario por separado, lo que generó unos 20 reportes diferentes. Sin embargo, entendemos que esto pudo haber sido un error temporal de Kraken y puede que no sea una limitación de la herramienta en sí.
2. Una de las limitaciones que encontramos al utilizar Kraken fue la documentación limitada y la falta de ejemplos que exploren todo el potencial de la herramienta. Esto dificultó la comprensión de ciertos conceptos y nos llevó más tiempo del esperado para generar algunos escenarios. A pesar de esto, pudimos superar estos obstáculos y logramos crear pruebas efectivas con Kraken.