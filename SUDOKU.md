User stories

As a user, i want to see the board display with clear separation of each section of the sudoku.

As a user, i want to see the number scatter around the board so i can start playing.

As a user, i want to select a number and see the same number in other parts of the board get highlighted to see easier the digit im selecting.

As a user, i want to see a message display when i make a mistake, and see the box where i put the number turn red indicating a mistake.

As a user, i want to see a message displayed when i win

as a user, i want to play again.

Pseudo Code

Create a 9x9 grid with alternating shading for the 3x3 sub-grids, so the sections are clearly visible.
Add numbers 1–9 on the vertical and horizontal axes for easy reference.

Create a function to generate or load a Sudoku puzzle with a valid starting configuration.

Create an event listener for each cell, so the user can select a square and enter a number.

Make a function that checks if the entered number is valid according to Sudoku rules:

The number cannot repeat in the same row.

The number cannot repeat in the same column.

The number cannot repeat in the same 3x3 sub-grid.

Make a function that highlights the selected cell and shows possible candidate numbers based on the current state of the board.

Make a function to handle incorrect inputs, so the user is notified if they try to place a number that breaks the rules. if player makes 3 wrong guesses he loses.

Display a message keeping track of how many empty cells remain.

Make a function to detect when the puzzle is completed correctly, and display a message declaring the user has won.

Add a reset button that clears the board back to the starting puzzle.

Add an option to generate a new random Sudoku puzzle.
