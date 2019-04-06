# Juego de Scrabble

## Descripción del Problema

Scrabble es un juego de mesa en el cual cada jugador intenta ganar más puntos mediante la construcción de
palabras sobre un tablero de 15x15 casillas. Las palabras pueden formarse horizontal o verticalmente y se pueden
cruzar siempre y cuando aparezcan en el diccionario estándar.

El juego se realiza entre 2, 3 o 4 jugadores (en general se juega de a 2), sobre un tablero de 15x15 casillas, en las
que cada jugador coloca sus fichas. Cada jugador recibe un número específico de fichas (o letras) extraídas
aleatoriamente. Las letras se encuentran numeradas con su respectivo valor, obteniéndose por cada palabra
formada una puntuación que depende tanto del valor de las letras empleadas como de la posición de dichas letras
dentro del tablero.

En total hay 100 fichas, 98 marcadas con letras y dos en blanco (sin puntos, actúan como comodines usándose para
reemplazar letras). Según su frecuencia de aparición, las letras tienen más o menos puntos, siempre las de mayor
frecuencia valen menos.

La cantidad de fichas por letra y puntaje es:

* 2 fichas en blanco (0 puntos)
* 1 punto: A ×12, E ×12, O ×9, I ×6, S ×6, N ×5, L ×4, R ×5, U ×5, T ×4
* 2 puntos: D ×5, G ×2
* 3 puntos: C ×4, B ×2, M ×2, P ×2
* 4 puntos: H ×2, F ×1, V ×1, Y ×1
* 5 puntos: CH ×1, Q ×1
* 8 puntos: J ×1, LL ×1, Ñ ×1, RR ×1, X ×1
* 10 puntos: Z ×1,

Scrabble es un juego multiplayer y cliente-servidor. El servidor lleva el control de la puntuación de los
jugadores y del estado actual del tablero. El servidor tiene un diccionario de palabras (un archivo con todas las
posibles palabras) para validar que las palabras propuestas por los jugadores sean correctas. 

