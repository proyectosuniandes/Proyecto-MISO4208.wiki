## Introducción

Para el Sprint 3 se espera la segunda versión de la herramienta TesterXP, con la implementación de los workers para los tipos de pruebas : E2E, Random y BDT, así como la programación de la interfaz gráfica para la configuración de las mismas.

## Objetivos

* Adicionar las pruebas E2E,RANDOM y BDT para las aplicaciones bajo prueba (AUT) :

    * Mantisbt - Web
    * Calendula - Móvil
    * Loop Habit Tracker - Móvil

* Implementar interfaz gráfica para el lanzamiento de pruebas E2E, RANDOM y BDT
* Implementar Worker para pruebas E2E, RANDOM y BDT
* Integración de Worker E2E,RANDOM y BDT a la herramienta TesterXP
* Implementar el modo de pruebas VRT para cada tipo de pruebas
* Reportar defectos de las AUT en el Mantis del grupo (http://34.205.41.186/mantis/login_page.php)


## Niveles y tipos de prueba

* El nivel de pruebas a ejecutar son a nivel de sistema.
* Los tipos de pruebas planeadas:

   * Pruebas End to End (E2E)
   * Pruebas Random
   * Pruebas BDT

| Tipo de Prueba | Herramienta       | Mantis | Calendula | Look Habit Tracker |
|----------------|-------------------|--------|-----------|--------------------|
| E2E Headfull   | Cypress           |   X    |           |                    |
| E2E Headless   | Cypress           |   X    |           |                    |
| Random         | Cypress - Rippers |   X    |           |                    |
| Random         | ADB - Monkeys     |        |    X      |          X         |
| BDT            |     Cucumber      |   X    |           |                    |
| BDT            |   Calabash        |        |    X      |          X         |


**Matriz Dispositivos Móviles**

|   Dispositivo           | Tamaño              |  Versión  |           Aplicación          |
|:-----------------------:|:-------------------:|:---------:|:-----------------------------:|
| Custom Phone            | 768 x 1280 dpi 320  | 4.4.4     | Calendula, Loop Habit Tracker |
| Custom Tablet           | 1536 x 2048 dpi 320 | 4.4.4     | Calendula, Loop Habit Tracker |
| Google Nexus 10         | 2560 x 1600 dpi 320 | 4.4.4     | Calendula, Loop Habit Tracker |
| Google Nexus 4          | 768 x 1280 dpi 320  | 4.4.4     | Calendula, Loop Habit Tracker |
| Google Nexus 5          | 1080 x 1920 dpi 480 | 4.4.4     | Calendula, Loop Habit Tracker |
| Google Nexus 7          | 800 x 1280 dpi 213  | 4.4.4     | Calendula, Loop Habit Tracker |
| Google Nexus 7 2013     | 1200 x 1920 dpi 320 | 4.4.4     | Calendula, Loop Habit Tracker |
| HTC One                 | 1080 x 1920 dpi 480 | 4.4.4     | Calendula, Loop Habit Tracker |
| Motorola Moto X         | 720 x 1280 dpi 320  | 4.4.4     | Calendula, Loop Habit Tracker |
| Samsung Galaxy Note 2   | 720 x 1280 dpi 320  | 4.4.4     | Calendula, Loop Habit Tracker |
| Samsung Galaxy Note 3   | 1080 x 1920 dpi 480 | 4.4.4     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S3       | 720 x 1280 dpi 320  | 4.4.4     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S4       | 1080 x 1920 dpi 480 | 4.4.4     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S5       | 1080 x 1920 dpi 480 | 4.4.4     | Calendula, Loop Habit Tracker |
| Sony Xperia Tablet Z    | 1920 x 1200 dpi 320 | 4.4.4     | Calendula, Loop Habit Tracker |
| Custom Phone            | 768 x 1280 dpi 320  | 5.0.0     | Calendula, Loop Habit Tracker |
| Custom Tablet           | 1536 x 2048 dpi 320 | 5.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 10         | 2560 x 1600 dpi 320 | 5.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 4          | 768 x 1280 dpi 320  | 5.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 5          | 1080 x 1920 dpi 480 | 5.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 6          | 1440 x 2560 dpi 560 | 5.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 7          | 800 x 1280 dpi 213  | 5.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 7 2013     | 1200 x 1920 dpi 320 | 5.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 9          | 1536 x 2048 dpi 320 | 5.0.0     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S6       | 1440 x 2560 dpi 640 | 5.0.0     | Calendula, Loop Habit Tracker |
| Sony Xperia Tablet Z    | 1920 x 1200 dpi 320 | 5.0.0     | Calendula, Loop Habit Tracker |
| Custom Phone            | 768 x 1280 dpi 320  | 5.1.0     | Calendula, Loop Habit Tracker |
| Custom Tablet           | 1536 x 2048 dpi 320 | 5.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 10         | 2560 x 1600 dpi 320 | 5.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 4          | 768 x 1280 dpi 320  | 5.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 5          | 1080 x 1920 dpi 480 | 5.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 6          | 1440 x 2560 dpi 560 | 5.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 7          | 800 x 1280 dpi 213  | 5.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 7 2013     | 1200 x 1920 dpi 320 | 5.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 9          | 1536 x 2048 dpi 320 | 5.1.0     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S6       | 1440 x 2560 dpi 640 | 5.1.0     | Calendula, Loop Habit Tracker |
| Sony Xperia Tablet Z    | 1920 x 1200 dpi 320 | 5.1.0     | Calendula, Loop Habit Tracker |
| Amazon Fire 7           | 1024 x 600 dpi 160  | 6.0.0     | Calendula, Loop Habit Tracker |
| Custom Phone            | 768 x 1280 dpi 320  | 6.0.0     | Calendula, Loop Habit Tracker |
| Custom Tablet           | 1536 x 2048 dpi 320 | 6.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 5          | 1080 x 1920 dpi 480 | 6.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 5X         | 1080 x 1920 dpi 420 | 6.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 6          | 1440 x 2560 dpi 560 | 6.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 6P         | 1440 x 2560 dpi 560 | 6.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 7 2013     | 1200 x 1920 dpi 320 | 6.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 9          | 1536 x 2048 dpi 320 | 6.0.0     | Calendula, Loop Habit Tracker |
| Google Pixel C          | 2560 x 1800 dpi 320 | 6.0.0     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S6       | 1440 x 2560 dpi 640 | 6.0.0     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S7       | 1440 x 2560 dpi 560 | 6.0.0     | Calendula, Loop Habit Tracker |
| Custom Phone            | 768 x 1280 dpi 320  | 7.0.0     | Calendula, Loop Habit Tracker |
| Custom Tablet           | 1536 x 2048 dpi 320 | 7.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 5X         | 1080 x 1920 dpi 420 | 7.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 6          | 1440 x 2560 dpi 560 | 7.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 6P         | 1440 x 2560 dpi 560 | 7.0.0     | Calendula, Loop Habit Tracker |
| Google Nexus 9          | 1536 x 2048 dpi 320 | 7.0.0     | Calendula, Loop Habit Tracker |
| Google Pixel C          | 2560 x 1800 dpi 320 | 7.0.0     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S8       | 1440 x 2960 dpi 480 | 7.0.0     | Calendula, Loop Habit Tracker |
| Amazon Fire 7           | 1024 x 600 dpi 160  | 7.1.0     | Calendula, Loop Habit Tracker |
| Amazon Fire HD 8        | 1280 x 800 dpi 213  | 7.1.0     | Calendula, Loop Habit Tracker |
| Custom Phone            | 768 x 1280 dpi 320  | 7.1.0     | Calendula, Loop Habit Tracker |
| Custom Tablet           | 1536 x 2048 dpi 320 | 7.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 5X         | 1080 x 1920 dpi 420 | 7.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 6          | 1440 x 2560 dpi 560 | 7.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 6P         | 1440 x 2560 dpi 560 | 7.1.0     | Calendula, Loop Habit Tracker |
| Google Nexus 9          | 1536 x 2048 dpi 320 | 7.1.0     | Calendula, Loop Habit Tracker |
| Google Pixel            | 1080 x 1920 dpi 420 | 7.1.0     | Calendula, Loop Habit Tracker |
| Google Pixel C          | 2560 x 1800 dpi 320 | 7.1.0     | Calendula, Loop Habit Tracker |
| Google Pixel XL         | 1440 x 2560 dpi 560 | 7.1.0     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S6       | 1440 x 2560 dpi 640 | 7.1.0     | Calendula, Loop Habit Tracker |
| Samsung Galaxy S7       | 1440 x 2560 dpi 560 | 7.1.0     | Calendula, Loop Habit Tracker |
| Custom Phone            | 768 x 1280 dpi 320  | 8.0       | Calendula, Loop Habit Tracker |
| Custom Tablet           | 1536 x 2048 dpi 320 | 8.0       | Calendula, Loop Habit Tracker |
| Google Nexus 5X         | 1080 x 1920 dpi 420 | 8.0       | Calendula, Loop Habit Tracker |
| Google Nexus 6          | 1440 x 2560 dpi 560 | 8.0       | Calendula, Loop Habit Tracker |
| Google Nexus 6P         | 1440 x 2560 dpi 560 | 8.0       | Calendula, Loop Habit Tracker |
| Google Pixel            | 1080 x 1920 dpi 420 | 8.0       | Calendula, Loop Habit Tracker |
| Google Pixel 2          | 1080 x 1920 dpi 420 | 8.0       | Calendula, Loop Habit Tracker |
| Google Pixel 2 XL       | 1440 x 2880 dpi 560 | 8.0       | Calendula, Loop Habit Tracker |
| Google Pixel C          | 2560 x 1800 dpi 320 | 8.0       | Calendula, Loop Habit Tracker |
| Google Pixel XL         | 1440 x 2560 dpi 560 | 8.0       | Calendula, Loop Habit Tracker |
| Samsung Galaxy S7       | 1440 x 2560 dpi 560 | 8.0       | Calendula, Loop Habit Tracker |
| Samsung Galaxy S8       | 1440 x 2960 dpi 480 | 8.0       | Calendula, Loop Habit Tracker |
| Samsung Galaxy S9       | 1440 x 2960 dpi 560 | 8.0       | Calendula, Loop Habit Tracker |
| Amazon Fire HD 10       | 1920 x 1200 dpi 240 | 9.0       | Calendula, Loop Habit Tracker |
| Custom Phone            | 768 x 1280 dpi 320  | 9.0       | Calendula, Loop Habit Tracker |
| Custom Tablet           | 1536 x 2048 dpi 320 | 9.0       | Calendula, Loop Habit Tracker |
| Google Pixel            | 1080 x 1920 dpi 420 | 9.0       | Calendula, Loop Habit Tracker |
| Google Pixel 2          | 1080 x 1920 dpi 420 | 9.0       | Calendula, Loop Habit Tracker |
| Google Pixel 2 XL       | 1440 x 2880 dpi 560 | 9.0       | Calendula, Loop Habit Tracker |
| Google Pixel 3          | 1080 x 2160 dpi 440 | 9.0       | Calendula, Loop Habit Tracker |
| Google Pixel 3 XL       | 1440 x 2960 dpi 560 | 9.0       | Calendula, Loop Habit Tracker |
| Google Pixel 3a         | 1080 x 2220 dpi 420 | 9.0       | Calendula, Loop Habit Tracker |
| Google Pixel XL         | 1440 x 2560 dpi 560 | 9.0       | Calendula, Loop Habit Tracker |
| Huawei P30 Pro          | 1080 x 2340 dpi 360 | 9.0       | Calendula, Loop Habit Tracker |
| Samsung A10             | 720 x 1520 dpi 260  | 9.0       | Calendula, Loop Habit Tracker |
| Samsung A50             | 1080 x 2340 dpi 400 | 9.0       | Calendula, Loop Habit Tracker |
| Samsung Galaxy Note 10+ | 1440 x 3040 dpi 480 | 9.0       | Calendula, Loop Habit Tracker |
| Samsung Galaxy S10      | 1440 x 3040 dpi 560 | 9.0       | Calendula, Loop Habit Tracker |
| Samsung Galaxy S8       | 1440 x 2960 dpi 480 | 9.0       | Calendula, Loop Habit Tracker |
| Samsung Galaxy S9       | 1440 x 2960 dpi 560 | 9.0       | Calendula, Loop Habit Tracker |
| Xiaomi Redmi Note 7     | 1080 x 2340 dpi 420 | 9.0       | Calendula, Loop Habit Tracker |


**Matriz Navegadores**

|   Navegador   |    Versión    | Aplicación |
|:-------------:|:-------------:|:----------:|
| Firefox       |     72.0.2    | Mantistb   |
| Google Chrome | 80.0.3987.116 | Mantistb   |


## Presupuesto

* El equipo de trabajo esta compuesto por cuatro (4) ingenieros con un presupuesto semanal de 9 horas cada uno.
* El tiempo de horas máquina esta en 144 horas por sprint.
* Cada integrante del grupo cuenta con una máquina con las herramientas necesarias.
* El software utilizado hasta ahora en OpenSource lo cual no genera costo.
* El sprint tendrá una duración de tres (3) semanas.

## Infraestructura

Se cuenta con cuatro computadores para la ejecución del proyecto, estos tienen las siguientes características:

**Computador No. 1:**

| Característica| Descripción                        |
|-------------------|---------------------------|
| **Marca**| Hewlett-Packard (HP)       |
| **Procesador**| Intel Core i5-5675R       |
| **Disco Duro**        | 256 GB                    |
| **Memoria RAM**| 16 GB                     |
| **Sistema Operativo** | Linux Ubuntu - Windows 10 |

**Computador No. 2:**

| Característica| Descripción                        |
|-------------------|---------------------------|
| **Marca**| ASUS       |
| **Procesador**| Intel Core i7-8550U 4.0 Ghz       |
| **Disco Duro**        | 1 TB                    |
| **Memoria RAM**| 12 GB                     |
| **Sistema Operativo** | Linux Ubuntu - Windows 10 |

**Computador No. 3:**

| Característica| Descripción                        |
|-------------------|---------------------------|
| **Marca**| Hewlett-Packard (HP)       |
| **Procesador**| Intel Core i5       |
| **Disco Duro**        | 1 TB                    |
| **Memoria RAM**| 8 GB                     |
| **Sistema Operativo** | Linux Ubuntu - Windows 10 |

**Computador No. 4:**

| Característica| Descripción                        |
|-------------------|---------------------------|
| **Marca**| ASUS       |
| **Procesador**| Intel Core i5       |
| **Disco Duro**        | 500 GB                    |
| **Memoria RAM**| 16 GB                     |
| **Sistema Operativo** | Linux Ubuntu - Windows 10 |