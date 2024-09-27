# Welcome to the Localized Vacuum Cleaner blog!

##  [**Introduction. What is this practice about?**](#Introduction)

## [**Resolution**](#Resolution)

## [**Difficulties**]()

##  [**Media**]()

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

In my case, I will be using the function 'get_robot_position()' to get these last 3 numbers at once.

- GUI.showNumpy(mat) - Displays the matrix sent. Accepts an uint8 numpy matrix, values ranging from 0 to 127 for grayscale and values 128 to 134 for predetermined colors.

- GUI.getMap(url) - Returns a numpy array with the image data in a 3 dimensional array (R, G, B, A). The URL of the Vacuum Cleaner Loc map is ‘/RoboticsAcademy/exercises/static/exercises/vacuum_cleaner_loc_newmanager/resources/mapgrannyannie.png


# Step by step

First of all, we need the relation between the real robot position and the pixel it is located in. To do this, we move the robot to the upper left corner

![image](https://github.com/user-attachments/assets/f5747890-41be-46fe-ad3f-a58ebb332400)

We can get the real position by using: get_robot_position(). Now we need to guess in which pixel the robot actually is. To do so, we will be first loading the map:

```python3
map_url = '/RoboticsAcademy/exercises/static/exercises/vacuum_cleaner_loc_newmanager/resources/images/mapgrannyannie.png'
map_data = GUI.getMap(map_url)
```
Then we will be using this matrix to search through it until we are able to know the uooer left pixel coordinates.


![image](https://github.com/user-attachments/assets/fa247ac3-8433-4fec-97d5-d0cc85dacfb6)

By using a loop we can guess that pixel: 

```python3
for i in range(rows):
         for j in range(cols):
             current_value = matrix[i, j]
            
             # Compare values
             if current_value != previous_value:
                 return 
```

After this is done, we have guessed that the real coordinates x = 5.101 and y = -3.283 could refer to the pixel: (68,48). Besides, it is important to calculate the size of the robot in pixels