# Binary
Binary is a grid based puzzle game akin to Sudoku. You are given a grid of empty squares and squares filled with 1 or 0. Your task is fill the board with 1s and 0s while adhering to the rules of the game.

### Interacting with the Binary Board

Clicking on a white square fills it with a 0

Clicking on a square with a 0 fills it with a 1

Clicking on a square with a 1 empties it, leaving it white

# Rules
### Here are  the directly rules of the puzzle
A Correctly Completed Puzzle has all cells filled with either a 1 or 0 such that:
1) Each row and column has an equal number of 1's and 0's
2) No row nor column has has three or more repeating values

# LEGUP Proof Rules

## Case Rules

### One or Zero

If a tile can be filled with a 1 or a 0 based on the current state of the board, create a split in the tree where the tile is a 1 in one path, and white in the other to show two possible cases

## Contradiction Rules

### Three in a Row

This rule is a direct consequence of Rule #2. If a sequence of three of the same digit exists on the board and there is no rule supporting the placement of the third digit, then the board is in a state of contradiction.

### Unbalanced Row/Column Rule


This rule is a direct consequence of Rule #1. If a row or column exists on the board and there is no rule supporting the placement of the final digit in the row or column, then the board is in a state of contradiction.

## Direct Rules

### Surround Pair

This rule is a direct consequence of Rule #2. If two of the same digit exist adjacent to each other in any given row or column, then in order to avoid violating Rule #2, the pair must be surrounded with other digit on both sides.

### One Tile Gap 

This rule is a direct consequence of Rule #2. If two of the same digit exist with a one tile gap between them, then in order to avoid violating Rule #2, the pair must be separated by placing the other digit between them.

### Complete Row/Column 

This rule is a direct consequence of Rules #2 and #3. If a row or column is completely filled with 1s and 0s, there does not exist a grouping of three 1s or 0s anywhere in the row, and 