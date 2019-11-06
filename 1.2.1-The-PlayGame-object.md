This is the central object of the chess game.
It is created when the user has selected to play a game of chess.
It receives a HashMap of Positions with their chesspieces from the ontology
From this it creates
1. A list of used positions
2. A list of not used positions.

It then creates a AchessGame. This object is given the HashMap of positions.
This AchessGame contains boardpositions from a given ontology game.
The AchessGame  transfers the current positions of the chess pieces to the AIMA chessboard
It also creates a AgamePiece for every chess piece found from the ontology game
and places these pieces in an array called piecesonBoard.
It also creates a white player and a black player and gives the correct chesspieces to each of the players.
It finally creates an initial state of the game with the initial gameboard and the two players.
The initial state creates a list of actions that are available for the chosen search algorithm.

When a piece is moved a new ApieceMove object is created and placed in the list over moves.
The figure below shows how the playgame object is created when starting a game of chess;

![chessgame](https://user-images.githubusercontent.com/11501871/68198966-629f0000-ffbd-11e9-8199-46af47cb849e.PNG)


