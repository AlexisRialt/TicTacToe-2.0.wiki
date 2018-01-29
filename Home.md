# TicTacToe-2.0

## Design decisions and assumptions

### Main Class
In the main class the game (TicTacToe.class) and it's dependencies are instantiated.
Dependencies are exclusively injected through the constructor, you will not find the usage of 'new' anywhere but in the main method (except of course for java types like Map or Set). The only exception is for the Move.class, the reason for that is given further down the wiki.

### Assumptions
- Different types of Players will be needed, NPC and Human player.
- NPC's will need to be able to reach the state of the game to take decisions on their own.
- User input will need to be switchable/mock-able for testing purposes.
- Output will need to be switchable/mock-able for testing purposes.
- Displaying the board with the current state will need to be switchable/mock-able for testing purposes.

### Interfaces
- The Display interface outputs all the game output, depending on it's implementation it can be the Console, HTTP, etc.
- The Input interface receives the input from users, depending on it's implementation it can be the Console, HTTP, etc.
- The Board interface is in charge of creating a representation of the current state of the game. Depending on it's implementation it can output as JSON, HTML, text, etc. 
- The Combination interface represents a unique combination of moves that lead to the victory of a particular player. Depending on the implementation, it can be a row, column or diagonal combination. For example, for a grid size of 3, the moves ```1,1 - 1,2 - 1,3``` represent a winning row combination.
- The CombinationFactory interface is in charge of instantiating the Combination implementations.
- The CombinationService interface is in charge of the game state, it creates all the possible Combinations, it notifies all the Combinations each time a new move is played, it keeps track of the played moves, and it determines if a game is won.
- The Player interface represents a player, the interface is responsible for getting the players moves each round, implementations can be for example HumanPlayer, NPCPlayer, etc.
