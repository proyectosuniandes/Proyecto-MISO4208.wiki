|     Aplicación    	|  Tipo 	| Repositorio 	|
|:-----------------:	|:-----:	|:-----------:	|
|[Mantistb](https://www.mantisbt.org/)          	|  Web  	|https://github.com/mantisbt/mantisbt           	|

## Descripción
Es un sistema de gestión de incidencias para proyectos que es gratuito y libre.

![Logo Mantis](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprint1/mantis/mantis_logo_262x90.png)

## Pruebas E2E

**Caso de Pruebas**

|     MANTISTB     | E2E |
|:----------------:|-----|
| Logueo           |  X  |
| Crear Proyecto   |  X  |
| Crear Incidencia |  X  |
| Crear Usuario    |  X  |

Se realizaron pruebas E2E haciendo uso de Cypress. Las pruebas se realizaron mediante dos scripts uno con casos de pruebas positivos y otro con casos de prueba negativos:

Desde el worker estos scripts son ejecutados con el comando:

cypress run

Las pruebas sobre la aplicación Mantis se realiza sobre los cuatro casos de prueba mencionados en la tabla, con la finalidad de encuentrar una inconsistencia:

### Casos de prueba positivos

![Pruebas E2E](https://user-images.githubusercontent.com/60331068/77864839-a571a680-71f0-11ea-9395-8227f7164df6.gif)

### Casos de prueba negativos

![E2E Negative](https://user-images.githubusercontent.com/60331068/77865324-5416e680-71f3-11ea-92a0-e9d47c516075.gif)

## Pruebas RANDOM

Se realizan pruebas random haciendo uso de Cypress, utilizando un random Click con 10000 eventos sobre la aplicación, con la finalidad de encontrar las funcionalidades de la aplicaión:

Luego, se lanzan diferentes eventos aleatorios sobre la aplicación para encontar posibles bugs que esta aplicación pueda tener

### Ejecución

![Random Mantistb](images/scriptMantisSprint3.gif)

## Pruebas BDT