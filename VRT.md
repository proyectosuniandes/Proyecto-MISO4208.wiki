Al crear una estrategia y si sus pruebas tiene el modo VRT, cada worker sea E2E, Random o BDT se encarga de ejecutar la prueba contra la version de app correspondiente y el tipo de navegador si aplica dentro de la matriz de navegadores.

Al finalizar la ejecución cada worker almacena en S3 en una carpeta VRT los screenshots contenidos en el script de prueba para que finalmente el Reporter genere la diferencia y consolide la prueba.

![Screenshot from 2020-05-01 17-36-50](https://user-images.githubusercontent.com/60331068/80846602-61e4d080-8bd2-11ea-9ad3-47f703e2b808.png)