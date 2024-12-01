# Welcome to the Amazon Warehouse blog!


----------------------------------------------

# **Introduction**

The objective of this practice is to implement the logic that allows a logistics robot to deliver shelves to the required place by making use of the location of the robot. The robot is equipped with a map and knows its current location in it. The main objective will be to find the shortest path to complete the task.

![image](https://github.com/user-attachments/assets/5e3e6e94-405c-40dc-910b-6dc42e17675f)


----------------------------------------------

# **API**

- import HAL - to import the HAL(Hardware Abstraction Layer) library class. This class contains the functions that sends and receives information to and from the Hardware(Gazebo).
- import GUI - to import the GUI(Graphical User Interface) library class. This class contains the functions used to view the debugging information, like image widgets.
- HAL.getPose3d() -  returns x,y and theta components of the robot in world coordinates. The function returns an x,y based in this axis reference, with (0,0) next to the robot spawn in Warehouse 1
- HAL.getSimTime() - returns simulation time
- HAL.setV() - to set the linear speed
- HAL.setW() - to set the angular speed
- GUI.showPath(array) - shows a path on the map. The parameter should be a 2D array containing each of the points of the path
- GUI.getMap(url) - returns a numpy array with the image data in a 3 dimensional array (R, G, B) of values between 0-1. The URLs of the worlds are in the Supporting information section.
- GUI.showNumpy(mat) - Displays the matrix sent. Accepts an uint8 numpy matrix, values ranging from 0 to 127 for grayscale and values 128 to 134 for predetermined colors (128 = red; 129 = orange; 130 = yellow; 131 = green; 132 = blue; 133 = indigo; 134 = violet).

----------------------------------------------

# Step by step

## Size conversions.

First step is to create a conversion from map pixels to real coordinates and real coordinates to pixels. For this we need to take into account both map and real world coordinates:

MAP_WIDTH = 415 p

MAP_HEIGHT = 279 p

REAL_WIDTH = 20.62 m

REAL_HEIGHT = 13.6 m


For those conversions, we are using scaling coefficients that allow us to know the relationship between every pixel and every real world coordinate.
```
MAP2REAL_COEF_X = REAL_WIDTH / MAP_WIDTH
MAP2REAL_COEF_Y = REAL_HEIGHT / MAP_HEIGHT
```

## Map pixels

Next step is initializing a matrix with the map size in order to keep every pixel´s color. So that we convert the map to a binary representation where white pixels represent free space, and black pixels represent obstacles.

To ensure that the robot is navigating without bumping into an obstacle, we must dilate obstacles in the map. Obstacles are expanded based on the robot's radius and map resolution. A square area around each obstacle is set to black (value 0).

We have all shelf locations and so the deposit locations. Shelf locations values are real coordinates and deposit locations are set in pixels, which does not matter as we have the converion promlem already solved.

We will be planning the holonomic robot´s trajectory from the spawnpoint to the first shelf center, it will be lifted up and carried to the first deposit. The map will be updated, as the deposit has changed its location and now we can turn the black pixels from its original place to white and turn the new pixels from the deposit where the self is located, to black. We will be repeating this with every shelf from its location to its deposit location.

Now that we have everything we need and the map is dilated, it is time to use the Open Motion Planning Library.

## Open Motion Planning Library

This implementation is designed to plan a safe and efficient path for the robot within a given environment while considering potential obstacles. It ensures the robot avoids collisions and dynamically adjusts based on whether it is carrying a load.

The algorithm is: 
- Set Start and Goal Points: Convert real-world coordinates to map pixel coordinates.

- Call plan_path with the start and goal points.

- Use isStateValid or isStateValidwithLoad dynamically based on the robot's state(with or without load), to avoid hitting obstacles.

- Uses RRTstar (Rapidly-exploring Random Tree Star). Which is an advanced sampling-based motion planning algorithm. While RRT focuses on quickly finding a path, RRTstar  finds an optimal solution.

- Use the planned path to navigate the robot to the goal. (Last part)

To check when a state is valid (isStateValid()), we are using this logic: 

The plan validates a state for the robot itself or carrying a load. A circular area fitting the robot or the load dimensions is checked for obstacles. It checks all pixels within the circle for obstacles. If there aren't any, then that state can work.

![image](https://github.com/user-attachments/assets/1bffee57-1151-48d7-ad92-fc32273e18c6)

![image](https://github.com/user-attachments/assets/d24b0a2c-a2a5-418a-b170-6584e98360d5)

https://github.com/user-attachments/assets/2a578281-7903-4edc-b60a-0179d3c8258c

