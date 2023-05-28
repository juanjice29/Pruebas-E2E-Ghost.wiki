# Pruebas E2E para la aplicación de ghost.

Hola a continuación se mostrara el resultado general de la semana 1 en el uso de herramientas para la estrategia de pruebas que se ha adoptado, para la aplicación bajo pruebas de ghost.
### Registro de incidencias.

Se considero un umbral para determinar que la diferencia visual es demasiado significativa para considerarse un error, este umbral es del 6%, en el rawMisMatchPercentage.Las incidencias están en la sección de ISSUES del proyecto de github.

### Documento de la estrategia final.
[Documento estrategia final](https://docs.google.com/document/d/1SnngHkIRucRgDwPfzqZnRrVSBuJS-xC4ViSZFKC00B4/edit?usp=sharing)

### Apis de automatización y lenguajes de especificación.

#### [Ventajas y Desventajas de Kraken](Ventajas_y_Desventajas_de_Kraken)

#### [Ventajas y Desventajas de Cypress](Ventajas_y_Desventajas_de_Cypress)

### VTR.

En nuestro caso, modificamos todos los escenarios en cypress para tomar screenshots, mientras que en kraken utilizamos los screenshots que se generan por defecto. Los 10 escenarios que se deben correr sobre la nueva versión, se tomaron de cypress, es decir en cypress tenemos unos nuevos escenarios que nos arrojaron los screenshots para comparar con la versión anterior.

Las últimos resultados obtenidos se encuentran en la carpeta <b> Cypress/cypress/results/Resemble_2023-05-15T02.36.09.470Z</b> 

#### [Ventajas y Desventajas de ResembleJS](Ventajas_y_Desventajas_de_resemble)

#### [Ventajas y Desventajas de BackstopJS](Ventajas_y_Desventajas_de_backstop)

Link del video 👍 : https://www.youtube.com/watch?v=q8AyDg3xtcw

### Generación de Datos aleatorios

#### [Planeación de 120 escenarios](Planeacion_de_120_escenarios)
#### [Estrategias utilizadas](Estrategias_Utilizadas)

* En el Readme de cypress en la ultima seccion hay mas informacion sobre como ejecutar estos escenarios.
* Se encontraron **10 incidencias**, los cuales se encuentran registradas en la sección de ISSUES, enumeradas de la 001 a la 010.
* Como conclusión, al utilizar un pool de datos completamente aleatorio, se simplifica el uso de la herramienta, pero surge un problema: los resultados no son deterministas. Esto significa que una prueba puede ser exitosa en una ejecución, pero en la siguiente ejecución podría no funcionar debido a detalles específicos del sistema o casos muy particulares que generan errores. En contraste, al utilizar un pool de datos a priori o dinámico, es más fácil replicar escenarios que fallaron.

* Por ejemplo, en este ejercicio, nos encontramos con un caso en el que a veces la prueba funcionaba cuando creamos un tag con un slug generado por Faker. Sin embargo, si Faker generaba una palabra con espacios o alguna letra en mayúscula, la prueba fallaba. En este caso, al utilizar un pool de datos a priori o dinámico, podríamos haber creado casos específicos para manejar estas situaciones y asegurarnos de que la prueba sea más robusta.

<h2>Funciones y escenarios</h2>

<p>Las funcionalidads y escenarios escogidos fueron los siguientes, adicionalmente los escenarios marcados con el simbolo <b>V4</b> , fueron escogidos para ser ejecutados sobre la version 4 de ghost(un total de 10 escenarios para ejecutarse sobre la version 4 de ghost):</p>
<ul>
    <li>1.Hacer Login
        <ul>
            <li>Con mi usuario y contraseña de ghost quiero hacer login en la pagina. <b>V4</b> </li>
            <li>Con mi usuario y contraseña de ghost quiero hacer login en la pagina utilizando una contraseña incorrecta. <b>V4</b> </li>
            <li>Con mi usuario y contraseña de ghost quiero hacer login en la pagina haciendo inyeccion de codigo. <b>V4</b> </li>
        </ul>
    </li>
     <li>2.Crear un Tag
        <ul>
            <li>Con mi usuario de ghost creo un Tag. <b>V4</b> </li>
            <li>Con mi usuario de ghost creo un Tag sin titulo y luego lo corrijo. <b>V4</b> </li>
            <li>Con mi usuario de ghost creo un Tag con un nombre que ya exista</li>
         </ul>
    </li>
     <li>3.Enviar e-mail de invitacion al staff 
        <ul>
            <li>Con mi usuario de ghost quiero enviar una invitacion a un email</li>
            <li>Con mi usuario de ghost quiero enviar una invitacion a un email con email invalido</li>
            <li>Con mi usuario de ghost quiero enviar una invitacion a un email ya existente en las invitaciones</li>
            <li>Con mi usuario de ghost quiero enviar una invitacion a un email con un rol dirente</li>
         </ul>
    </li>
     <li>4.Crear una página
        <ul>
            <li>Con mi usuario de ghost quiero crear una página. <b>V4</b></li>
            <li>Con mi usuario de ghost quiero crear una página sin descripción. <b>V4</b></li>
            <li>Con mi usuario de ghost quiero crear una página sin título. <b>V4</b></li>
            <li>Con mi usuario de ghost quiero crear un post y asignarla a un tag. <b>V4</b></li>
            <li>Con mi usuario de ghost quiero crear una página y asignarla a un tag, usuario y extracto. <b>V4</b></li>
            <li>Con mi usuario de ghost quiero crear una página y programarla para que se publique en una fecha específica</li>
         </ul>
    </li>
     <li>5.Crear un Post
        <ul>
            <li>Con mi usuario de ghost quiero crear un post</li>
            <li>Con mi usuario de ghost quiero crear un post sin descripción</li>
            <li>Con mi usuario de ghost quiero crear un post sin título</li>
            <li>Con mi usuario de ghost quiero crear un post y asignarlo a un tag</li>
         </ul>
    </li>
</ul>

### Versión final estrategia de pruebas
Las pruebas exploratorias se pueden observar en el siguiente excel:
[Visualizar el excel de pruebas exploratorias](https://docs.google.com/spreadsheets/d/1TDQ6rUI5Z5zDQlpxrbDdT5P7dxPezxSzRcBSsZ8JPTA/edit#gid=1808758945)

Lista de funcionalidades analizadas en pruebas exploratorias:
<ul>
<li>
Generar e-mail para staff
</li>
<li>
Generar e-mail para staff sin ingresarlo
</li>
<li>
Crear vista
</li>
<li>
Crear vista vacía
</li>
<li>
Cambiar encabezado y pie de página
</li>
<li>
Cambiar encabezado y pie de página e irse sin guardar
</li>
<li>
Visualizar sitio web sin iniciar sesión
</li>
<li>
Visualizar sitio web registrándome e iniciando sesión
</li>
<li>
Crear y administrar usuario del staff
</li>
<li>
Crear un usuario del staff vacío
</li>
<li>
Crear un post con titulo y texto
</li>
<li>
Crear un post con titulo, texto vacio y solo previsualizarlo
</li>
<li>
Relacionar un post en la barra de navegacion
</li>
<li>
Relacionar un elemento no existente en la barra de navegacion
</li>
<li>
Perfil de usuario ghost
</li>
<li>
Perfil de usuario ghost incluir red social de facebook
</li>
<li>
Crear un tag
</li>
<li>
Crear un tag sin titulo
</li>
<li>
Olvide mi contraseña
</li>
<li>
Añadir html a un post
</li>
<li>
Añadir html a un post con estilos
</li>
</ul>