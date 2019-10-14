## Requirements:
(Within Solving a puzzle for now):

As a solver I ______

### Must:
* Be able to select a square and a fill-direction.
* Be able to enter a guess into a square
  * Rebus
* Be able to check a Square, Clue, or Puzzle

### Should:
* Be able to indicate confidence in a guess
* Send a clue & current guess to Discord



## UI Actions:

When as a solver I:

### Click a cell
* Am I in my currently selected Cell?
  * No:  Move cursor to that cell
  * Yes: Change current solving direction (Across/Down)

### Navigate across cells with the keyboard (i.e. arrow keys)
* Select the new cell in the appropriate direction
* Set the solving direction to the direction traversed.
* Skip black squares.

### Enter a guess:
* Inform the server of the guess
* Navigate to the "next" cell
* Check for puzzle complete

### When a new cell is selected:
* Inform server of current location
* Hilight Across and Down clue for that cell


### TODO: Determine guess informatics.

## Data

### Square
* Location of square (e.g. x,y)
* Is this a black/blank square
* What are the across and down clue associated with this square?
* Do I draw aa number in this square
* What is the current guess and owner/confidence of that guess
  * Is this it's own data struct?  

### Clues
* Clue number
* Clue text
* x/y of first square
* _Are all squares of clue filled?_ -- Can be determined trivially

