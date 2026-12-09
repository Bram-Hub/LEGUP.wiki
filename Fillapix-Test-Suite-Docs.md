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

Test Case 4 - 3x3FalseWhiteBlackTest:  
X X X --> W B  B  
X 6 X --> W B6 B  
X X X --> W B  B  

* Checks if the rule correctly detects a false application of the rule on a 3x3 board where the cells within the board are Filled without logical basis.

Test Case 5 - 1x3FalseOverflowTest:  
X 2 X --> B B2 B  

* Checks if the rule correctly detects a false application of the rule on a 1x3 board where the value cell has too many black times in its range.

### Finish With White - FPIX-BASC-0002
Test Case 1 - 1x1Center0FillWhiteTest:  
0 --> W0

* Checks if the rule correctly detects that the value cell has its requirements filled on a 1x1 board where no black cells are in range, hence being colored white.

Test Case 2 - 3x3Center0FillWhiteTest:  
X X X --> W W  W  
X 0 X --> W W0 W  
X X X --> W W  W  

* Checks if the rule correctly detects that the value cell has its requirements filled on a 3x3 board where no black cells are in range, hence everything surrounding the value cell being colored white.

Test Case 3 - 3x3WhiteBlackMixTest:  
X X B --> W W  B  
X 3 B --> W W3 B  
X X B --> W W  B  

* Checks if the rule correctly detects that the value cell has its requirements filled on a 3x3 board where no more black cells can be added, hence everything else in the board being colored white.

Test Case 4 - 3x3FalseWhiteBlackTest:  
X X X --> W B  B  
X 6 X --> W B6 B  
X X X --> W B  B  

* Checks if the rule correctly detects a false application of the rule on a 3x3 board where the cells within the board are Filled without logical basis.

Test Case 5 - 1x3FalseMixTest:  
X B2 X --> W B2 W  

* Checks if the rule correctly detects a false application of the rule on a 1x3 board where the value cell has not enough black times in its range, so there is no logical basis to color the other cells around the value cell to white.

### Mirror - FPIX-BASC-0003
Test Case 1 - 4x1Sides1MatchTest:  
B 1 1 X --> B 1 1 B  

* Checks if the rule correctly detects a mirror between two equal value cells on a 4x1 board. Mirrors 1 black cell from the left side of mirror to the right.

Test Case 2 - 4x3Sides6MatchTest:  
B X X X --> B X X B  
B 6 6 X --> B 6 6 B  
B X X X --> B X X B  

* Checks if the rule correctly detects a mirror between two equal value cells on a 4x3 board. Mirrors 3 black cells from the left side of mirror to the right.

Test Case 3 - 4x3FalseValueMatchTest:  
B X X X --> B X X B  
B 6 5 X --> B 6 5 B  
B X X X --> B X X B  

* Checks if the rule correctly detects false application of a mirror between two unequal value cells on a 4x3 board. Falsely mirrors 3 black cells from the left side of mirror to the right.

Test Case 4 - 4x3FalseBlackMatchTest:  
B X X X --> B X X B  
B 6 6 X --> B 6 6 B  
X X X X --> B X X B  

* Checks if the rule correctly detects false application of a mirror between two equal value cells on a 4x3 board. Falsely mirrors more than 2 black cells from the left side of mirror to the right.

Test Case 5 - 4x3FalseSharedTilesTest:  
B X X B --> B X B B  
B 6 6 B --> B 6 6 B  
B X X X --> B X X X  

* Checks if the rule correctly detects false application of a mirror between two equal value cells on a 4x3 board. Falsely tries to mirror by placing a black cell in the shared region between the two value cells. 

### Touching Corners - FPIX-BASC-0005
Test Case 1 - 4x4Differ7Up1Test:  
B B B W --> B B B W  
B 6 X B ---> B 6 X B  
X X 7 B ---> W X 7 B  
W B B X --> W B B B  

* Checks if the rule correctly detects that there is a difference of 1 between the value cells on a 4x4 board. This means that since the 6-value cell has 4 black cells, the 7-value cell needs to go from 4 to 5 black cells.

Test Case 2 - 4x4Differ6Up1Test:  
B B W W --> B B W W  
W 6 X B ---> W 6 X B  
X X 7 B ----> B X 7 B  
W B B X ---> W B B W  

* Checks if the rule correctly detects that there is a difference of 1 between the value cells on a 4x4 board. This means that since the 7-value cell has 4 black cells, the 6-value cell needs to go from 2 to 3 black cells.

Test Case 3 - 4x4Differ7Up2Test:  
B B B W --> B B B W  
B 6 X B ---> B 6 X B  
X X 7 B ---> W X 7 B  
W B X X --> W B B B  

* Checks if the rule correctly detects that there is a difference of 2 between the value cells on a 4x4 board. This means that since the 6-value cell has 4 black cells, the 7-value cell needs to go from 3 to 5 black cells.

Test Case 4 - 4x4FalseMatchBlackTest:  
B B B W --> B B B W  
W 6 X B --> W 6 X B  
X X 7 B ---> B X 7 B  
W B B X --> W B B W  

* Checks if the rule correctly detects a false application of the difference of 1 between the value cells on a 4x4 board. This means that the board starts correctly with the 6-value cell having 3 black cells and the 7-value cell having 4 black cells. However, this application has the 6-value cell obtain 4 black cells, falsely applying the value cell difference.

Test Case 5 - 4x4FalseOverBlackTest:  
B B W W --> B B W W  
B 6 X B ----> B 6 X B  
W X 7 B ---> W X 7 B  
W B B X ---> W B B B  

* Checks if the rule correctly detects a false application of the difference of 1 between the value cells on a 4x4 board. This means that the board starts correctly with the 6-value cell having 3 black cells and the 7-value cell having 4 black cells. However, this application has the 7-value cell obtain 5 black cells, falsely applying the value cell difference.



