# Minesweeper (the real version)

Minesweeeper is a puzzle where each cell is a mine, empty, unknown, or number. The goal of the puzzle is to determine if each unknown cell must contain a mine or be empty according to the rules.

The cycle of tiles is { Unset, Mine, Empty }. Left clicking on the tile will advance the cycle by one state (Unset -> Mine or Mine -> Empty or Empty -> Unset) and right clicking on a tile will detract the cycle by one state (Empty -> Mine or Mine -> Unset or Unset -> Empty). 


# Rules

1. Each Unset cell must be changed to either Mine or Empty
2. Each Number cell (cell with a number 1-8) must see that number of Mine cells. A cell sees its eight neighbors. 
3. Every Mine cell must see at least one Number cell.

Notice: LEGUP minesweeper is a bit different from minesweeper on other platforms. In order to make it possible to do proofs, randomness and revealed information do not exist in LEGUP minesweeper.

# LEGUP Proof Rules

## Direct Rules

### Finish With Mines

![FinishWithMines](https://github.com/user-attachments/assets/1c29b91b-db9b-4017-9d93-110c96e80a63)

For at least one of the numbers that the an unset cell sees, the amount of unset tiles plus the number of mine tiles in the number cell's vision must be equal to its number for the cell to be a mine.

### Finish with Empty

![FinishWithEmpty](https://github.com/user-attachments/assets/8d92030f-9885-48c7-a232-52cf1e9cb9eb)

For at least one of the numbers that an unset cell sees, the amount of mines that the number sees must be equal to its number for the unset cell to be empty. It is also possible that the cell does not see any number cells, which also must mean it is empty.

### Non Touching Shared Mine

![NonSharedMine](https://github.com/user-attachments/assets/8691d6f4-db0f-4a44-9492-69744ced55ee)

Adjacent cells with numbers have the same difference in mine in their unshared regions as the difference in their numbers

### Non Touching Shared Empty

![NonSharedEmpty](https://github.com/user-attachments/assets/b4d8d5bd-19d0-4064-a4f2-0d8cb8068da0)

Adjacent cells with numbers have the same difference in mine in their unshared regions as the difference in their numbers

## Case Rules

### Mine Or Empty

<img width="107" alt="MineOrEmpty" src="https://github.com/user-attachments/assets/585432ba-6f58-487c-ab4d-b7cd695d2474" />

An unknown cell must either contain a mine or be empty

### Satisfy Number

![SafisfyClue](https://github.com/user-attachments/assets/fc5f565b-ada6-4474-8151-2baf6afbbd94)

Every possible way for the unknown cells around a number to be filled with a mine or empty according to its number

## Contradiction Rules

### Too Few Bombs 

![TooFewBombs](https://github.com/user-attachments/assets/ad3e0464-725d-40fc-9cad-ee8e0d295929)

A number cell can not have less than it's number of mines around it

### Too Many Bombs

![TooManyBombs](https://github.com/user-attachments/assets/1056006f-685b-4800-b559-a974f195842f)

A number cell can not have more than it's number of mines around it

### isolate Mine

![IsolateMine](https://github.com/user-attachments/assets/c1ba9ed4-c000-4749-9c88-1949b90211b1)

A mine cell must be able to see a number cell
