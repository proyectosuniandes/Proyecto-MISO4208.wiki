## Modelo de Componentes
![Componentes Sprint 2](https://user-images.githubusercontent.com/60331068/75126890-ff2f0000-5689-11ea-88a9-04e02b51e3b6.png)
El proceso inicia al momento de realizar la creación de una solicitud de pruebas de acuerdo a una estrategia de pruebas, esta solicitud es validada y procesada y luego se envía a la cola donde el worker obtendrá el siguiente mensaje de la cola. Este último, tomará la información de la solicitud y ejecutará el script de prueba.

## Descripción de Componentes

### TesterXP-Front React

Se manejara una interfaz web, la cual permitirá configurar y ejecutar las pruebas de acuerdo al nivel y tipo de prueba que se requiera.

### TesterXP-API

Componente que verificar que la configuración construida sea válida y construye el script de ejecución de pruebas para la herramienta especificada en la configuración.

### TesterXP-Reporter

Este componente permitirá al usuario visualizar las pruebas en tiempo de ejecución, al igual que información histórica de las pruebas.

### Dispatcher

Permitirá recibir las peticiones y distribuirla a la cola correspondiente de acuerdo a la configuración de la prueba

### Colas

El uso de colas se plantea para el manejo de peticiones de tal manera que todas sean atendidas sin colapsar el sistema y que no exista pérdida de peticiones, para cada tipo de prueba.

### TesterXP-Worker

Componente que se encarga de ejecutar la prueba que llega a la cola usando el framework de pruebas seleccionado en la configuración ingresada.

### TesterXP-DB

Se almacenará toda la información correspondiente a las pruebas, de tal manera que pueda ser consultada para ser visualizada por el componente Reporter.

### Almacenamiento de Archivos

Se almacenarán los scripts de pruebas así como resultados para el componente Reporter.

## Modelo de Datos
![ERD Sprint 2](https://user-images.githubusercontent.com/60331068/75128201-04dc1400-5691-11ea-92e9-c0ac0ca95966.png)

En este modelo podemos ver las siguientes entidades:

* APP: Modela cada una de las aplicaciones que se van probar
* TIPO_APP: Si son web o Móvil.
* VERSION: Versión de cada App.
* HISTORICO_PRUEBA: Representa los resultados de la ejecución de un set de pruebas.
* PRUEBA: Modela el deck o conjunto de pruebas asociado a una aplicación.
* TIPO_PRUEBA: Tipo de Prueba.
* SCRIPT: Script de la prueba a ejecutar.

## Diagrama de Despliegue

