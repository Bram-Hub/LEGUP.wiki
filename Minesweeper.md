# Minesweeper (WIP but more real than the other minesweeper WIP)

Minesweeeper is a puzzle where each cell is a bomb, empty, clue, or unknown. The goal of the puzzle is to determine if each unknown cell must contain a bomb or be empty according to the rules.

The cycle of tiles is { Unset, Bomb, Empty }. Left clicking on the tile will advance the cycle by one state (Unset -> Bomb or Bomb -> Empty and right clicking on a tile will detract the cycle by one color (Empty -> Bomb or Bomb -> Unset. The cycle does not wrap around, so for example a left click on an Empty tile will do nothing.


# Rules

1. Each Unset cell must be changed to either Bomb or Empty
2. Each Clue cell (cell with a number 1-8) must see that number of Bomb cells. A cell sees itself and its eight neighbors. 
3. Every Bomb cell must see at least one Clue cell.


# LEGUP Proof Rules

## Direct Rules

### Must Contain Bomb

![MustBeBomb](https://github.com/user-attachments/assets/c5f8fb3c-6871-4927-abed-cb94d67b3591)

For at least one of the clues that the a cell sees, the number of unset tiles plus the number of bomb tiles in that clue's vision must be equal to the clue number for the cell to be a bomb.

### Must Not Contain Bomb

![MustNotBeBomb](https://github.com/user-attachments/assets/180d4ac2-a5cd-4d95-bd3a-ee36ef86b6e7)

For at least one of the clues that a cell sees, the number of bombs that the clue sees must be equal to the clue number for the cell to be empty. It is also possible that the cell does not see any clues, which also must mean it is empty.

### OneOneEmpty

![OneOneEmpty](https://github.com/user-attachments/assets/9745fae9-dc5d-4d9d-bb67-b3b4d35e48b4)

Say clue cells A and B are next to each other. Take the number of cells in the vision of cell A that does not overlap with the vision of cell B, and subtract that number from A, call it c. Then there are B - A + c Bombs in the vision of B that does not overlap with the vision of A.

### OneTwoBomb

![OneTwoBomb](https://github.com/user-attachments/assets/54b96766-8e34-4556-bb0e-a94d783a7b0a)

Say clue 
cells A and B are next to each other. Take the number of cells in the vision of cell A that does not overlap with the vision of cell B, and subtract that number from A, call it c. Then there are B - A + c Bombs in the vision of B that does not overlap with the vision of A.

## Case Rules

### Bomb Or Filled

![BombOrFilled](<img width="107" alt="BombOrFilled" src="https://github.com/user-attachments/assets/de9d78d6-1d7b-4104-8b9f-f4cbdd65d4e5">)

An unknown cell must either contain a bomb or be empty

### Satisfy Clue

<img width="128" alt="Satisfy_Flag" src="https://github.com/user-attachments/assets/626ffe5a-a2cb-454b-a094-23ced1f30b3b">

Every possible way for the unknown cells around a clue to be filled with a bomb or empty according to the number of the clue

## Contradiction Rules

### Less Bombs than Clue 

![TooFewBombs](https://github.com/user-attachments/assets/ad3e0464-725d-40fc-9cad-ee8e0d295929)

The maximum number of bombs around a clue, by adding up the bomb cells and unknown cells, is less than the number of the clue

### More Bombs than Clue

![TooManyBombs](https://github.com/user-attachments/assets/1056006f-685b-4800-b559-a974f195842f)

There are more bombs around a clue than the number of the clue


