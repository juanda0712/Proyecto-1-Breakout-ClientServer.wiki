# **Crazy Breakout**
### Algoritmos y Estructuras de Datos II

***
### _Descripción del problema_:

El juego Breakout consiste destruir bloques en la parte superior de la pantalla utilizando bolas y una barra horizontal. La barra se implementará de modo que el jugador debe moverla para impedir que las bolas caigan. Mientras se implementa la jugabilidad, se debe hacer un uso óptimo de la memoria mediante el uso de punteros, espacios de memoria que dejen de ser utilizados, etc.  

El juego deberá ejecutarse en una lógica de cliente-servidor por medio de un Socket Server. El servidor manejará la lógica dentro del juego, mientras que cada cliente sera una pantalla, una barra y un set de bloques por destruir. 

Se deberán implementar diferentes tipos de bloques que otorguen distintas cantidades de puntos al ser destruidos por las bolas del jugador. El juego se gana cuando ya no queden bloques por destruir, y se pierde cuando el jugador pierda todas las bolas. 

Se hará uso de una página de Jira para realizar las gestiones del proyecto. [LINK A JIRA](https://proyecto1datos2.atlassian.net/jira/software/projects/P1D/boards/1)


***
### _Diagrama de clases_:

![Diagrama de clases UML - Crazy Breakout](https://github.com/juanda0712/Proyecto-1-Breakout-ClientServer/blob/master/Diagrama%20de%20clases%20(1).png)
***


### _Estructuras de datos desarrolladas_:

* **Arreglo**: Se hizo un arreglo de bloques.

***
### _Algoritmos desarrollados_:

* **initBlock()**: Recorre un arreglo de bloques para asignar sus atributos individuales.
* **Busqueda binaria**: Se implementara busqueda binaria para encontrar el bloque con el cual la bola colisiono.
* ****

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

