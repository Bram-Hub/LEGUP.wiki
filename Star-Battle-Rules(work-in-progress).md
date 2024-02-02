# Game Overview:
Star battle is a puzzle with unfilled squares show in white. The goal is to match the specified number of stars in each row, column, and region.

Clicking on a white space places a star.
Clicking on a star space changes it to a black space, denoting an empty space/where a star cannot be.
Clicking on a black space changes it to white.

### Definitions specific to Star Battle
Puzzle number: the number of stars to be placed in each column, row and region, and satisfying it means you have placed the correct number of stars.

# Rules
### Here are the direct rules to the puzzle:

1) Blank spaces have to be a star or an empty space
2) A row/column/region must satisfy the puzzle number
3) Two stars may not touch each other (vertically, horizontally, or diagonally)

# LEGUP Proof Rules

## Case Rules

### Star or Empty

Every space in the final solution to any Star Battle puzzle must have a star or be a black space(Rule #1).

### Satisfy Number

Every region, row, and column in a Star Battle puzzle must satisfy the puzzle number(Rule #2).

## Contradiction Rules

### Too Many/Few Stars

The puzzle number isn't satisfied in a specific row/column/region and there is no possible way to satisfy it(Rule #2).

### Clashing Orbit/Adjacent Stars

There are multiple stars directly adjacent to each other(Rule #3).

### Gridlocked

Placing a star prevents another star from being placed in a row/column/region to satisfy the puzzle number(Derivation of rules #2 and #3).

## Direct Rules

### Surround Star

The remaining unknown space around a known star must be a black space.

### Region Has Entire Row/Column

If a region contains an entire row/column, the puzzle number of stars must lie in that row/column, and the rest of the region is empty, no matter the number of stars.

### Blackout

If a region/row/column is finished, then fill out the rest of that region/row/column with black spaces to indicate that stars cannot be placed there.