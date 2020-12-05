# Welcome to the Noreasters-Tic-Tac-Toe wiki!

## How to start the game
After downloading/extracting the files based on the instructions in the readme file:
1. * Windows: Double click on the file within the extracted project folder "main.py"
   * Mac: Right click on the extracted project folder. Click "New Terminal at Folder". Type following command in the terminal window, "Python main.py", and then hit enter.
2. The game will display the rules for you to read
3. You will be prompted for input when it is your turn to enter information
4. Follow instructions and input info as needed during gameplay

## Assumptions around user input
* User will answer prompts using English
* User will not just enter spaces in name prompts
  
## Explanation of software messages/output/ and how to read the board
Upon game start, the game will display the rules of the game and an example game board. The board will be a 3x3 grid with numbered cells 1-9 increasing from left to right and starting from the top left corner of the grid. After the first row of 3 cells, you will read the next row down from left to right again and repeat this for the third row.  
Example board:  
1 | 2 | 3  
4 | 5 | 6  
7 | 8 | 9  
  
There will also be various messages you might see during gameplay:
* The message _"That is an invalid input. Try again with a number 1-9."_ means you have not entered a number 1-9 to select a cell
* The message _"That spot has already been filled! Try again."_ means the cell you selected already has an X or O in it.
* The message _"Players cannot have empty names..."_ means you have entered an empty string for player names.
* The message _"Players cannot have the same name..."_ means both players entered the same name and one needs to be changed to avoid confusion.
* The message _"Please enter either X/x or O/o."_ means you have not entered X, x, O, or o for symbol selection.
* The message _"That was not a valid input, please try again."_ means you have not entered yes/no or a variation on those words in response to the program asking if you want to play again

## Explanation of user inputs/ and how to determine the cell number to enter for play
Upon game start, you will be asked to input names for player 1 and player 2. These numbers are not determinative of turn order. The player randomly chosen to go first will be asked to select a token (X/O), and the other token will be assigned to the other player. For the duration of play, players will be asked to enter an index corresponding to an open (unfilled) spot on the tic-tac-toe board, where they would like to place their token. To determine the index of the desired cell, review the example game board displayed at game start. The game board of the previous turn, if one has been played, will be displayed at the start of the turn, showing which spots remain unfilled. When the game has ended, players will be asked whether they would like to play again.

## Add information on what is allowed and not allowed (from user input)
Player names: *Can be any string of letters, numbers, and/or punctuation. Cannot be empty. Player names cannot be the same.*<br>
Token selection: *Must be entered as uppercase or lowercase X or O.*<br>
Index selection: *Must be a number 1-9, which has not already been "filled" on the board.*<br>
Play again? selection: *Can be any capitalization variation of yes/y or no/n (ex. YeS, Y, n, nO).*<br>

## The sequence of play and what to expect
At the beginning of each new game of Tic-Tac-Toe, the program will randomly choose which player goes first. The chosen player takes the first turn of the game and the other player takes the second turn of the game. After this, the turn returns to the player who was chosen to take the first turn and the two players alternate in taking turns until the game comes to an end.

## How to end the game
There are three ways in which the game can end:

<ol>
<li>One player wins by having three of their tokens fill a row, column, or diagonal of the game board.</li>
<li>The game board is completely filled with tokens (i.e., there are no available spots on the game board to place a token) and no player has won. This results in a tie.</li>
<li>The game is prematurely ended by exiting out of the program.</li>
</ol>

After the game ends, the users are prompted to select whether to play another game or quit the program.

## How to find the logs to get information on what happened during a game
Inside of the folder downloaded from the game's GitHub repository, there is a file called "game_log.log". As a game is played, information on what happened during the game is logged in this file. This includes details regarding turns played and game status.