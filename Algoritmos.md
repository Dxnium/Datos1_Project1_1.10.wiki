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

* playerCreation(String name)

Player creation method, receives a string parameter that will serve as the name of the new player. The player will be created only if the amount of current connected clients is less than the maximum number of connections allowed.

* verifyWord(String word)

The method Verify word travels through the dictionary, comparing string values until it finds the string in the given parameter or reaches the end of the list.

* randomTileGenerator()

Random tile generator uses a random number generator to select a random tile from the game deck, taking into consideration the amount of tiles per letter, the tiles bigger in amount have a bigger chance of dropping.

* refillTiles(PlayerLinkedListNode node)

Refill tiles needed in the player dock until it fills completely.

* playOrder()

Play order draws a random tile per player, then uses selection sort to sort the array from lesser to greater string value.

* verifyOrientation(String[][] selectedTiles)

Verify orientation determines the orientation of a word on the matrix(vertical, horizontal), else, determines invalid position.

*  checkNewWord(String[][] sortedTiles,int x,int y, PlayerLinkedListNode node, String orientation)

Check new word concatenates the strings of the placed tiles and forms words, it obtains the scores with applied multipliers, returns an array with both of these data.

* processPlayedWords(String[][] sortedTiles,PlayerLinkedListNode node) 

Process played words checks the words created or modified on a single turn, if all words are valid then the move is correct.

* checkNewPlacement(String[][] sortedTiles)

Check new placement makes sure that no tile isn't connected to another tile played on the current turn or in a previous one.

* placeFirstWord(PlayerLinkedListNode node, String[][] sortedTiles)

Place first word places the first word on the matrix.

* eraseUsedTiles(String[][] sortedTiles, PlayerLinkedListNode node)

Erase used tiles erase the tiles used by the player from the player dock.

* checkFirstWord(String[][] sortedTiles, PlayerLinkedListNode node, String orientation)

Check first word takes in consideration the special validations of this specific case, used to verify if the actions of the player are valid.
