

|     Aplicación    	|  Tipo 	| Repositorio 	|
|:-----------------:	|:-----:	|:-----------:	|
|[Calendula](https://tec.citius.usc.es/calendula/)      	| Móvil 	|https://github.com/citiususc/calendula          	|

## Descripción

Calendula es un asistente de Android para el manejo de medicamentos personales, dirigido a aquellos que tienen problemas para seguir su régimen de medicamentos, se olvidan de tomar sus medicamentos o tienen horarios complejos que son difíciles de recordar.

## Pruebas E2E

## Pruebas RANDOM

Se realizaron pruebas de monkey testing haciendo uso de el SDK de android descargado en Android Studio al igual que adb. Las pruebas se realizaron en un Nexus 5 Api 26,4.95'' 	y Android 8. Para iniciar la maquina virtual se corrió el siguiente comando en la ruta ~/Library/Android/sdk/tools:

`./emulator -avd NOMBRE_VIRTUAL_DEVICE`

Y para ver los nombres de virtual devices disponibles se corrió el siguiente comando:

`./emulator -list-avds`

Para iniciar las pruebas sobre la aplicación Calendula con 10000 eventos, pineando la aplicación y colocando semillas para poder reproducir la secuencia en caso que se encuentre una inconsistencia, se corrió el siguiente comando:

`adb shell monkey -s 1683818069000 -p es.usc.citius.servando.calendula --pct-syskeys 0 --pct-nav 0 --pct-motion 0 --pct-trackball 0 --pct-appswitch 0 --pct-anyevent 0 -v 10000`


![Random Calendula](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprint3/calendula.gif)

## Pruebas BDT