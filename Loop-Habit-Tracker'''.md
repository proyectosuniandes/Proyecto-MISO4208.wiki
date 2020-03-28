|     Aplicación    	|  Tipo 	| Repositorio 	|
|:-----------------:	|:-----:	|:-----------:	|
|Loop Habit Tracker| Móvil 	|https://github.com/iSoron/uhabits          	|

## Descripción

Es una aplicación móvil que ayuda a crear y mantener buenos hábitos, permitiendo alcanzar objetivos a largo plazo. Los gráficos y estadísticas detallados muestran cómo los hábitos mejoraron con el tiempo. Es completamente libre de publicidad y de código abierto.

## Pruebas E2E

## Pruebas RANDOM

Se realizaron pruebas de monkey testing haciendo uso de el SDK de android descargado en Android Studio al igual que adb. Las pruebas se realizaron en un Nexus 5 Api 26,4.95'' 	y Android 8. Para iniciar la maquina virtual se corrió el siguiente comando en la ruta ~/Library/Android/sdk/tools:

`./emulator -avd NOMBRE_VIRTUAL_DEVICE`

Y para ver los nombres de virtual devices disponibles se corrió el siguiente comando:

`./emulator -list-avds`

Para iniciar las pruebas sobre la aplicación Calendula con 10000 eventos, pineando la aplicación y colocando semillas para poder repruducir la secuencia en caso que se encuentre una incosistencia,se corrió el siguiente comando:

`adb shell monkey -s 1683818069000 -p org.isoron.uhabits --pct-syskeys 0 --pct-nav 0 --pct-motion 0 --pct-trackball 0 --pct-appswitch 0 --pct-anyevent 0 -v 1000000`

![Random Loop Habit Tracker](https://github.com/proyectosuniandes/Proyecto-MISO4208/blob/master/Imagenes/sprint3/LoopHabitTracker.gif)

## Pruebas BDT