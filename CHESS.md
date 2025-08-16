User Stories

As a user, I want to open the game and see the chessboard with all pieces and a title, so that I know the game is ready to play.

As a user, I want to clearly see which side represents Black and White (or themed pieces: White = good guys, Black = bad guys), so that I can easily distinguish between players.

As a user, I want to move each piece according to the rules of chess, so that I can play the game correctly.

As a user, I want the square of the selected piece to change visually, so that I know which piece I have selected.

As a user, I want eliminated pieces to appear on the side of the board (White’s pieces on the left, Black’s on the right), so that I can track captured pieces.

As a user, I want to undo my last move, so that I can correct mistakes or reconsider my strategy.

As a user, I want to be presented with a clear message indicating the winner of the game, so that I can immediately understand the outcome.

As a user, I want to reset the game, so that I can start over without refreshing or restarting the app.

//PseudoCode

Create the board with two different colors for the squares. Add numbers from 1–8 on the vertical axis, and a–h on the horizontal axis.
Create each piece and find an image or logo for each one.

Create different event listeners for each category of piece so they get different treatment in terms of how they move.

Make a function for the pawns that allows them to move twice on the first turn, but only once afterward. Also, allow them to transform into another piece when they reach the end of the board. Do not let them move back.

Make a function for the rooks, so they move vertically or horizontally.

Make a function for the knights, so they can move with their pattern of two squares in one direction and one to the side.

Make a function for the bishops, so they can move diagonally.

Make a function for the queen, so she can move sideways and diagonally.

Make a function for the king; he can only move one square, and set a variable that keeps track if he is alive. If not, the other player wins.

Display a message keeping track of whose turn it is.

Make a function to handle the elimination process: when a piece from the other team goes to the same square, eliminate that piece. Do not let pieces from the same color move to squares already occupied by their own team.

Remove pieces from the board when eliminated and add them to the side of the board.

Display a message when someone wins.

Reset the board to the default position to play again.
