Esta práctica está orientada a que el alumno consolide los conocimientos teóricos que se estudian en clase en el tema de Memoria (trasparencias 36 en adelante) relativos a la paginación, aplicándolos sobre un sistema real como Minix que se ejecuta sobre la arquitectura del 80386 (32 bits). En dicha arquitectura está disponible el mecanismo de paginación con tablas de páginas a dos niveles (Memoria trasparencia 48) por lo que el alumno aprenderá a manipular este tipo de tablas de páginas, lo que deberá hacerse dentro del núcleo. Por tanto la inicialización de la tabla de páginas a dos niveles y la activación de la paginación deberá llevarse a cabo en el fichero ya conocido por el alumno desde la práctica1: /usr/src/kernel/main.c.

Se implementarán las dos funciones de traducción de direcciones FT1 y FT2 siguientes:

    FT1(dv) = dv (si dv < 32 M, excepción de falta de página en otro caso)

    FT2(dv) = dv % (32 M)
