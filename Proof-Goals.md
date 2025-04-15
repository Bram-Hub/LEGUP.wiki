As LEGUP is intended to help teach formal logic proofs, it should include some proof condition, such as "prove that a solution exists" or "prove that the cell at (1, 1) must be white". 

## Proof Goal

There are currently 6 different goals:
1. Prove the board is solvable
2. Prove the board is unsolvable 
3. Prove the cell(s) at a given location must be of one specified type
4. Prove the cell(s) at a given location might be a different type than specified
5. Prove the cell(s) has a specific value
6. Prove the cell(s) can have multiple values

All of these should be applicable to every puzzle type.

The Proof conditions for specific cells can be visualized as a 2x2 grid
------------------------------------------------------
|                 | Given Type    | Unspecified Type |
| --------------- | ------------- | ---------------- |
| One Value       | Goal 3        | Goal 5           |
| Multiple Values | Goal 4        | Goal 6           |
------------------------------------------------------

## Default Goal

The default goal is to find all solutions. 