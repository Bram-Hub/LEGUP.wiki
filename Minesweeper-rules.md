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

<img width="300" alt="MineOrEmpty" src="https://github.com/user-attachments/assets/585432ba-6f58-487c-ab4d-b7cd695d2474" />

An unknown cell must either contain a mine or be empty

### Satisfy Number

<img width="300" alt="SatisfyNumber" src="https://github.com/user-attachments/assets/30e39ee2-9f62-409a-8089-d3d16b99369b" />

Every possible way for the unknown cells around a number to be filled with a mine or empty according to its number

## Contradiction Rules

### Too Few Mines

![TooFewMines](https://github.com/user-attachments/assets/bebc98c3-988e-44d1-80a4-6a1fd8cd0656)

A number cell can not have less than it's number of mines around it

### Too Many Mines

![TooManyMines](https://github.com/user-attachments/assets/f8b0b736-a19b-4979-933c-c58fa2f09e0c)

A number cell can not have more than it's number of mines around it

### isolate Mine

![IsolateMine](https://github.com/user-attachments/assets/4c08db6e-a218-4c01-98ed-016fa6453448)

A mine cell must be able to see a number cell
