Functional Requirements for the Word Game Application:

### First Screen (Welcome Screen)
- Greeting message
- Link to rules: https://ru.wikihow.com/играть-в-Скрабл
- Active button: "Go Next"

### Second Screen (Player Name Input)
- Input field for each player's name (in English, up to 10 characters). If the limit is exceeded, display an error message (see below).
- Selection of the number of players (from 2 to 4), with an active button "Add more" to add 1 player upon clicking.
- Button: "Go Next", activated only after selecting at least two players. If no player is selected, display an error message (see below).

### Third Screen (First Turn Selection)
- Selection of the player who goes first. Players independently choose their active field on the right indicating whose turn will be first. Limit: maximum of 4 players.
- Button: "Go Next", activated only after all players have selected their turns. If no player is selected, display an error message (see below).

### Fourth Screen (Player Turn)
- Player lays down 1 to 7 letters on the board.
- Player calculates the score for the word and records it in the app in each cell.
- Input field allows only up to 2 digits (letters and other symbols not allowed).
- Bonus: 50 points added if all 7 letters are used. The "+50" button is initially inactive, and the player chooses to activate this bonus.
- Skip Move: Player can skip the turn by pressing the "Skip Move" button.
- Intermediate Score: Player can view their current score by pressing the "Total Score" button.
- Early Game End: Player can end the game prematurely by pressing the "End game" button.
- End Turn: Player presses the "Save" button to pass the turn to the next player. The button remains inactive until the player enters at least one digit or presses "Skip Move" and "End game".

### Fifth Screen (Intermediate Score)
- Displays a table with player names and the number of moves.
- Player can end the game prematurely by pressing the "End game" button.
- Player can edit the score by pressing the "Edit" button.
- Pressing the "Back to game" button returns the user to their turn.

### Sixth Screen (Final Score)
- Calculation of final scores displayed in a table with player names, number of moves, and determination of the winner highlighted with a crown and green color.
- Scores for each move of each player are summed.
- Pressing the "Save the score" button navigates the user to the seventh screen.

### Seventh Screen (Score Saving and Copying)
- Saving: Players can save the final score by pressing the "Save Score" button.
- Format: Scores are saved in the format "1. Player 1, total score, winner, 2. Player 2, total score, 3. Player 3, total score, 4. Player 4, total score".
- Copying: Players can copy the saved score to the clipboard to share it on social media or save it in notes.