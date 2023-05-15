## Ventajas

1.  La integración con resemble.js es sencilla, en nuestro caso utilizamos esta herramienta de javascript, y realmente solo se debe tener una carpeta con las imágenes para comparar, se utiliza la función compareImages.
2.  La comparación de imágenes es muy precisa, puesto que la comparación se hace pixel a pixel, lo cual detecta cualquier cambio visual. De esta forma podemos determinar si el cambio en las funcionalidades tuvo un impacto muy significativo, lo cual a su ves puede traducirse en un ISSUE dentro de la aplicación.
3.  Resemble js es muy ligero, solo se tuvo instalar la paquetería npm install, y sus ajustes son sencillos de realizar, solo requiere de un archivo .config, para poder ser ejecutado.

## Desventajas

1. Falta de características avanzadas, Resemble.js no ofrece características avanzadas como la capacidad de automatizar pruebas de regresión visual en múltiples navegadores y dispositivos o la generación de informes detallados, esta parte de los informes detallados es la que mas nos impacta, por que muchas veces el análisis de imagen pixel a pixel no es siempre el mas adecuado, pueden existir otras herramientas que tomen mas variables en cuenta y que su análisis sea mas exhaustivo, por que en este caso la información que se extrae de la imagen solo se limita al análisis de pixeles.