# Symbol Key
X - Unknown Cell  
B - Black Cell  
W - White Cell  
0,1,...,9 - Value cells (Colored Value Cells are labeled B0 / W9)  

Individual cells within grids are referenced with (x,y), where x is the column number and y is the row number.  
Row indexing begins with 0 at the top, and increases towards the bottom.  
Column indexing begins with 0 at the left, and increases towards the right.  

# Direct Rule Tests
### Finish With Black - FPIX-BASC-0001

Test Case 1 - 1x1Center1FillBlackTest:  
1 --> B1

* Checks if the rule correctly detects that the value cell has its requirements filled on a 1x1 board where the value cell is the only cell.

Test Case 2 - 3x3Center9FillBlackTest:  
X X X --> B B  B  
X 9 X --> B B9 B  
X X X --> B B  B  

* Checks if the rule correctly detects that the value cell has its requirements filled on a 3x3 board where the value cell is fulfilled with 9 black cells.

Test Case 3 - 2x2MultiNumberTest:  
4 X --> B4 B  
X 4 --> B  B4  

* Checks if the rule correctly detects that two value cells has their requirements filled on a 2x2 board where both value cells are fulfilled with 4 black cells while overlapping their range.

Test Case 4 - 3x3FalseWhiteBlack:  
X X X --> W B  B  
X 6 X --> W B6 B  
X X X --> W B  B  

* Checks if the rule correctly detects a false application of the rule on a 3x3 board where the cells within the board are Filled without logical basis.

Test Case 5 - 1x3FalseOverflow:  
X 2 X --> B B2 B  

* Checks if the rule correctly detects a false application of the rule on a 1x3 board where the value cell has too many black times in its range.

### Finish With White - FPIX-BASC-0002
Test Case 1 - 1x1Center0FillWhite:  
0 --> W0

* Checks if the rule correctly detects that the value cell has its requirements filled on a 1x1 board where no black cells are in range, hence being colored white.

Test Case 2 - 3x3Center0FillWhite:  
X X X --> W W  W  
X 0 X --> W W0 W  
X X X --> W W  W  

* Checks if the rule correctly detects that the value cell has its requirements filled on a 3x3 board where no black cells are in range, hence everything surrounding the value cell being colored white.

Test Case 3 - 3x3WhiteBlackMix:  
X X B --> W W  B  
X 3 B --> W W3 B  
X X B --> W W  B  

* Checks if the rule correctly detects that the value cell has its requirements filled on a 3x3 board where no more black cells can be added, hence everything else in the board being colored white.

Test Case 4 - 3x3FalseWhiteBlack:  
X X X --> W B  B  
X 6 X --> W B6 B  
X X X --> W B  B  

* Checks if the rule correctly detects a false application of the rule on a 3x3 board where the cells within the board are Filled without logical basis.

Test Case 5 - 1x3FalseMix:  
X B2 X --> W B2 W  

* Checks if the rule correctly detects a false application of the rule on a 1x3 board where the value cell has not enough black times in its range, so there is no logical basis to color the other tiles around the value cell to white.

### Mirror - FPIX-BASC-0003

### Touching Corners - FPIX-BASC-0005



