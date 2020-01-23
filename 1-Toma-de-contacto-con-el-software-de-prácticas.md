Los objetivos de esta práctica son:

* Familiarizarse con el software de prácticas.

* Familiarizarse con el trasvase de ficheros desde Windows a MINIX y viceversa.

* Recompilar MINIX 3 introduciendo un cambio puntual en el código fuente del núcleo.

Se supone que el alumno ha cursado (o está cursando) la asignatura de [Taller de Sistemas Operativos](http://www.etsisi.upm.es/escuela/dptos/si/docencia/asigs/taller-de-sistemas-operativos-2014).

El tutorial [practica1 (PP).docx](https://github.com/so1h/Practicas_de_Sistemas_Operativos/blob/master/PRACT1/practica1%20(PP).docx) se utilizará durante todo el curso como manual de referencia que documenta el uso del software de prácticas. Nos remitiremos a él durante la realización de las demás prácticas, de manera que el alumno deberá tener presentes los contenidos de [practica1 (PP).docx](https://github.com/so1h/Practicas_de_Sistemas_Operativos/blob/master/PRACT1/practica1%20(PP).docx), aunque haya concluido ya su realización. 

El cambio puntual mencionado consistirá en la inclusión de una biblioteca [e9_system.h](https://github.com/so1h/Practicas_de_Sistemas_Operativos/blob/master/PRACT1/e9_system.h) en el núcleo de MINIX 3 que permitirá escribir el saludo (announce) de Minix en [/usr/src/kernel/main.c](https://github.com/dcvmoole/minix/blob/0d11e79776cbf3b9a1d719b62978625ff2fb6d0c/kernel/main.c) a través del puerto de entrada/salida **0xE9** haciendo uso de la función [e9_printf](https://github.com/so1h/Practicas_de_Sistemas_Operativos/blob/master/PRACT1/e9_printf.c) ofrecida por esa biblioteca.

Lo deseable es que la entrega y evaluación de esta práctica se realice durante la sesión de prácticas en el laboratorio. Los alumnos que no hayan podido asistir o que por cualquier motivo no les haya dado tiempo a completar la práctica, pueden hacer entrega de la misma en horas de tutorías o a través de Moodle. Los ficheros a entregar son:

* Fichero de imagen de disco duro **minix3hd.qcow** (con el kernel modificado, compilado y la nueva imagen de arranque de minix instalada). Comprimir el fichero con WinZip o 7-Zip (minix3hd.zip, minix3hd.7z)

* Fichero **minix_1.png** mostrando la pantalla de arranque de Minix con el nuevo mensaje de Copyright indicando el nombre completo del alumno

* Fichero **minix_2.png** mostrando la ventana del hyperterminal con el mensaje  de Copyright indicando el nombre completo del alumno

* Fichero **minix_3.png** mostrando los registros DR0 y DR1 conteniendo 0xbaca1a00 y el número de matrícula del alumno (sin letras), respectivamente.

Plazo de entrega por Moodle hasta el 15 de octubre de 2019.

Notas de la práctica 1 (22/10/2019) [asistencia(X) ; nota sobre 0,5].

Los alumnos que tienen ya nota no tienen que hacer la entrega indicada anteriormente.

[PRACT1.zip](https://github.com/so1h/Practicas_de_Sistemas_Operativos/blob/master/PRACT1/PRACT1.zip)
	
[practica1 (PP).docx](https://github.com/so1h/Practicas_de_Sistemas_Operativos/blob/master/PRACT1/practica1%20(PP).docx)
	
[practica1 (PP).pdf](https://github.com/so1h/Practicas_de_Sistemas_Operativos/blob/master/PRACT1/practica1%20(PP).pdf) 