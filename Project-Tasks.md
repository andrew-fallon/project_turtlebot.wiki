**Initial State**
* Goal: Build map at origin to account for LIDAR blindspot
* Dependencies: spin, pose_ctrl/A* 
* Assumptions: obstacle free placement
* Drive 0.6 meters forward 
* Spin 180 degrees CW
* Drive 1.2 meters forward
* Spin 180 degrees CW
* Drive 0.6 meters (back to origin)

**Frontier Exploration**


**Return to Object**
* Reorder supervisor
* Clean up marker array code (add all objects to one array?)
* Frontier exploration
* LIDAR blind spot accommodations (initial localization)
* Item request code (autonomously return)
* ASTAR - eliminate diagonal paths?
