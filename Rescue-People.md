# Welcome to the Rescue People blog!


----------------------------------------------

# **Introduction**

The objective of this practice is to implement the logic that allows a quadrotor to recognize the faces of lost people and save their locations in order to perform a subsequent rescue maneuver.

![image](https://github.com/user-attachments/assets/1ce09c47-0ab5-4a75-ab24-cfb959436563)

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


### **Conversion**


### **Cell map**

### **BSA algorithm**



### **Navigation**



---------------------------------------------------------------------------- 
# Media

The final result is this one: 




# Issues

Sometimes in this new version of Unibotics, at the beginning, it might not do the affine transformation properly. I just reload the code to make it work.
