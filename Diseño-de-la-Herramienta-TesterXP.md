## Diagrama de Contexto


![Diagrama de Contexto - TesterXP](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprint1/arquitectura/ctx_testerxp.png)

La solución a desarrollar para la solicitud y ejecución de pruebas, será una aplicación web, la cual hará uso de una BD alojada en AWS en donde persistirá la información de los requerimientos. De igual manera, se tendrá un bucket de almacenamiento para los scripts de pruebas a ejecutar; este último, debe tener conexión con el web server en donde se encuentra alojado el sitio.

El web server tendrá una conexión a la colas en AWS en donde se enviará el mensaje de la solicitud. Este mensaje podrá ser accedido por el worker que tiene la responsabilidad de atender las solicitudes de acuerdo al tipo de prueba. Atendido el mensaje, el worker realizará la preparación del ambiente para la posterior ejecución del script de prueba.

## Diagrama de Componentes


![Diseño Arquitectura Inicial - TesterXP](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprint1/arquitectura/diseno_init_app_testerxp.png)

El proceso inicia al momento de realizar la creación de una solicitud de pruebas de acuerdo a una estrategia de pruebas, esta solicitud es validada y procesada y luego se envía a la cola donde el worker obtendrá el siguiente mensaje de la cola. Este último, tomará la información de la solicitud y ejecutará el script de prueba.

## Descripción de Componentes

### TesterXP-Front

Se manejara una interfaz web, la cual permitirá configurar y ejecutar las pruebas de acuerdo al nivel y tipo de prueba que se requiera.

### TesterXP-Core 

Componente que verificar que la configuración construida sea válida y construye el script de ejecución de pruebas para la herramienta especificada en la configuración.

### TesterXP-Reporter

Este componente permitirá al usuario visualizar las pruebas en tiempo de ejecución, al igual que información histórica de las pruebas.

### TesterXP-Worker

Componente que se encarga de ejecutar la prueba que llega a la cola usando el framework de pruebas seleccionado en la configuración ingresada.

### TesterXP-DB

Se almacenará toda la información correspondiente a las pruebas, de tal manera que pueda ser consultada para ser visualizada por el componente Reporter.

### Colas

El uso de colas se plantea para el manejo de peticiones de tal manera que todas sean atendidas sin colapsar el sistema y que no exista perdida de peticiones.

## Diagrama de Dominio


![Diagrama de Dominio](https://user-images.githubusercontent.com/60331068/74587129-c1144b00-4fbc-11ea-82de-4185e7764fe0.png)



