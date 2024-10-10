# Welcome to the Localized Vacuum Cleaner blog!


----------------------------------------------

# **Introduction**

The objective of this practice is to implement the logic of a navigation algorithm for an autonomous vacuum cleaner by using the robot location. The robot is equipped with a map to know it’s current location in it. The main objective will be to cover the largest area of ​​a house using the programmed algorithm. In this case the algorithm we will be using is: **Backtracking Spiral Algorithm (BSA)**

![image](https://github.com/user-attachments/assets/6407a26b-3b42-495d-b415-7b629c542994)

----------------------------------------------

# **Resolution**

First of all we need to get to know the robot API: 
- HAL.setV() - to set the linear speed
- HAL.setW() - to set the angular velocity
- HAL.getPose3d().x - to get the X coordinate of the robot
- HAL.getPose3d().y - to get the Y coordinate of the robot
- HAL.getPose3d().yaw - to get the orientation of the robot

In my case, I will be using the function 'get_robot_position()' to get these last 3 numbers in only one call.

- GUI.showNumpy(mat) - Displays the matrix sent. Accepts an uint8 numpy matrix, values ranging from 0 to 127 for grayscale and values 128 to 134 for predetermined colors.

- GUI.getMap(url) - Returns a numpy array with the image data in a 3 dimensional array (R, G, B, A). The URL of the Vacuum Cleaner Loc map is ‘/RoboticsAcademy/exercises/static/exercises/vacuum_cleaner_loc_newmanager/resources/mapgrannyannie.png

----------------------------------------------

# Step by step

First of all, we need the relation between the real robot position and the pixel it is located in. To do this, we move the robot to the upper left corner

![image](https://github.com/user-attachments/assets/f5747890-41be-46fe-ad3f-a58ebb332400)

We can get the real position by using: get_robot_position(). Now we need to guess in which pixel the robot actually is. To do so, we will be first loading the map:

```python3
map_url = '/RoboticsAcademy/exercises/static/exercises/vacuum_cleaner_loc_newmanager/resources/images/mapgrannyannie.png'
map_data = GUI.getMap(map_url)
```
Then we will be using this matrix to search through it until we are able to know the upper left pixel coordinates.


![image](https://github.com/user-attachments/assets/fa247ac3-8433-4fec-97d5-d0cc85dacfb6)
![image](https://github.com/user-attachments/assets/8015204e-c416-4c59-afaa-26686a4a6e31)


By using a loop we can guess that pixel: 

```python3
for i in range(rows):
         for j in range(cols):
             current_value = matrix[i, j]
            
             # Compare values
             if current_value != previous_value:
                 return 
```

After this is done, we have guessed that the real coordinates x = 5.101 and y = -3.283 could refer to the pixel: (68,48). Besides, it is important to calculate the size of the robot in pixels, because the pixel we are trying to locate is the one on the corner and our robot is located to that pixel a distance R (its own radius). That is why in here if, for example, robot radius is 10 pixels, we will be adding those 10 pixels to X and other 10 to Y, as the center robot pixel is located that exact distance from the pixel we've guessed.

This has to be done in the lower left and lower right corners, using the same loop method to guess the corner pixel and then the real one adding the radius. Take into account that in those other corners you may even have to take away the distance. as the axes are: Y axis left to right and X axes up to down.

You can also delete the wall and locate the robot in the exact same pixel the corner was, so that there will be no need of calculating anything.

Robot dimensions are given in the wiki: 16x16 pixels

----------------------------------------------

### **Conversion**
Now that we have a bunch of points, we can convert real positions to pixels. This will be done by using an affine transformation:

![image](https://github.com/user-attachments/assets/0c369524-e847-435a-98a6-3922b30e28ca)


It is applied to convert the real-world coordinates (xreal,yreal) into pixel coordinates (xpixel,ypixel). For that, we use these equations:

```
[x_pixel]     [ a   b ]   [x_real]       [tx]
|       |  =  |       | * |      |   +   |  |
[y_pixel]     [ c   d ]   [y_real]       |ty]
```

We use the function solve_affine_transformation(real_coords, pixel_coords) to find the affine transformation parameters based on the three reference points.
Once the affine transformation parameters are calculated, they are applied to convert any real world coordinates into pixel coordinates.

The exact same thing is done, but this time, backwards. In this case we have to invert the affine transformation matrix to get the real coordinates from pixels.

This is the logic that is being used in map2real() and real2map() functions, to convert pixels to coordinates or so.

-------------------------------------------------

To get the parameters in this transformation, we are going to use an example:

Given three real-world points p<sub>1</sub>, <sub>p2</sub>, and <sub>p3</sub> with coordinates:

p1=(x1,y1)
p2=(x2,y2)
p3=(x3,y3)

and their corresponding pixel coordinates:

p1=(x<sub>pixel1</sub>,y<sub>pixel1</sub>)

p2=(x<sub>pixel2</sub>,y<sub>pixel2</sub>)

p3=(x<sub>pixel3</sub>,y<sub>pixel3</sub>)

The function solves the following system of equations for the parameters a, b, tx, c, d, and ty:

x<sub>pixel1</sub>=a⋅x1+b⋅y1+tx

y<sub>pixel1</sub>=c⋅x1+d⋅y1+ty

x<sub>pixel2</sub>=a⋅x2+b⋅y2+tx

y<sub>pixel2​</sub>=c⋅x2+d⋅y2+ty

x<sub>pixel3​</sub>=a⋅x3+b⋅y3+tx

y<sub>pixel3</sub>=c⋅x3+d⋅y3+ty


The A matrix is constructed using the real-world coordinates, and the vector b contains the pixel coordinates.

The transformation parameters (a,b,tx)(a,b,tx) for the xpixel  coordinates and (c,d,ty)(c,d,ty) for the ypixel coordinates are computed by solving the system of linear equations A⋅params=b.

----------------------------------------------

### **Cell map**

Then we have to create a matrix so that we can display it by using GUI.showNumpy(matrix_name). We will be including each pixel color ( 0 or 127) and then every time a cell is marked as seen or visited, we will use red color to mark it down (128). 

To do the conversion from pixels to cells, firs we need to convert the map into a matrix with colors, which will be made by getting the dominant color of a cell. In my case cells are 20x20 pixels ( more than the robot diameter). In that case, we can get the dominant color in those 20x20 pixels and then assign the cell color. We are actually doing a 'handmade' erosion.

To guess in which cell is a pixel or which pixel can be related to a cell, we simply divide the map width and height by the cell size we want. By multiplying or dividing we can guess that. Take into account that when we transform the cell, we are given the top left pixel.

----------------------------------------------
### **BSA algorithm**

We will be using this algorithm to get the whole path before moving around. Once we get the path, we simply use navigation to iterate through the path and follow each cell.

The robot checks neighboring cells in a prioritized order (for example, moving up first, then right, down, and finally left).

The robot moves to a new valid neighboring cell and marks it as visited.
If no valid neighboring cells are found (the robot is surrounded by obstacles or has already visited the neighboring cells), it implements a  **checkpoint recovery system**, that is described later.

This process of moving forward and backtracking continues until the entire grid is covered.

----------------------------------------------

### **Navigation**

To navigate we are using the same method as the one used in the exercise 4 made last year course. Which is by creating a function and the input values are the target. The function recursively gets the robot location, and uses the Euclidean distance to get closer to the objective:

![image](https://github.com/user-attachments/assets/fa4ab71d-e9b0-42d0-a8dd-6c1a32b506dc)
 
To make the vacuum cleaner get to the cell we are using the logic of spinning and facing the target.As we keep iterating, we want to keep decreasing the difference between where the car is facing and the target. If we normalize the angle, it will always be between -pi and pi. 

![image](https://github.com/user-attachments/assets/83e37730-91f6-4acd-9789-355a5a4d3054)


---------------------------------------------

![image](https://github.com/user-attachments/assets/dbb5049b-872a-4031-b0f3-853a697f8c41)

The way the code is implemented, the vacuum gets stuck as it tries to reach a cell that can not be reached in a straight line. The robot has to navigate avoiding the walls. Here is a picture of what would have happened if there were no physical walls:

![image](https://github.com/user-attachments/assets/7a3db6a5-b939-4061-9d0e-0649a762771a)

To solve this, we are using a **checkpoint recovery system**.

### **Checkpoint recovery system**

If we want to get to a cell that can not be reached by following a straight line, we will be following some already set checkpoints.
We are giving each one a letter(eg. 'C' = [14,23]) so that the we can use the Euclidean distance to know which checkpoint is the closest to the current location, and which one is the closest to the cell we want to travel to. 
Then we set the connections between these nodes (eg. A->B,A->F,F->A) and we will be using a BFS search to obtain the checkpoint path that the robot will be following.

We are also using a BFS algorithm to search for the closest 'free' cell to our current location.


![image](https://github.com/user-attachments/assets/d044fad4-56da-4d4b-8340-0dae8410a386)![20241006_145759](https://github.com/user-attachments/assets/0c3e3a04-9c8c-4b3c-8c4c-2bf520e8be01)

---------------------------------------------------------------------------- 
# Media

The final result is this one: 

![imagen](https://github.com/user-attachments/assets/b7e4e046-2fc5-455b-9524-6c3b784664b2)


https://github.com/user-attachments/assets/c2ec0ec5-1c3f-4fbb-89de-5d76f7b43e23


# Issues

Sometimes in this new version of Unibotics, at the beginning, it might not do the affine transformation properly. I just reload the code to make it work.
