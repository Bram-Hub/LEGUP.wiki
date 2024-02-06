# Proof Editor Tutorial

As an end user, your objective after opening a solvable puzzle board is to logically prove your solving of the board.

### Common Definitions

 - **Grid:** A coordinate plane where each coordinate consists of a single cell.
 - **Cell:** An element in a grid (usually in the form of a square).
   * A cell is unknown if its content is unknown.
   * A cell is adjacent to another cell if they are orthogonally adjacent (orthogonal directions consist of left, right, up, and down).
   * A cell adjoins another cell if they are either orthogonally or diagonally adjacent.
 - **Content:** The content or data inside a single cell.
 - **Adjacency Path:** A path of cells that are adjacent to each other.
   * i.e. A sequence of cells where any two successive cells in the sequence are adjacent to each other.
 - **Adjacency Region:** A set of cells that are all adjacent to each other.
   * i.e. For any two cells of the set there is an adjacency path from one to the other.

### Available Puzzles
 - [Nurikabe](https://github.com/Bram-Hub/Legup/wiki/Nurikabe-Rules)
 - [Light Up](https://github.com/Bram-Hub/Legup/wiki/Light%20up-Rules)
 - [Tree Tent](https://github.com/Bram-Hub/Legup/wiki/Tree-Tent-Rules)
 - [Skyscrapers](https://github.com/Bram-Hub/Legup/wiki/Skyscrapers-Rules)
 - [Short Truth Table](https://github.com/Bram-Hub/Legup/wiki/Short-Truth-Table-Rules)

After running the `Legup.jar` file,

<img width="335" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/61c0a410-54ed-4e70-90bd-2ac6eb14e4f5">

click Solve Puzzle. In the file navigation popup window, navigate to the different LEGUP puzzles. Unless the local path was changed, they can be found in `C:\Users\your_username\Documents\GitHub\LEGUP\puzzles files`.

<img width="443" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/3f741e06-b95a-4800-9ccb-18d93d645817">

LEGUP has multiple puzzles. Each puzzle has its own set of rules, but they all share common elements to make defining or interpreting a new puzzle fairly straightforward. Open the folder of what puzzle you desire to solve, 

<img width="444" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/80e04850-c117-462a-9f98-30c45919820d">

and then open the folder of what grid size for your chosen puzzle you desire to solve. 

<img width="445" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/8ce7c295-4ef3-4e9b-a333-4337a6b3c93a">


Then select a puzzle and press Open to begin solving it. Note that depending on the puzzle, as well as the specific instance of the grid for that puzzle (each exact file opened), certain functionalities may be in development and thus not fully complete.

For this example we use a Light Up puzzle. Light Up Rules: [https://github.com/Bram-Hub/Legup/wiki/Light%20up-Rules](https://github.com/Bram-Hub/Legup/wiki/Light%20up-Rules)

<img width="960" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/c94b81ad-d50a-42d6-a544-9e5f8cd1bc48">

# Solving the Board

In the Rules section of the window, there are two kinds of rules that must be used to justify each individual step made to advance the solving of the board: direct rules and case rules. Another kind of rule is a contradiction rule, which lets you rule out a case. You may select one of these in the Rules section to find each category's rules, and you may search for them if you wish by selecting Search Rules. You may also hover over one of them with your cursor, see a tiny popup of a description of the rule appear near your cursor.

## Create tree element

Tutorial on how to progress your proof tree:

### Select starting node (board state)

First you always want to ensure you have selected the board state you wish to progress from- to either branch from, merge, or bring to a dead end via contradiction. After clicking on any node you wish to start with in the Proof Tree (initially there will only be one, representing the initial board state), when the node turns blue, it means you have selected it.

_NOTE: You may select multiple by holding Ctrl while clicking._

_NOTE: The state of the board in the top-right section of the program will change as you click on different nodes to reflect their different board state representations._

### Choose rule

After selecting the node you will progress from, go to the Rules section of the window and find a rule that can be applied given the node's current board state. 
* Case Rules let you split up your node into multiple newly branched valid nodes, to reflect multiple possibilities that are available on the board.
* Direct Rules let you convert your current node from its current form to just one new form, to reflect changes to the board that must happen given the state it is in.
* Contradiction Rules let you bring a node to a dead end, representing a board state that progressed to the point of a contradiction, which would therefore be eliminated from the Proof Tree's valid branches. After this rule is applied properly, you would see the node in question turn red in the Proof Tree and also point with a green arrow to a red 'X'.

Left click on one.

### Choose cell to apply rule to

Then left click on the numbered cell which you wish to apply the rule to in the 'Board' section in the top-right. (Selecting just the node you're applying it to is not enough- since LightUp's rules all have to do with its numbered cells, it's mandatory to specify which numbered cell of your selected node's board state you wish to apply the rule too.)


Important notes:
* If you applied your rule on a numbered cell which doesn't have a logical reason to have that rule applied, you will see a red arrow branch off from the selected node into a red 'X', symbolizing a failure to branch off a new valid node from your current node.
* What if I have multiple identical leaf nodes in my Proof Tree? (leaf nodes are nodes without any nodes that branch out from it- aka child nodes) You can merge them by selecting them both by clicking while holding Ctrl, and then pressing the merge button to the left of the Proof Tree, which looks like this:
<img width="65" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/9bf321f5-d95d-4586-a348-c57039938eea"> to merge them to one node.
* Hovering over an arrow in the proof tree with your cursor shows - next to your cursor - the image corresponding to the rule you justified that move with. It also outlines in red the cells in the board which were changed that step.
* Hovering over a circle reveals the instance of the board that it represents, in the board window.

## Remove tree element

To remove a circle (board instance) or a step (arrow), have it selected by left clicking on it, and then press the `-` button in the proof tree section of the window.

## To check if you properly solved the puzzle

Once you have completed your proof tree, click 'Check' at the top, and it will display a message indicating if you did.

# Puzzle Editor Tutorial

The puzzle editor allows for the creation of new puzzles or editing previously created puzzles.

### Common Definitions

 - **Grid:** A coordinate plane where each coordinate consists of a single cell.
 - **Cell:** An element in a grid (usually in the form of a square).
   * A cell is unknown if its content is unknown.
   * A cell is adjacent to another cell if they are orthogonally adjacent (orthogonal directions consist of left, right, up, and down).
   * A cell adjoins another cell if they are either orthogonally or diagonally adjacent.
 - **Content:** The content or data inside a single cell.
 - **Adjacency Path:** A path of cells that are adjacent to each other.
   * i.e. A sequence of cells where any two successive cells in the sequence are adjacent to each other.
 - **Adjacency Region:** A set of cells that are all adjacent to each other.
   * i.e. For any two cells of the set there is an adjacency path from one to the other.
 - **Dimensions:** The size of the board, formatted as rows * columns.

### Available Puzzles
 - [Nurikabe](https://github.com/Bram-Hub/Legup/wiki/Nurikabe-Rules)
 - [Light Up](https://github.com/Bram-Hub/Legup/wiki/Light%20up-Rules)
 - [Tree Tent](https://github.com/Bram-Hub/Legup/wiki/Tree-Tent-Rules)
 - [Skyscrapers](https://github.com/Bram-Hub/Legup/wiki/Skyscrapers-Rules)
 - [Short Truth Table](https://github.com/Bram-Hub/Legup/wiki/Short-Truth-Table-Rules)

### Creating a new Puzzle

After running the `Legup.jar` file,

<img width="335" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/61c0a410-54ed-4e70-90bd-2ac6eb14e4f5">

click Create Puzzle. The popup window will differ based on whether the puzzle accepts text input or grid size to initialize the board. The two images below show the input for a Nurikabe puzzle and a Short Truth Table puzzle.

<img width="450" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/36fdb609-7589-46b6-926f-3f659e629f81">

<img width="452" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/731844ad-bd58-45c5-a117-337df678502a">

Some puzzles may have restrictions on the size of the board created. For example, when creating nurikabe puzzles, the number of rows and columns must both be greater than 1.

Once valid dimensions are given, an empty board is created. In this example, we will create a new Nurikabe puzzle of size 3 by 4. Nurikabe puzzle Rules: 
[https://github.com/Bram-Hub/Legup/wiki/Nurikabe-Rules](https://github.com/Bram-Hub/Legup/wiki/Nurikabe-Rules)

<img width="800" alt="Puzzle Editor with Empty Nurikabe Board" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/e13d40d3-fb2c-4879-aa47-474d580c2b4c">

To start adding rules, skip to the Adding Rules section.

## Editing an existing Puzzle

Click Edit Puzzle and select the premade puzzle file to edit. There are several pre-created puzzles in the LEGUP directory. Unless the local path was changed, they can be found in `C:\Users\your_username\Documents\GitHub\LEGUP\puzzles files`. 

<img width="443" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/98860754/3f741e06-b95a-4800-9ccb-18d93d645817">

# Adding Rules

In the Rules section of the window, there are two types of elements that can be added to a puzzle: Placeable elements and Non-placeable elements. Placeable elements are elements that the puzzle solver can edit. In our case, the player can toggle cells between white, black, and unknown. Non-placeable elements are tiles that the player cannot edit. The clue tiles are immutable by the player when they are solving the puzzle. Hovering over any tiles gives the name of the tile, along with a short description.

Click on an element, then click on a corresponding cell in the grid to set the content of the cell to the selected element. For a nurikabe clue tile, clicking on the tile advances the value by one, while right-clicking decreases the value by one.

<img width="802" alt="image" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/f6cd9349-28bf-4e9b-8b64-f25452b9163c">

## Saving the puzzle

Go to File > Save As in the context menu. In the file navigation popup window, select a location to save your new puzzle. To leave the puzzle editor, go to File > Exit.

<img width="157" alt="Context Menu with the File dropdown selected" src="https://github.com/Bram-Hub/LEGUP/assets/56417002/7a08b275-2a5d-4fe5-9186-5904936e1bdd">

Now all that's left to do is prove whether or not the puzzle is solvable! To solve the puzzle, click on Solve Puzzle, open your newly created puzzle, and follow the Proof Editor Tutorial to create a solution.