# TicTacToe-2.0

## Design decisions and assumptions

### Main Class


### Assumptions
- Different types of Players will be needed, NPC and Human player.
- NPC's will need to be able to access the state of the game to take decisions on their own.
- User input will need to be switchable/mock-able for testing purposes.
- Output will need to be switchable/mock-able for testing purposes.
- Displaying the board with the current state will need to be switchable/mock-able for testing purposes.

### Design Decisions
- The Main method should only used be used to instantiate the game and wire dependencies.
- All the dependencies are to be injected through the constructor to facilitate testing.
- The state of the game will not reside in the TicTacToe instance, but in the CombinationService instance, this way it can be injected as a dependency to both TicTacToe and the NPC's. Otherwise, if the state was in the TicTacToe instance, then TicTacToe would have to send the state to the NPC's through the Player interface, that would mean that Human players would also receive the state although they don't need it.
- Combinations of unique play moves will be used to determine if a player has won the game. Each combination is unique and responsible to determine the moves that are related to herself. If the grid size is _n_ then there will be at most _n_ x 2 + 2 combinations for any grid (+2 is for the two diagonals). Meaning the amount of different combinations will grow linearly O(n). I could have used a multi-level array, that would have reduced the amount of duplicated moves, but then the lookup for a winning position would have been more cumbersome and the code less readable. The second advantage with combinations is that we can eliminate a position as soon 2 different players play a move on the same position, thus positions are eliminated quickly and the winning position search speed increases after each move.
- The played moves are saved into a map mainly because it's O(1) lookup time for duplicated moves search and there is no need to keep the order of played moves, so a sorted map or an arraylist is not needed. 


### Interfaces
- The Display interface outputs all the game output, depending on it's implementation it can be the Console, HTTP, etc.
- The Input interface receives the input from users, depending on it's implementation it can be the Console, HTTP, etc.
- The Board interface is in charge of creating a representation of the current state of the game. Depending on it's implementation it can output as JSON, HTML, text, etc. 
- The Combination interface represents a unique combination of moves that lead to the victory of a particular player. Depending on the implementation, it can be a row, column or diagonal combination. For example, for a grid size of 3, the moves ```1,1 - 1,2 - 1,3``` represent a winning row combination.
- The CombinationFactory interface is in charge of instantiating the Combination implementations.
- The CombinationService interface is in charge of the game state, it creates all the possible Combinations, it notifies all the Combinations each time a new move is played, it keeps track of the played moves, and it determines if a game is won.
- The Player interface represents a player, the interface is responsible for getting the players moves each round, implementations can be for example HumanPlayer, NPCPlayer, etc.


- In the main class the game (TicTacToe.class) and it's dependencies are instantiated.
Dependencies are exclusively injected through the constructor, you will not find the usage of 'new' anywhere but in the main method (except for java types like Map or Set). The only exception is for the Move.class, the reason for that is given further down the wiki.
