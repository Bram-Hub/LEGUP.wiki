This page outlines the general convention used when naming files and choosing what classes to edit during project development.
# ### 
# General Convention
## Naming Folders and Files
All Java Classes use Pascal Case, while all functions use Camel Case. Test puzzle files should be named according to the rule that uses the puzzle in its tests. Most class names and functions for puzzles must be formatted according to the <a href="https://github.com/Bram-Hub/Legup/wiki/Implementing-Puzzles">Puzzle Implementation Guide</a> wiki page. The only exception is JUnit tests, where the functions are named using Pascal Case.

## Coordinate System
Because of how arrays are represented in code, cells are indexed using (x, y), starting from (0,0) at the **top left** of the board. Increasing y corresponds to lower rows in the grid, and growing x moves right along the grid. 

# Folder Structure
## LEGUP Engine
The Engine code is located within the `/src/main/java/edu/rpi/legup/` directory. It is split between `./app`, `./controller`, `./history`, `./model`, `./save`, `./ui`, and `./utility`. The `./Legup` class is the entry point to the entire program. See documentation (WIP) for more information about each part of the Engine.

## Puzzles
Puzzles may have multiple names. Only one should be used to maintain consistency.

The implementation for puzzles is located at `/src/main/java/edu/rpi/legup/puzzle/<puzzle_name>`, which includes all backend code. Any images used to display puzzle elements are located in  `/src/main/resources/edu/rpi/legup/images/<puzzle_name>`

JUnit tests are located in `/src/test/java/puzzles/<puzzle_name>/rules` and run automatically during a pull request or manually through IntelliJ. Mock puzzle boards used for testing are stored in `/src/test/resources/puzzles/nurikabe/rules/`. Each rule for a puzzle has a folder named after the rule, containing puzzle files used for testing. These files should briefly describe what they test for. For example, `DiagonalBlackBetweenRegions1` checks that connecting cells between two diagonal white cells are correctly identified, and `EmptyRow3x3OneTent` ensures the `FillInRowCaseRule` creates 3 cases for how to place a tent in an empty row of size 3. 

### Puzzle Files
Within the "Puzzle Files" folder, each puzzle should have its own folder named after the puzzle type. Inside each of these puzzle type folders, there should be subfolders organized using the format `[Size] [Puzzle Type] [Difficulty]`. For example, `5x5 Nurikabe Easy` or `8x8 Binary Very Hard`. Within these subfolders, the puzzle files themselves should be named to reflect their parent folder and a sequence number, following the format `[Subfolder Name] [File Number]`. For instance, the folder 6x6 Binary Easy would contain files named `6x6 Binary Easy 1`, `6x6 Binary Easy 2`, and so on. 

Star Battle puzzles are also differentiated by the number of stars, which is currently not displayed anywhere while solving. Until the GUI is updated, there is no way of knowing how many stars need to be placed in each region apart from the puzzle name. Thus, puzzles will be named `[Size] [Puzzle Type] [Difficulty] [Star Count] Stars` for now.

## Miscellaneous
There are various folders within the `/` directory. These include:

- .github: Files used by GitHub when utilizing the Git version control system.
- .idea: Files used by IntelliJ 
- bin: Unused
- build: Local build of LEGUP when running the [jar] or [build] Gradle configuration.
- config/checkstyle: Checkstyle requirements
- gradle: Gradle information
- legup-update: Auto-Updater for LEGUP install. Currently not working
- output-path: Unused