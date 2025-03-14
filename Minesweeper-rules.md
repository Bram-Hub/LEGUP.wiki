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

![MustBeBomb](https://github.com/user-attachments/assets/c5f8fb3c-6871-4927-abed-cb94d67b3591)

For at least one of the numbers that the an unset cell sees, the amount of unset tiles plus the number of mine tiles in the number cell's vision must be equal to its number for the cell to be a mine.

### Finish with Empty

![MustNotBeBomb](https://github.com/user-attachments/assets/180d4ac2-a5cd-4d95-bd3a-ee36ef86b6e7)

For at least one of the numbers that an unset cell sees, the amount of mines that the number sees must be equal to its number for the unset cell to be empty. It is also possible that the cell does not see any number cells, which also must mean it is empty.

### Non Touching Shared Empty

![OneOneEmpty](https://github.com/user-attachments/assets/9745fae9-dc5d-4d9d-bb67-b3b4d35e48b4)

Adjacent cells with numbers have the same difference in mine in their unshared regions as the difference in their numbers

### Non Touching Shared Bomb

![OneTwoBomb](https://github.com/user-attachments/assets/54b96766-8e34-4556-bb0e-a94d783a7b0a)
 
Adjacent cells with numbers have the same difference in mine in their unshared regions as the difference in their numbers

## Case Rules

### Mine Or Empty

![BombOrFilled](https://github.com/user-attachments/assets/de9d78d6-1d7b-4104-8b9f-f4cbdd65d4e5)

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
