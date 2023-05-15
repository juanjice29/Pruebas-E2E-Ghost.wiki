## Aplicación bajo pruebas Ghost 3.41.1

A continuación se data una explicación de cuales fueron las ventajas y desventajas del uso de cypress para realizar pruebas E2E en la aplicación de ghost(aplica para otras aplicaciones)

### Ventajas
1. Cypress cuenta con una amplia documentación y una comunidad solida para , esto nos permitió desarrollar las pruebas mas rápido, y también encontrar mas fácilmente la solución de algunos errores que se nos presentaron al momento de desarrollar los escenarios. También cuenta con la sinergia de muchas librerías.
2. Es posible ejecutar múltiples escenarios en un mismo archivo spec.js, lo que es muy útil para reutilizar código y definir funciones globales en el directorio de support. Esto ahorra mucho esfuerzo al momento de implementar escenarios que utilizan otros escenarios, lo que cumple con el patrón page object model.
3. Cypress ofrece la posibilidad de instalar librerías para generar reportes más sofisticados y elaborados. En nuestro caso, utilizamos mochawesome para generar un reporte más específico que muestra por cada funcionalidad una página web con todos los escenarios. Además, Cypress ofrece una gran variedad de herramientas para hacer capturas y grabaciones.


### Desventajas
1. Determinamos que hay escenarios bastante complejos que se pueden elaborar, como por ejemplo que dos personas editen un post al mismo tiempo, el cual es un escenario interesante, pero lastimosamente cypress no permite hacer pruebas en paralelo como si lo soporta kraken.
2. La narrativa del patrón Given-When-Then no es clara en Cypress. Aunque se puede entender mediante comentarios, no es ideal, ya que una persona de negocio o stakeholder de la aplicación que desconoce Cypress y JavaScript probablemente no podrá entender muy bien qué se está probando en la prueba. En cambio, con Kraken, esta narrativa es más fuerte y se puede entender mejor qué se está probando exactamente.
