# UI Variables
* JFrame frame
* JTextField p1_name
* JLabel P1pieces (pieces the player has remaining)
* JLabel P1score (pieces the player controls on the board)
* Container center (For the main board)
* Container north (For player 1’s indicators)
* Container south (For player 2’s indicators)
* Container west (Options stuff)
* JTextField p2_name
* JLabel P2pieces
* JLabel P2score
* JButton quit
* JButton restart
* JButton P2drop_in (Toggles player 2 AI/human)
* PieceIndicator P1indicator (A class that draws a little area to mimic the glass piece holders on the original game)
* PieceIndicator p2_indicator
* JButton[8][8] board (the button array for each tile of the board)
* Piece[8]\[8] (An array of piece objects, the objects that will be responsible for drawing what is on the tile)
* JLabel Turn;

# Standard Variables
* final int p1 = 0
* final int p2 = 1
* final int blank = 2
* String p1_pieces_int (to be displayed in the text boxes)
* String p2_pieces_int
* String p1_score_int
* String p2_score_int
* int p1_pieces_int (to store information and be converted into strings for the text boxes)
* int p2_pieces_int
* int p1_score_int
* int p2_score_int
* boolean p2_human (to determine if player 2 is human or AI)

# PieceIndicator Variables
* final int p1 = 0
* final int p2 = 1
* final int blank = 2
* int player (Uses one of the above to determine what player it will track, may become redundant based on different implementations)
* int remaining (Determines how many pieces should be drawn inside the area based on how many pieces the player has left)

# Piece Variables
* final int p1 = 0
* final int p2 = 1
* final int blank = 2
* int player (Determines what color to draw as, as well as who owns it for the win checker to determine scores)
* int locationX (Redundant location variables for error checks and debugging)
* int locationY