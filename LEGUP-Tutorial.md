# Puzzle Editor Tutorial

The puzzle editor allows for the creation of new puzzles or editing previously created puzzles.

### Common Definitions

 - **Grid:** A coordinate plane where each coordinate consists of a single cell.
 - **Cell:** An element in a grid (usually in the form of a square).
   * A cell is unknown if its content is unknown.
 - **Content:** The content or data inside a single cell.

### Available Puzzles
 - [Nurikabe](https://github.com/Bram-Hub/Legup/wiki/Nurikabe-Rules)
 - [Light Up](https://github.com/Bram-Hub/Legup/wiki/Light%20up-Rules)
 - [Tree Tent](https://github.com/Bram-Hub/Legup/wiki/Tree-Tent-Rules)
 - [Skyscrapers](https://github.com/Bram-Hub/Legup/wiki/Skyscrapers-Rules)
 - [Short Truth Table](https://github.com/Bram-Hub/Legup/wiki/Short-Truth-Table-Rules)

## Creating a new Puzzle

After running the `Legup.jar` file,

<img width="335" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/61c0a410-54ed-4e70-90bd-2ac6eb14e4f5">

click Create Puzzle. The popup window will differ based on whether the puzzle accepts text input or grid size to initialize the board. The two images below show the input for a Nurikabe puzzle and a Short Truth Table puzzle.

<img width="450" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/36fdb609-7589-46b6-926f-3f659e629f81">

<img width="452" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/731844ad-bd58-45c5-a117-337df678502a">

Some puzzles may have restrictions on the size of the board created. For example, when creating nurikabe puzzles, the number of rows and columns must both be greater than 1. Check the rules of the type of puzzle you want to create.


Once valid dimensions are given, an empty board is created. In the image below, a Nurikabe puzzle with 3 rows and 4 columns is created.

<img width="800" alt="Puzzle Editor with Empty Nurikabe Board" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/e13d40d3-fb2c-4879-aa47-474d580c2b4c">

To start adding rules, skip ahead to the Adding Rules section.

## Editing an existing Puzzle

Click Edit Puzzle and select the premade puzzle file to edit. There are several pre-created puzzles in the LEGUP directory. Unless the local path was changed, they can be found in `C:\Users\your_username\Documents\GitHub\LEGUP\puzzles files`. Or, you can continue to edit a puzzle that you have recently created.

<img width="443" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/3f741e06-b95a-4800-9ccb-18d93d645817">

# Adding Rules

In the Rules section of the window, there are two types of elements that can be added to a puzzle: Placeable elements and Non-placeable elements. Placeable elements are elements that the puzzle solver can edit. In our case, the player can toggle cells between white, black, and unknown. Non-placeable elements are tiles that the player cannot edit. The clue tiles are immutable by the player when they are solving the puzzle. Hovering over any tiles gives the name of the tile, along with a short description.

Click on an element, then click on a corresponding cell in the grid to set the content of the cell to the selected element. For a nurikabe clue tile, clicking on the tile advances the value by one, while right-clicking decreases the value by one.

<img width="802" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/f6cd9349-28bf-4e9b-8b64-f25452b9163c">

## Saving the puzzle

Go to File > Save As in the context menu. In the file navigation popup window, select a location to save your new puzzle. To leave the puzzle editor, go to File > Exit.

<img width="157" alt="Context Menu with the File dropdown selected" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/7a08b275-2a5d-4fe5-9186-5904936e1bdd">

Now all that's left to do is prove whether or not the puzzle is solvable! To solve the puzzle, click on Solve Puzzle, open your newly created puzzle, and follow the Proof Editor Tutorial to create a solution.