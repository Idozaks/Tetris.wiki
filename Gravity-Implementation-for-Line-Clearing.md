Option 1:  Gravity Algorithm

Page Title: Gravity Implementation for Line Clearing

Content

Purpose: Explain how gravity is essential after line clears to simulate realistic Tetris behavior.
Algorithm Overview: Describe the steps involved in your gravity function:
Identifying 'floating' segments of blocks.
Treating these segments as independent shapes.
Applying the Fall() logic to drop them.
Code Snippet: Share the relevant code for your gravity function.
Complexity: Discuss the challenges and any interesting techniques used to identify and move tile segments accurately.
Option 2: Collision Detection

Page Title: Collision Detection in Tetris

Content

Importance: Explain why collision detection is crucial in multiple aspects of Tetris gameplay.
Applications: List the specific scenarios where you implement collision detection:
Preventing invalid shape spawns at the start.
Determining if a downward move is valid.
Checking if a rotation would put tiles in invalid positions.
Detecting when a shape settles on the board or other tiles.
Methods: Briefly describe the techniques you used (comparing tile coordinates, bounding boxes, etc.).
Why these choices:

Crucial Mechanics: Both gravity and collision detection are fundamental to replicating Tetris mechanics accurately. Explaining them demonstrates your understanding of core game development concepts.
Complexity: These algorithms offer the opportunity to showcase your problem-solving and coding skills.
Additional Considerations

Visuals: If possible, include diagrams or animations to illustrate how your algorithms work visually. This aids understanding.
Linked Pages: Make sure to cross-link your wiki pages. For example, your collision detection page could link to your rotation matrix page, as rotations may need to be validated against collisions.
