## Diagrama de Dominio

## Diagrama de Contexto


![Diagrama de Contexto - TesterXP](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprint1/ctx_testerxp.png)

## Diagrama de Componentes


![Diseño Arquitectura Inicial - TesterXP](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprint1/diseno_init_app_testerxp.png)

### TesterXP-Front

Se manejara una interfaz web, la cual permitirá configurar y ejecutar las pruebas de acuerdo al nivel y tipo de prueba que se requiera.

### TesterXP-Core 

Componente que verificar que la configuración construida sea válida y construye el script de ejecución de pruebas para la herramienta especificada en la configuración.

### TesterXP-Reporter

Este componente permitirá al usuario visualizar las pruebas en tiempo de ejecución, al igual que información histórica de las pruebas.

### TesterXP-Worker

Componente que se encarga de ejecutar la prueba usando el framework de pruebas seleccionado en la configuración ingresada.

### TesterXP-DB

Se almacenará toda la información correspondiente a las pruebas, de tal manera que pueda ser consultada para ser visualizada por el componente Reporter

### Colas

El uso de colas se plantea para el manejo de peticiones de tal manera que todas sean atendidas sin colapsar el sistema y que no exista perdida de peiticiones.



