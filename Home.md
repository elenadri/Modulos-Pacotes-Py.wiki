# **Módulos y paquetes en Python**
## Elena Adriana Moura Bueno 
### informática para internet  –Instituto Federal Sul-Rio-Grandense (IFSUL)           Santana do livramento – RS – Brasil
Los módulos y los paquetes son conceptos básicos para trabajar con Python, un módulo se considera un directorio que contiene varios archivos del lenguaje. Un paquete en Python es un directorio que contiene módulos de Python.Al crear un paquete, además de organizar nuestro programa, tenemos la posibilidad de importar los módulos de forma flexible.
Introducción. En este artículo se explicará de forma breve y abrangente el concepto además de la  forma de utilización de módulos y paquetes en el lenguaje de programación Python, de tal forma que al finalizarlo se alcance el objetivo de comprender el asunto 

**Módulos en Python**

En el lenguaje Python, los módulos no son más que códigos fuente que podemos importar en nuestros scripts. Estos archivos pueden tener cualquier estructura de Python y se ejecutan en el momento que se importan. Si es necesario ejecutar el módulo nuevamente durante la ejecución del programa, podemos utilizar la función reload().
Los módulos se compila cuando se importan por primera vez y se almacenan en un archivo de extensión .pyc o .pyo. Ellos tienen espacio de nombres propio y aceptan Doc Strings. Poseen arquitectura Singleton, es decir, sólo una instancia se carga en la memoria y está disponible para el programa de forma global. El intérprete localiza los módulos a través de una lista de carpetas PYTHONPATH (sys.path).
Un módulo puede contener tanto comandos como definiciones de funciones y clases. Estos comandos sirven para inicializar el módulo. Se ejecutan sólo la primera vez que el módulo se importa en alguna parte.
Cada módulo tiene su propia tabla de símbolos privados, que se utiliza como tabla de símbolos global para todas las funciones definidas en el módulo. Así, el autor de un módulo puede utilizar variables globales en su módulo sin preocuparse de conflictos accidentales con las variables globales del usuario. Por otro lado, si necesita utilizar una variable global de un módulo, puede hacerlo con la misma notación utilizada para referirse a sus funciones, nombre_modulo.nombre_sin.
Los módulos pueden importar otros módulos. Es costumbre, pero no obligatorio, poner todos los comandos import al principio del módulo (o script). si lo prefiere). Las configuraciones del módulo importado se colocan en la tabla de símbolos global del módulo que importa.
Por razones de eficiencia, cada módulo se importa sólo una vez por sesión del intérprete. Por lo tanto, si cambia sus módulos, debe reiniciar el intérprete o, si es sólo un módulo que desea prueba de forma interactiva, utilice la recarga, ej. recargar (module_name).

**Paquetes en Python**

Los paquetes son una manera de estructurar espacios de nombres para módulos Python utilizando la sintaxis de "nombres puntuados" (dotted names). Por ejemplo, el nombre AB designa un submódulo llamado B en un paquete denominado A. El uso de paquetes permite a los autores de paquetes con muchos módulos, como NumPy el PIL (Python Imaging Library) no se preocupan por la colisión entre los nombres de los nombres sus módulos y los nombres de módulos de otros autores.
Supongamos que desea diseñar una colección de módulos (un "paquete") para la administración uniforme de archivos de sonido. Hay muchos formatos diferentes (normalmente identificados por extensión del nombre de archivo, por ejemplo .wav, .aiff, .au), de forma que usted puede ser necesario crear y mantener una selección de módulos de conversión entre formatos. todavía pueden existir muchas operaciones diferentes que se pueden aplicar a los archivos de sonido (mezcla, eco, ecualización, efecto estéreo artificial). Posiblemente usted también estará escribiendo una unión cada vez mayor de módulos para aplicar estas operaciones
Los archivos __init__.py son necesarios para que Python trate los directorios como paquetes; esto se hizo para evitar que directorios con nombres comunes, como cadena, inadvertidamente ocultas módulos válidos que ocurran después en el camino de búsqueda. En el caso más simple, __init__.py puede ser un archivo vacío. Sin embargo, puede contener código de inicio para el paquete o establecer la variable __all__, que se describe después
Referencias
Borges, L. E. (2014). Python para desarrolladores: aborda Python 3.3. Novatec Editora.


