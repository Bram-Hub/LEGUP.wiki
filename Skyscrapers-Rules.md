# Skyscrapers
Skyscrapers is a puzzle with unfilled squares shown in gray. Your task is to fill all the squares with numbers without breaking the rules of the game.

Clicking on a tile increases the number in the square by 1, up to the width of the board.

Clicking on a tile of max height returns it to blank.

# Rules 
### Here are the direct rules of the puzzle

1) Each row and column must contain the numbers 1-N, N being the width of the board.

2) The numbers outside the board indicate the number of buildings visible from that perspective in that row or column. A larger number indicates a taller building, and taller buildings obscure the smaller buildings behind them.

# LEGUP Proof Rules
## Case Rules

### Cell For Number 

![CellForNumber](https://github.com/user-attachments/assets/0dcecd0e-906e-4127-935c-747c16160962)

Use this rule to create a branch in the proof for each possible location of the given number along the given row of column. Does not branch into cases that create a duplicate contradiction.

### Number For Cell

![NumberForCell](https://github.com/user-attachments/assets/92a67af7-8264-418b-b5d5-2932bffae532)

Use this rule to create a branch in the proof for each possible value of the given cell. Does not branch into cases that create a duplicate contradiction.

## Contradiction Rules

### Duplicate Number

![DuplicateNumber](https://github.com/user-attachments/assets/eb89e398-27a4-4044-853e-b6da5e0ff860)

This can be easily derived from Rule #1. Use this when a number appears twice in a row or column

### Unresolved Number

![UnresolvedNumber](https://github.com/user-attachments/assets/5419da04-c98d-4802-8284-92561bc74666)

Comes from Rule #1. Use this when Cell For Number returns no cases. No possible cell for a number without a duplicate contradiction.

### Unresolved Cell

![UnresolvedCell](https://github.com/user-attachments/assets/e6e4cdfc-0e9b-496d-83e6-4e90f2c3d7c5)

Comes from Rule #1. Use this when Number For Cell returns no cases. Elimination leaves no possible number for a cell.

### Too Few Visible

![InsufficientVisibility](https://github.com/user-attachments/assets/4eb07ddd-8ff7-44d9-9ebe-21f6f4dcad8b)

Derived from Rule #2. Use this when there are less skyscrapers visible in a row or column than there should be.

### Too Many Visible

![ExceedingVisibility](https://github.com/user-attachments/assets/accf12ed-d4e8-49bb-b045-2d66c427b3c3)

Derived from Rule #2. Use this when there are more skyscrapers visible in a row or column than there should be.

### Preemptive Visibility

![PreemptiveVisibility](https://github.com/user-attachments/assets/f82f0452-d433-4002-ad36-cd490587cebc)

Derived Rule #2. Use this when the row/col isn't full yet, but a visibility contradiction is inevitable.

## Direct Rules

### N-Edge

![NEdge](https://github.com/user-attachments/assets/3ee2027e-b952-4b2c-92a7-6cb1a3a56982)

A combination of Rules #1 and #2. Use this when N, the width of the board, appears as a clue. The numbers must appear in order increasing away from that clue.

### Last Non-Duplicate Cell

![LastCell](https://github.com/user-attachments/assets/f1887ed2-5988-4bbe-a1ef-c096c6a8c1bc)

From Rule #1. Use this when there is only one Cell For Number that does not create a Duplicate Contradiction.

### Last Non-Duplicate Number

![LastNumber](https://github.com/user-attachments/assets/ebe4aa8d-324f-4ef0-ad39-6d210855b98f)

From Rule #1. Use this when there is only one Number For Cell that does not create a Duplicate Contradiction.

### Last Visible Cell

![FixedMax](https://github.com/user-attachments/assets/d9511111-a629-451b-aabf-1e22f04a2ac1)

From Rule #2. Use this when there is only one Cell For Number that does not create a Preemptive Visibility Contradiction.

### Last Visible Number

![OneEdge](https://github.com/user-attachments/assets/7b051d33-09eb-44d5-a4cf-f073afb82808)

From Rule #2. Use this when there is only one Number For Cell that does not create a Preemptive Visibility Contradiction.