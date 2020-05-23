Para la implementación de Mutantes para móviles se utilizo el framework MutAPK con el cual podemos seleccionar una serie de operadores de mutación que serian aplicados a AUT móviles que se están trabajando. En la herramienta se selecciona la apk y se lanza hacia el worker de mutación, alli se crea un operators.properties que tengas los operadores seleccionados en la vista.

El worker mutation ejecuta los scripts necesarios para lanzar el comado java que se encarga de la generación del numero de APK que contengan los mutantes seleccionados.


`java -jar MutAPK-0.0.1.jar /  mutants/ extra/ . true `

La aplicación lista los mutantes creados 

![Listado Mutantes](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprintFinal/listado-mutantes.png)
`
La creación de los mutantes cuenta con una vista donde seleccionamos que APK debe servir como base:

![Crear Mutantes](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprintFinal/crear-mutantes.png)

