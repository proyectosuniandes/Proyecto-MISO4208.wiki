## Modelo de Componentes

## Descripción de Componentes

* ### TesterXP-Front React



* ### TesterXP-API

* ### TesterXP-Reporter

* ### Dispatcher y Colas
El Dispatcher permitirá recibir las peticiones y distribuirla a la cola correspondiente de acuerdo a la configuración de la prueba

![Dispatcher y Colas](https://user-images.githubusercontent.com/60331068/77825589-386aed80-70d8-11ea-8de7-da09a58e95d6.png)

El uso de colas se plantea para el manejo de peticiones de tal manera que todas sean atendidas sin colapsar el sistema y que no exista pérdida de peticiones, para cada tipo de prueba.

### Mensaje
```json
{
   "id_estrategia":1,
   "id_ejecucion":4,
   "id_prueba":4,
   "id_app":3,
   "ruta_app":"https://miso-4208-grupo3.s3.us-east-2.amazonaws.com/app/loop-1.7.11.apk",
   "tipo_prueba":"BDT",
   "parametro":null,
   "ruta_script":null
}
```
* ### TesterXP-Worker
Componente que se encarga de ejecutar la prueba que llega a la cola usando el framework de pruebas seleccionado en la configuración ingresada.
![worker](https://user-images.githubusercontent.com/60331068/77825854-fa6ec900-70d9-11ea-9c4e-f935e76330fd.png)

* ### TesterXP-DB

### Modelo de Datos

![ERD Sprint 3](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprint3/Modelo%20datos.png)

En este modelo podemos ver las siguientes entidades:

* app: Modela cada una de las aplicaciones que se van probar
* TIPO_APP: Si son web o Móvil.
* version: Versión de cada App.
* HISTORICO_PRUEBA: Representa los resultados de la ejecución de un set de pruebas.
* prueba: Modela el deck o conjunto de pruebas asociado a una aplicación.
* TIPO_PRUEBA: Tipo de Prueba.
* SCRIPT: Script de la prueba a ejecutar.
* RESULTADO: Resultados de la prueba ejecutadas.

## Diagrama de Despliegue


