# Sudoku

Sudoku is a game that consists of 81 cells made up by a 9x9 grid of cells this then has 9 regions of 3x3 grids each containing 9 squares. Each number 1 through 9 exists exactly once in each row, column, and 3x3 region. Your job is to give each of these cells a number with no interference, solving the grid.

Clicking on a open tile will increment this space by 1, starting at blank going to 9 and repeating the cycle when clicked again.

Disclaimer: The term "group" here will refer to any 3x3 region, row, or column.

# Rules
### Direct rules of the sudoku game
1. All cells have to have a possible number
2. A number cannot exist twice in the same 3x3 region, row, or column
3. A number cannot be omitted from any 3x3 region, row, or column

# LEGUP Proof Rules
## Case Rules
### Possible Numbers for Cells
<img width="150" alt="image" src="https://cdn.discordapp.com/attachments/1202008301412294789/1223374708226134036/PossibleValues.png?ex=66199f7b&is=66072a7b&hm=72e0cdc939ee653839bd22385f54e03c21cf0906ea98f4576638a579a9097929&">

If a tile can be any certain numbers based on the state of the board, branch off for each of those numbers.

### Possible Cells for Number (Region/Row/Column)
<img width="150" alt="image" src="https://cdn.discordapp.com/attachments/1202008301412294789/1223374660549218434/possible_cells_number_region.png?ex=66199f70&is=66072a70&hm=e198399d31c4609a5cd820e0924c49208a487fb8f186267f7c2d0c68449c29b5&">

If a number can be in only certain cells of a group, branch off for each of the cells.

## Contradiction Rules

### Repeated Number
<img width="150" alt="image" src="https://cdn.discordapp.com/attachments/1202008301412294789/1223374708427456703/RepeatedNumber.png?ex=66199f7b&is=66072a7b&hm=a091b2264a4aaae97bfa13712b4d7da952d898e274d78b7df10cfcd618d2108c&">

This is a direct violation of rule #2. If a number exists twice in a group the board is in a state of contradiction.

### No cell for number
<img width="150" alt="image" src="https://cdn.discordapp.com/attachments/1202008301412294789/1223374707965820949/NoCellForNumberRegion.png?ex=66199f7b&is=66072a7b&hm=e2dbd77dc4ccaf592bb54583f9e771f13dc7ec48ac3457a0934aa85a3b4b73c8&">

This is a direct violation of rule #1. If a number does not exist in a group and cannot exist in any of the current open cells the board is in a state of contradiction.

### No number for cell
<img width="150" alt="image" src="https://media.discordapp.net/attachments/1202008301412294789/1223374661216108604/NoSolution.png?ex=66199f70&is=66072a70&hm=59f6c06362a78984d0cd1a9ae6a57f3751d8b285d1abff59c1a510828963ad10&=&format=webp&quality=lossless&width=125&height=125">

This is a direct violation of rule #3. If a cell cannot contain any number the board is in a state of contradiction.

## Basic Rules

### Last number for cell
<img width="150" alt="image" src="https://media.discordapp.net/attachments/1202008301412294789/1223374660780163142/forcedByDeduction.png?ex=66199f70&is=66072a70&hm=943aa21cdc1309c63aad94d4de2f6e4a1b0960b9c273db754f9a330a529a840d&=&format=webp&quality=lossless&width=125&height=125">

This rule is extended from rule #1. If only one number is left to be possible for this cell, this cell must contain that number.

### Last cell for number
<img width="150" alt="image" src="https://media.discordapp.net/attachments/1202008301412294789/1223374660549218434/possible_cells_number_region.png?ex=66199f70&is=66072a70&hm=e198399d31c4609a5cd820e0924c49208a487fb8f186267f7c2d0c68449c29b5&=&format=webp&quality=lossless&width=125&height=125">

This rule is extended from rule #3. If only one cell in a group can contain a number, that cell must contain that number.