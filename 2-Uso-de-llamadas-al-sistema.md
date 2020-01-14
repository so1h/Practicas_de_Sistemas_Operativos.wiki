En esta práctica se mostrará al alumno la forma de utilizar desde un programa de usuario los servicios básicos ofrecidos por el sistema operativo a través de su interfaz de llamadas al sistema. Dicha interfaz consiste en un conjunto de funciones de biblioteca escritas en C, denominadas rutinas de interfaz con el sistema operativo. El repertorio concreto de llamadas que se abarcará es el siguiente:

•      Llamadas relacionadas con procesos: **fork**, **wait**, **exit** y **exec** (getpid, getppid)

•      Llamadas relacionadas con ficheros: **open**, **read**, **write** y **close**

•      Llamadas para comunicar procesos: **pipe** y **dup2**

•      Llamadas relacionadas con señales: **kill**, **sigaction**, **alarm** y **pause**

Los programas se compilarán y ejecutarán sobre Minix 3 versión 3.1.2a (virtualizado sobre qemu). Cuando sea necesario también se utilizará el entorno MobaXTerm.

Para ahorrar tiempo, se proporciona la imagen de disco duro de minix conteniendo ya en el directorio /root/pract2 todos los ficheros que se van a necesitar. El alumno deberá descargar el fichero de imagen: comprimido minix3hd.zip, descomprimiéndolo en la raíz de la unidad virtual Y: que se crea al arrancar la máquina virtual qemu de MInix. 