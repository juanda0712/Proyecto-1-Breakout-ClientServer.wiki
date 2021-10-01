# **Crazy Breakout**
### Algoritmos y Estructuras de Datos II

***
### _Descripción del problema_:

El juego Breakout consiste destruir bloques en la parte superior de la pantalla utilizando bolas y una barra horizontal. La barra se implementará de modo que el jugador debe moverla para impedir que las bolas caigan. Mientras se implementa la jugabilidad, se debe hacer un uso óptimo de la memoria mediante el uso de punteros, espacios de memoria que dejen de ser utilizados, etc.  

El juego deberá ejecutarse en una lógica de cliente-servidor por medio de un Socket Server. El servidor manejará la lógica dentro del juego, mientras que cada cliente sera una pantalla, una barra y un set de bloques por destruir. 

Se deberán implementar diferentes tipos de bloques que otorguen distintas cantidades de puntos al ser destruidos por las bolas del jugador. Entre los diferentes tipos de bloque se encuentran: 
* El bloque común: de color verde y otorga 10 puntos.
* El bloque doble: de color azul y otorga 15 puntos.
* El bloque triple: de color rojo y otorga 20 puntos.
* El bloque profundo: de color negro y otorga un punto de profundidad.
* El bloque interno: de color amarillo y otorga 30 puntos si se destruye con un punto de profundidad.
* El bloque sorpresa: de color blanco y configura al jugador de forma sorpresa.

En pantalla habrá 60 bloques que deben ser destruidos por el jugador, siempre distribuidos de forma uniforme. El jugador posee dos oportunidades para dejar caer la bola y seguir jugando, sin embargo, si se le cae por tercera vez, la ventana se cierra y el juego habrá finalizado.  

Se hará uso de una página de Jira para realizar las gestiones del proyecto. [LINK A JIRA](https://proyecto1datos2.atlassian.net/jira/software/projects/P1D/boards/1)


***
### _Diagrama de clases_:

![Diagrama de clases UML - Crazy Breakout](https://github.com/juanda0712/Proyecto-1-Breakout-ClientServer/blob/master/Diagrama%20de%20clases%20(1).png)
***


### _Estructuras de datos desarrolladas_:

* **Arreglo**: Se implementó un arreglo que contiene punteros hacia objetos Block (Bloque). Al iniciar el juego, se asigna la variable y cada posición del arreglo contiene un puntero hacia un bloque específico, esto para poder manejarlo individualmente en casos como colisión, eliminación y obtención de los puntos correspondientes. El arreglo es fijo, los bloques al "eliminarse" no se eliminan del arreglo, sino que su color se torna "transparente" y dejan de verse en pantalla.

A continuación se muestra el código de la declaración y asignación de cada posición del arreglo:
![Arreglo - declaración](https://github.com/juanda0712/Proyecto-1-Breakout-ClientServer/blob/master/Captura%20de%20pantalla%20de%202021-09-30%2020-18-51.png)
![Arreglo - asignaciones](https://github.com/juanda0712/Proyecto-1-Breakout-ClientServer/blob/master/Captura%20de%20pantalla%20de%202021-09-30%2020-19-05.png)

* **Registro (struct)**: Se implemento un struct "dataSocket" con dos tipos de datos, uno de tipo entero para el descriptor y otro de tipo sockaddr para la información del socket. Este registro lo utiliza el socket server para almacenar el descriptor y la información del socket como el tipo de conexión, la direccion ip y el puerto de conexion al server.

A continuación se muestra el código del uso de struct:
![Struct](https://github.com/juanda0712/Proyecto-1-Breakout-ClientServer/blob/master/Captura%20de%20pantalla%20de%202021-09-30%2020-26-14.png)


***
### _Algoritmos desarrollados_:

* **Algoritmo de búsqueda secuencial**: Recorre el arreglo de bloques desde la primera posición hasta encontrar el bloque que golpeo la bola para poder eliminarlo, la identificación del bloque a eliminar lo hace mediante un atributo booleano alive, que si esta en false se debe eliminar el bloque. La búsqueda secuencial fue necesaria porque el juego no ocupa buscar un bloque específico, sino que necesita revisar cada uno de los bloques en el arreglo para encontrar el que hizo impacto con la bola. 

A continuación se adjunta imagen de la búsqueda secuencial utilizando for:
![Búsqueda secuencial](https://github.com/juanda0712/Proyecto-1-Breakout-ClientServer/blob/master/Captura%20de%20pantalla%20de%202021-09-30%2020-18-03.png)

***
### _Problemas encontrados_:

1. El builder CMake no incluye a la biblioteca de interfaz grafica SFML
2. Al ejecutar el codigo, hay muchos errores por referencias sin definir (?)
3. La bola no se mueve a menos que se mueva el mouse
4. El puntaje no se muestra en pantalla
5. El movimiento de la bola bloquea el resto de la ejecucion del programa (pensar en el uso hilos)
6. No se puede cargar una imagen de fondo porque no se detecta (?)

***
### _Autores_:

* Eduardo Bolívar Minguet - 2020158103
* Juan Rodriguez Montero - 2020426163 

