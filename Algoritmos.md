# Algoritmos desarrollados

En este sección se explican los algoritmos y métodos mas relevantes para lograr la funcionalidad del juego.

* initializeTableTop()

Reads from the TableTop.txt file that exists on the project root and parses it, the document contains the board multiplier values and places them on a Square object that's positioned on the matrix contained in the tableTop attribute.

* InitializeDeck()

Parses the LetterTiles.txt file that exist on the project root folder, the document contains the letters that will be used to create letter tiles the points that each letter tile yields in game and the amount of letter tiles available for each specific letter. Stores all the created letter tiles in the deck attribute of this class.

* generateGameCode()

Generates a ramdom code that will be used for the players to join to a game.

* generateDictionaryBook()

This method parses the Dictionary.txt file containing the valid words to use and appends one DictionaryLinkedListNode
that contains a single word on its data attribute to the linked list on the attribute wordBook of this class.

* removeDuplicates()

Removes the duplicates nodes present in the linked list.


