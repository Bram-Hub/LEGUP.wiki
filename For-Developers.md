## Description of the Dev Tabs

* [Programming Standards][standards] - Explaining the work flow, commenting guide, steps to make an issue, and how to submit a pull request. 
* [Naming Convention][convention] - Describes the naming conventions for folders and functions. As well as describing key words that are shared across projects.
    * [Folder Structure][folders_Conventions] - Description the structure of the folder system as well as puzzle rules and puzzle files. 
* [Developer Setup Guide][dev_setup] - Shows how to set up one's environment for working on LEGUP in Windows and Mac.
* [Alternative Developer Setup Guide (linux)][dev_setup_linux] -  Shows how to set up one's environment for working on LEGUP in Linux.
* [Pointers for Getting Started][pointers_for_getting_started] - List of what is completed and what is good place to start working on LEGUP for people who are new to the project. 
* [Guide to Implementing Puzzles][implementing_puzzles] - This page aims to be a straightforward guide for developers in creating a new puzzle for LEGUP.

     * [Organization and Classes][Organization_Classes] - Walks one through the process of Organization and setting up how the classes are meant to be formatted. 
     * [Adding Rules][adding-rules] - Walks one through how to add rules for the Contradiction Rule, Case Rule, and Direct Rule. 
     * [GUI][gui] - Walks one through how to implement the visual aspect to the puzzle.
     * [Puzzle Files, Importing, and Exporting][puzzle-files-importing-and-exporting] - Shows how to set up exporting, importing, and how to set up the XML file. 

* [Guide to Implementing the Puzzle Editor Functionality for a Puzzle][implementing-puzzle-editor-functionality] - (WIP) Shows how to set up a puzzle to be able to be used in the file editor. 
       
     * [Enabling puzzle file creation][enable-puzzle-file-creation] - Shows what changes needed to be made to what configs to get the file creation working. 
     *  [Specifying valid board dimensions][specifying-valid-board-dimensions] - Setting up board restrictions and dimensions.
     * [Creating tiles][creating-tiles] - Shows how to create tiles for the puzzle. 
     * Initializing an empty puzzle. Each puzzle will only use one of the two methods:

        * [From row and column input][initializing-an-empty-puzzle-from-row-and-column-input] - Shows how to interpret puzzles from a row - column based input.  
        * [From text input (WIP)][initializing-an-empty-puzzle-from-text-input] - Shows how to interpret puzzles from a text based input. Need to add more code to show an example.  
     * [Implementing cell modification functionality][implementing-cell-modification-functionality] - shows how to allow for cell modification 
     * [Implementing the ability to save files][implementing-the-ability-to-save-files] - shows how to implement saving of files using the `PuzzleExporter`
* [Guide to the UI][UI_Guide] - Explains the good practices for UI development and how the more complicated features work.As well as explaining how images are displayed. 
* [Goal Conditions][goals_conditions] - Explaining how to use goal conditions and how they are implemented. 
* [Template for the Wiki][puzzle_template] - A template for how to set up a wiki page for a puzzle.  
* [Native Binary Compilation Information for Windows][windows_installer_compilation] - Shows how to compile the files on Windows using Launch4j.
* [Test Suite Documentation][test_docs] - Where all the puzzle documentation for the test cases are.

    * [Nurikabe Test Suite Docs](https://github.com/Bram-Hub/LEGUP/wiki/Nurikabe-Test-Suite-Docs)
    * [Tree Tent Test Suite Docs](https://github.com/Bram-Hub/LEGUP/wiki/Tree-Tent-Test-Suite-Docs) 
    * [Star Battle Test Suite Docs](https://github.com/Bram-Hub/LEGUP/wiki/Star-Battle-Test-Suite-Docs)
    * [Light Up Test Suite Docs](https://github.com/Bram-Hub/LEGUP/wiki/Light-Up-Test-Suite-Docs) 

* [UML Diagrams][uml_diagrams] - A description of how to create UMLs 
  * [UML UI][ui-diagrams] - Collection of all the UML Diagrams for the UI
  * [UML Puzzles][puzzle_umls] - Collection of all the UML Diagram for the each of the Puzzles. 


[standards]: https://github.com/Bram-Hub/Legup/wiki/Our-Programming-Standards
[convention]: https://github.com/Bram-Hub/LEGUP/wiki/Project-Convention 
[folders_Conventions]: https://github.com/Bram-Hub/LEGUP/wiki/Project-Convention#folder-structure 
[dev_setup]: https://github.com/Bram-Hub/Legup/wiki/Developer-Setup-Guide
[dev_setup_linux]: https://github.com/Bram-Hub/LEGUP/wiki/Alternative-Developer-Setup-Guide-(Linux)
[pointers_for_getting_started]: https://github.com/Bram-Hub/Legup/wiki/Some-Pointers-for-Getting-Started
[implementing_puzzles]: https://github.com/Bram-Hub/Legup/wiki/Implementing-Puzzles
[Organization_Classes]: https://github.com/Bram-Hub/Legup/wiki/Implementing-Puzzles#organization-and-classes
[adding-rules]: https://github.com/Bram-Hub/Legup/wiki/Implementing-Puzzles#adding-rules
[gui]: https://github.com/Bram-Hub/LEGUP/wiki/Implementing-Puzzles#gui 

[implementing-puzzle-editor-functionality]: https://github.com/Bram-Hub/Legup/wiki/Implementing-the-Puzzle-Editor-Functionality-for-a-Puzzle
[enable-puzzle-file-creation]: https://github.com/Bram-Hub/LEGUP/wiki/Implementing-the-Puzzle-Editor-Functionality-for-a-Puzzle#enabling-puzzle-file-creation 
[specifying-valid-board-dimensions]:https://github.com/Bram-Hub/LEGUP/wiki/Implementing-the-Puzzle-Editor-Functionality-for-a-Puzzle#specifying-valid-board-dimensions 
 [creating-tiles]: https://github.com/Bram-Hub/LEGUP/wiki/Implementing-the-Puzzle-Editor-Functionality-for-a-Puzzle#creating-tiles
[initializing-an-empty-puzzle-from-row-and-column-input]: https://github.com/Bram-Hub/LEGUP/wiki/Implementing-the-Puzzle-Editor-Functionality-for-a-Puzzle#initializing-an-empty-puzzle-from-row-and-column-input
[initializing-an-empty-puzzle-from-text-input]: https://github.com/Bram-Hub/LEGUP/wiki/Implementing-the-Puzzle-Editor-Functionality-for-a-Puzzle#initializing-an-empty-puzzle-from-text-input
[implementing-cell-modification-functionality]:https://github.com/Bram-Hub/LEGUP/wiki/Implementing-the-Puzzle-Editor-Functionality-for-a-Puzzle#implementing-cell-modification-functionality
[implementing-the-ability-to-save-files]:https://github.com/Bram-Hub/LEGUP/wiki/Implementing-the-Puzzle-Editor-Functionality-for-a-Puzzle#implementing-the-ability-to-save-files

[puzzle-files-importing-and-exporting]: https://github.com/Bram-Hub/LEGUP/wiki/Implementing-Puzzles/_edit#puzzle-files-importing-and-exporting
[UI_Guide]: https://github.com/Bram-Hub/LEGUP/wiki/Guide-to-the-UI
[goals_conditions]:https://github.com/Bram-Hub/LEGUP/wiki/Goal-Conditions  
[puzzle_template]:https://github.com/Bram-Hub/LEGUP/wiki/Template-for-Puzzle-Wikis
[windows_installer_compilation]: https://github.com/Bram-Hub/Legup/wiki/Windows-Installer-Compilation
[test_docs]: https://github.com/Bram-Hub/LEGUP/wiki/Test-Suite-Docs

[uml_diagrams]:https://github.com/Bram-Hub/LEGUP/wiki/UML-Diagrams 
[ui-diagrams]: https://github.com/Bram-Hub/LEGUP/wiki/UI-UMLS 
[puzzle_umls]: https://github.com/Bram-Hub/LEGUP/wiki/Puzzle-UMLs