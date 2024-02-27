## 1. Overview

**Purpose**: Briefly explain the role of rotation matrices in the Tetris game (enabling players to rotate Tetromino shapes).

**Concept**: Provide a concise summary of how rotation matrices work in a mathematical context. You can link to external resources for a deeper mathematical explanation, but the focus here should be on how you applied them in code.

##  2. Code Implementation

**Code Snippet**: Share the relevant portion of your Processing code that implements the rotation matrix logic, likely within the rotate() method of your Shape class.

**Explanation**: Break down the code step-by-step:

**How you define the rotation matrix**: Did you use a hardcoded 2D array or a function to generate it?

**Matrix Multiplication**: Explain how you perform matrix multiplication between the rotation matrix and the coordinates of the shape's tiles to achieve the new positions.

**Collision Handling**: Describe any checks you added to prevent rotations that would place the shape outside the board boundaries or into occupied spaces.

## 3. Considerations

**Choice of Rotation Center**: Did you rotate shapes around their pivot point, or a different center? Explain your decision.
Optimization: Did you consider any optimizations to make the rotation calculation more efficient?

## 4. Example

**Visual**: If possible, include a simple diagram or animation demonstrating how a shape (like the 'L' Tetromino) is transformed by your rotation matrix. This helps visualize the concept.
![](https://i.stack.imgur.com/IJEHI.jpg)

**Clarity**: Focus on making your explanation clear to someone with programming knowledge who may not have an in-depth background in linear algebra.
**Context**: In the main page of your wiki, link to this rotation matrix page from a section describing the core features of your Tetris game.
Example snippet for Inspiration (adjust based on your implementation)

### Processing

```void rotate(int direction) {
  // Assuming a 2x2 rotation matrix
  float[][] rotationMatrix;
  if (direction == 0) { // Rotate left`
    rotationMatrix = new float[][] { {0, -1}, {1, 0} }; 
  } else { // Rotate right 
    rotationMatrix = new float[][] { {0, 1}, {-1, 0} };
  } 

  // ... Code to perform matrix multiplication and 
  // update the positions of the Shape's Tile objects ...```

}
