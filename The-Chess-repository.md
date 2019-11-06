Welcome to the chess wiki!
These Java programs aim to **utilize** ontologies describing the structure of chess and chess games
The programs display a chessboard and chess pieces based on how they are described in the
available ontology. The Chess ontology is described and maintained in two other repositories:
* [Ontology basis](https://github.com/olufjen/ontology_basis/wiki), and
* [Chessontology](https://github.com/olufjen/chessontology/wiki).

The system is developed in [Java](https://docs.oracle.com/javase/8/docs/) using [Eclipse Oxygen](http://www.eclipse.org/downloads/) and [maven](https://maven.apache.org/download.cgi), and the [Restlet framework](https://restlet.com/open-source/).
This repository consists of two main parts:
1. The front end objects
2. The game playing objects.
The front end objects connect the user and the front end pages to the game playing objects and the ontology objects.
The structure of this wiki attempts to show the structure of the system.

The core game playing part makes use of the [aima framework](https://github.com/aimacode/aima-java) (Artificial intelligence a modern approach).

