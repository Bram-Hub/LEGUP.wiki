# Binary
Binary is a grid based puzzle game akin to Sudoku. You are given a grid of empty squares and squares filled with 1 or 0. Your task is to fill the board with 1s and 0s while adhering to the rules of the game.

Each binary puzzle has a unique solution. It is always possible to make a next step by reasoning. In other words, the solution can always be found without guessing.

### Interacting with the Binary Board
Clicking on a white square fills it with a 0

Clicking on a square with a 0 fills it with a 1

Clicking on a square with a 1 returns it white

# Rules
### Here are  the direct rules of the puzzle
1) Each square should contain either a zero or a one.
2) Three orthogonally adjacent zeros or ones is not allowed.
3) Each row and each column should contain an equal number of zeros and ones.
4) Each row is unique and each column is unique. Thus, any row cannot be exactly equal to another row, and any column cannot be exactly equal to another column.

# LEGUP Proof Rules

## Case Rules

### Zero or One

![ZeroOrOneCaseRule](https://github.com/user-attachments/assets/60887d80-1f6b-45fd-83f3-3dd5bc0ca890)

This rule is a direct consequence of Rule #1. If a tile can be filled with a 0 or a 1 based on the current state of the board, create a split in the tree where the tile is a 0 in one path and 1 in the other to show two possible cases.

## Contradiction Rules

### Trio

![TrioContradictionRule](https://github.com/user-attachments/assets/b0c83e47-3754-479d-929a-aeb520a583e3)

This rule is a direct consequence of Rule #2. If a sequence of three of the same digit exists on the board, then the board is in a state of contradiction.

### Unbalanced Row/Column

![UnbalancedRowColumnContradictionRule](https://github.com/user-attachments/assets/b51d197f-5d0b-4140-b8af-54febbba3016)

This rule is a direct consequence of Rule #3. If a row or column does not contain an equal number of zeros and ones, then the board is in a state of contradiction.

### Repeated Row/Column

![RepeatedRowColumnContradictionRule](https://github.com/user-attachments/assets/0082bac9-ec21-409e-a804-874c2ab731f7)

This rule is a direct consequence of Rule #4. If a row is identical to another row or a column is identical to another column, then the board is in a state of contradiction.

### Wasted Blocker

![WastedBlockerContradictionRule](https://github.com/user-attachments/assets/c89638f8-97c4-4215-b6b8-40c4f55969fc)

This rule is a direct consequence of Rules #2 and #3. If a cell exists in a row or column that allocates a digit unnecessarily and there could exist a future trio contradiction, then the board is in a state of contradiction.

## Direct Rules

### Prevent Trio

![PreventTrioDirectRule](https://github.com/user-attachments/assets/69bce453-0d8d-47be-9b0b-ec0d022f3ce1)

This rule is a direct consequence of Rule #2. If two of the same digit exist adjacent to each other in any given row or column, then the pair must be surrounded with the opposite digit on both sides. Additionally, if two of the same digit exist with a one tile gap between them, those digits must be separated by placing the opposite digit between them.

### Complete Row/Column 

![CompleteRowColumnDirectRule](https://github.com/user-attachments/assets/007bb31a-a789-44be-ba68-3b013f3d8a3a)

This rule is a direct consequence of Rules #2 and #3. If a row or column has the total number of 0s and 1s needed, then the remaining cells in that row or column can be filled with the opposite digit.

### Save Blocker

![SaveBlockerDirectRule](https://github.com/user-attachments/assets/4cb168b7-d689-4954-929a-e110bfdd2f29)

This rule is a direct consequence of Rules #2 and #3. If a future trio could appear in this row or column, and placing the digit that can block that trio elsewhere will cause that row or column to become unbalanced in the future, place the opposite digit where the blocker digit is not needed.

### Unique Row/Column

![UniqueRowColumnDirectRule](https://github.com/user-attachments/assets/dcfeb28d-5b00-4c8e-8779-25c793aa9c3f)

This rule is a direct consequence of Rule #4. If an unfinished row/column only differs by empty cells from a finished one, fill contradicting empty cells with the opposite digit to prevent a repeated row/column.                

## A NOTE TO FUTURE DEVS
Here is a list of some places to start when continuing to develop the binary puzzle
1) Create a comprehensive test suite for the proof rules