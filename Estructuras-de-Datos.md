# Estructuras de datos desarrolladas

En este sección se explican las estructuras de datos desarrollas para la implementación de este proyecto.

## Cola	
En el presente proyecto se implementó de la manera tal que se crea una cola de _Socket_ clientes que se conectan al _ServerSocket_ para el manejo de los mismo. Con el fin de dar un óptimo manejo de los datos enviados y que no se cree una sobrecarga.

## Linked List
Esta estructura de datos se utilizó para almacenar las palabras que se encuentran en un archivo txt mediante una función de lectura de archivos, y de esta forma al recorrerla para poder verificar si la escritura de la palabra esta correcta (DictionaryLinkedList).Además se utilizó para almacenar las palabras generadas cada turno por los jugadores (PlayedWordsList).

## Circular Linked List
Se utilizó una implementación de circular linked list para el almacenamiento de los jugadores, ya que brinda ventajas para el manejo de turnos teniendo en cuenta que el juego seguira el mismo orden de jugadores hasta la culminación de este.