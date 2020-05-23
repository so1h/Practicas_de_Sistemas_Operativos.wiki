Esta práctica está orientada a que el alumno entienda las estructuras de datos y algoritmos utilizados en la implementación del sistema de ficheros (Ficheros). Dichos algoritmos se sustentan sobre las operaciones básicas de acceso al disco ofrecidas por el correspondiente driver, no siendo posible acceder al disco de otra manera a este nivel. El tipo de sistema de ficheros que vamos a tratar va a ser de tipo Unix basado en i-nodos.

Los objetivos que se persiguen son:

* entender la naturaleza de las operaciones básicas de acceso al disco sin entrar en los detalles propios de los discos
*     entender la estructura de una partición con sistema de ficheros Unix: sector de arranque, superbloque, mapa de bits de i-nodos, mapa de bits de bloques, tabla de i-nodos y bloques para almacenar datos de ficheros y entradas de directorio
*     ser capaces de programar el formateo inicial de una partición tipo Unix
*     ser capaces de programar el almacenamiento de un fichero cualquiera en el directorio raíz de la partición
*     ser capaces de programar la recuperación de un fichero cualquiera almacenado en el directorio raíz de la partición
*     ser capaces de programar la creación de un subdirectorio en el directorio raíz
*     ser capaces de programar la crearión de un enlace duro en el directorio raíz
*     ser capaces de programar la creación de un enlace simbólico en el directorio raíz
*     ser capaces de programar la copia/renombrado de un fichero   