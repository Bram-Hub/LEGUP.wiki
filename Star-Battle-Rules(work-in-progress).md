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

### Satisfy Number

Create a branch for each possible combination of stars for a specific row, column, or region (Rule #2). If there are too many options, this rule cannot be applied.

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

### Region Has Entire Row/Column

If a region contains an entire row/column, the puzzle number of stars must lie in that row/column, and the rest of the region is empty, no matter the number of stars.

### Gridlocked

Placing a star prevents another star from being placed in a row/column/region to satisfy the puzzle number(Derivation of rules #2 and #3).

### Blackout

If a region/row/column is finished, then fill out the rest of that region/row/column with black spaces to indicate that stars cannot be placed there.