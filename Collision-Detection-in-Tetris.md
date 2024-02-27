## **1. Introduction**

**The Importance of Collision Detection:**  Emphasize how collision detection is fundamental to Tetris gameplay. Explain that it ensures shapes behave realistically, preventing them from passing through other blocks or the boundaries of the game board.

## **2. Collision Scenarios**

* List the specific situations in your Tetris game where you implement collision detection:
    * **Shape Spawning:** Checking if a newly generated shape overlaps with existing blocks at the top of the board.
    * **Downward Movement:**  Preventing a shape from moving down if it would collide with the board's bottom boundary or settled blocks.
    * **Lateral Movement:** Ensuring a shape cannot move sideways into occupied spaces or outside the board's side boundaries.
    * **Rotation:**   Verifying that rotating a shape won't result in any of its tiles ending up in invalid positions (overlapping other blocks or outside the board).

## **3. Collision Detection Techniques**

* **Method Overview:** Describe your primary approach. Here are some possibilities:
    * **Coordinate Comparison:** Iterating through the tiles of a shape and comparing their coordinates directly against the tiles of the board or other settled shapes. 
    * **Bounding Boxes:**  Using simplified rectangular bounding boxes around shapes to do an initial quick collision check before more detailed checks.
    * **Other:** If you used a more advanced technique (like spatial partitioning), outline it here.

* **Code Snippet:**  Share a relevant portion of your code, perhaps from the `fallBlocked()`, `moveBlocked()`, or `rotate()` functions, where your collision detection logic resides.

* **Explanation:** Walk through your code and explain how it implements your chosen collision detection technique. 

## **4. Optimization Considerations**

* **Discuss Trade-offs:** Did you prioritize speed or accuracy in your collision detection? Explain any choices you made between different methods.
* **Potential Optimizations:** If applicable, mention potential optimization techniques for collision detection that you could explore in the future (e.g., spatial hashing, quadtrees).

## **5. Example**

* **Visual Representation:** Provide a simple diagram or an animated GIF showing a shape before and after a collision is detected in one of the scenarios mentioned above. This visualizes  how your detection algorithm works.

### **Additional Notes**

* **Link to Other Pages:** Cross-link this page with your rotation matrix page and potentially your gravity algorithm page, as these concepts are often intertwined in Tetris implementations.

**Let me know if you'd like help crafting the code snippet and explanation sections tailored to your specific implementation!**
