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

<img width="450"  alt="LegupHomeMenu" src="https://github.com/user-attachments/assets/7fe28254-d272-432b-b06a-1d7ff7371778" />


click Create Puzzle. The popup window will differ based on whether the puzzle accepts text input or grid size to initialize the board. The two images below show the input for a Nurikabe puzzle and a Short Truth Table puzzle.

<img width="400"  alt="newNurikabe" src="https://github.com/user-attachments/assets/336b0b19-1b69-4161-b54f-f21cefa11b63" />
<img width="400"  alt="newshorttruthtable" src="https://github.com/user-attachments/assets/41c20c13-0805-4012-aa63-752fe93415e9" />


Some puzzles may have restrictions on the size of the board created. For example, when creating nurikabe puzzles, the number of rows and columns must both be greater than 1. Check the rules of the type of puzzle you want to create.


Once valid dimensions are given, an empty board is created. In the image below, a Nurikabe puzzle with 3 rows and 4 columns is created.

<img width="596" height="560" alt="emptyBoard" src="https://github.com/user-attachments/assets/cca54c3d-c14c-4433-a970-4eabe59c6934" />

To start adding rules, skip ahead to the Adding Rules section.

## Editing an existing Puzzle

Click Edit Puzzle and select the premade puzzle file to edit. There are several pre-created puzzles in the LEGUP directory. Unless the local path was changed, they can be found in `C:\Users\your_username\Documents\GitHub\LEGUP\puzzles files`. Or, you can continue to edit a puzzle that you have recently created.

<img width="443" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/3f741e06-b95a-4800-9ccb-18d93d645817">

# Adding Rules

Under the elements panel in the placeable tab each placeable tile is shown. Hovering over any tiles gives the name of the tile, along with a short description.

Click on an element, then click on a corresponding cell in the grid to set the content of the cell to the selected element. For a number tile, clicking on the tile advances the value by one, while right-clicking decreases the value by one.

<img width="596" height="560" alt="addingRule" src="https://github.com/user-attachments/assets/5d4fa9e9-ab4e-4159-a6f2-eefe199ca45a" />

# Adding Goal Conditions

Under the elements panel in the goal condition tab there are two dropdown boxes, goal type and goal data, as well as an assume solution checkbox.

<img width="593" height="560" alt="GoalTab" src="https://github.com/user-attachments/assets/8c81097a-758f-4082-a723-1793a069f924" />

Select the goal type dropdown box and choose from the list to set the type of goal condition. Selecting the default option will result in the standard goal condition of finding all solutions to the puzzle or proving none exist.

 
Once a goal type is chosen select the goal data dropdown box and choose a placeable element. Now if you select a cell in the grid, that cell will be made into a goal condition corresponding to the set goal type and data. In the editor, goal condition tiles visually show their type and have a yellow outline, while when solving only the yellow outline is shown. The goal condition box above the board will show the puzzle's current total goal condition, while hovering over a goal condition tile in the board will show its individual goal.     

<img width="592" height="557" alt="Screenshot 2026-04-17 172410" src="https://github.com/user-attachments/assets/2e23e7c2-00dd-4075-a3e5-9bb8d6dcd1ce" />

Select the assume solution checkbox if it is supposed to be assumed that the puzzle has a solution and leave unchecked if it is supposed to be assumed that there is no solution.
## Saving the puzzle

Click the top left icon that says save as and choose a location to store the puzzle so that you can save your puzzle. 
Now all that's left to do is prove whether or not the puzzle is solvable! To solve the puzzle, click on Solve Puzzle, open your newly created puzzle, and follow the Proof Editor Tutorial to create a solution.