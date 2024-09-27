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