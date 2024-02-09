# Game Overview:
Star battle is a puzzle with unfilled squares shown in white and the grid divided into several irregular regions. The goal is to match the specified number of stars in each row, column, and region of the grid.

Clicking on a white space places a star.
Clicking on a star space changes it to a black space, denoting an empty space/where a star cannot be.
Clicking on a black space changes it to a white unfilled space.

### Definitions specific to Star Battle
Puzzle number: the number of stars to be placed in each column, row and region, and satisfying it means you have placed the correct number of stars.

# Rules
### Here are the direct rules to the puzzle:

1) Blank spaces have to be a star or an empty space
2) A row/column/region must satisfy the puzzle number
3) Two stars may not touch each other (be directly adjacent vertically, horizontally, or diagonally)

# LEGUP Proof Rules

## Case Rules

### Star or Empty

Create a branch where a specific square is a black empty square in one branch and has a star in the other (Rule #1).

### Add One Star

When there are multiple open spaces in a row/column/region, add one star to the row/column/region and create a branch where the star is in each possible location.

## Contradiction Rules

### Too Many Stars

A specific row/column/region has more stars than the puzzle number (Rule #2).

### Too Few Stars

A specific row/column/region has fewer stars than the puzzle number and there are not enough empty spaces to make up the difference (Rule #2).

### Clashing Orbit

There are multiple stars directly adjacent to each other (Rule #3).

## Direct Rules

### Surround Star

The remaining unknown space around a known star must be a black space. (Rule #3)

### Rows/Columns Within Regions

If a number of regions entirely contain an equal number of rows/columns, all of the stars for those regions must lie in those rows/columns. Mark the rest of those regions as black and empty.

### Regions Within Rows/Columns

If a number of rows/columns entirely contain an equal number of regions, all of the stars for those rows/columns must lie in those regions. Mark the spaces in those rows/columns that are not in those regions as black and empty.

### Blackout

If a region/row/column is finished, i.e. has enough stars, then fill out the rest of that region/row/column with black spaces to indicate that stars cannot be placed there.

### Finish With Stars

If a region/row/column has exactly enough empty spaces left to fulfill the puzzle number, finish it by adding stars to those spaces.