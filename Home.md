# Welcome to the Noreasters-Tic-Tac-Toe wiki!

## How to start the game
## Assumptions around user input
## Explanation of software messages/output/ and how to read the board
## Explanation of user inputs/ and how to determine the cell number to enter for play
## Add information on what is allowed and not allowed (from user input)
## The sequence of play and what to expect
At the beginning of each new game of Tic-Tac-Toe, the program will randomly choose which player goes first. The chosen player takes the first turn of the game and the other player takes the second turn of the game. After this, the turn returns to the player who was chosen to take the first turn and the two players alternate in taking turns until the game comes to an end.

## How to end the game
There are three ways in which the game can end:

<ol>
<li>One player wins by having three of their tokens fill a row, column, or diagonal of the game board.</li>
<li>The game board is completely filled with tokens (i.e., there are no available spots on the game board to place a token) and no player has won. This results in a tie.</li>
<li>The game is prematurely ended by exiting out of the program.</li>
</ol>

## How to find the logs to get information on what happened during a game
Inside of the folder downloaded from the game's GitHub repository, there is a file called "game_log.log". As a game is played, information on what happened during the game is logged in this file. This includes details regarding turns played and game status.