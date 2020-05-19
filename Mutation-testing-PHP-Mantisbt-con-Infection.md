# ¿Qué es Infection?
Infection es un framework de mutation testing para PHP basado en mutaciones AST (Abstract Syntax Tree). Funciona como una herramienta CLI y se puede ejecutar desde la raíz de su proyecto.

Infection actualmente soporta frameworks de pruebas PHPUnit, PhpSpec y Codeception, requiere tener instalado PHP 7.1+ y Xdebug/phpdbg/pcov.

En pocas palabras,

* ejecuta el conjunto de pruebas para ver si todas las pruebas pasan
* muta el código fuente con un conjunto de mutadores predefinidos (operadores de mutación)
* para cada mutante (código modificado con un cambio) ejecuta las pruebas que cubren la línea cambiada
* analiza si las pruebas comienzan a fallar
* recoge los resultados de mutantes muertos, escapados, errores y tiempos de espera