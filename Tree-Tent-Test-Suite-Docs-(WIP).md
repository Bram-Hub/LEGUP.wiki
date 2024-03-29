# Symbol Key

X - Unknown Cell 
G - Grass 
T - Tent
R - Tree
2,3,... - Clue Value   

Individual cells within grids are referenced with (x,y), where x is the column number and y is the row number.  
Row indexing begins with 0 at the top, and increases towards the bottom.  
Column indexing begins with 0 at the left, and increases towards the right.  
Clue values are omitted for tests that don't rely on them.  

# Direct Rule Tests

### Empty Field Direct Rule - TREE-BASC-0001

Test Case 1 - Empty Field:  
XXX  
XGX  
XXX  

* Checks if the rule correctly detects no trees around the grass tile

Test Case 2 - Diagonal Trees:  
RXR  
XGX  
RXR    

* Checks if the rule correctly ignores the trees on the diagonals 

Test Case 3 - Four Adjacent Trees:  
XRX  
RGR  
XRX  

* Checks if the rule is not valid when there are adjacent trees

Test Case 4 - One Adjacent Tree:  
XRX  
XGX  
XXX  

* Checks if the rule is not valid when there is one adjacent tree

### Finish With Grass - TREE-BASC-0002

Test Case 1 - Horizontal Test with One Tent:  
XXX 0  
GTG 1  
XXX 0  
0 1 0

* Checks if the rule detects the middle row to be filled in correctly

Test Case 2 - Vertical Test with One Tent:  
TXX 1  
GXX 0  
GXX 0  
1 0 0

* Checks if the rule detects the leftmost column to be filled in correctly

Test Case 3 - Both Directions One Tent:  
TGG 1  
GXX 0  
GXX 0  
1 0 0

* Checks if the rule detects the top row and leftmost column to be filled in correctly

Test Case 4 - No Tent:  
GGG 0  
GGG 0  
GGG 0  
000  

* Checks if the rule allows all cells to be filled when the clue for all rows and columns is zero.

Test Case 5 - Middle Tent:  
XGX 0  
GTG 1  
XGX 0  
0 1 0

* Checks if the rule correctly allows the central row and column to be filled with grass.

Test Case 6 - Missing Tent:  
GGG 1  
GGG 1  
GGG 1  
1 1 1

* Checks if the rule is not valid when a row or column does not have the required number of tents but is filled with grass

Test Case 7 - Spaced Out Tents:  
XXXXXXX 0  
XXXXXXX 0  
XXXXXXX 0  
TGTGTGT 4  
XXXXXXX 0  
XXXXXXX 0  
XXXXXXX 0   
1 0 1 0 1 0 # 1

* Checks if applying the rule on row 3 is valid

# Contradiction Rule Tests

# Case Rule Tests