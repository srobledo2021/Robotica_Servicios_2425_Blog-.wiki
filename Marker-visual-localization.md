# Welcome to the Marker visual localization blog!


----------------------------------------------

# **Introduction**

The goal of this exercise is to estimate the position and orientation (pose) of a robot in a 2D space by detecting and analyzing visual markers, specifically AprilTags. This process involves using computer vision to identify the tags in the robot’s environment and mathematical methods to derive its relative pose with respect to the detected tags.

The green robot represents the real position. The blue robot represents the position from the odometry (with noise). The red robot represents the user estimated position.

![image](https://github.com/user-attachments/assets/d9f1f472-0216-44c0-bb1c-2915fb6dda09)

----------------------------------------------

# **Resolution**

First of all we need to get to know the robot API: 
- from HAL import HAL - to import the HAL library class. This class contains the functions that receives information from the webcam.
- from GUI import GUI - to import the GUI (Graphical User Interface) library class. This class contains the functions used to view the debugging information, like image widgets.
- HAL.getImage() - to get the image
- GUI.showImage() - allows you to view a debug image or with relevant information
- GUI.showEstimatedPose((x, y, yaw)) - allows you to view your estimate pose in the map
- HAL.setV() - to set the linear speed
- HAL.setW() - to set the angular velocity

- HAL.getOdom().x - to get the approximated X coordinate of the robot (with noise)
- HAL.getOdom().y - to get the approximated XY coordinate of the robot (with noise)
- HAL.getOdom().yaw - to get the approximated orientation position of the robot (with noise)
----------------------------------------------

# Step by step

## Visual Markers: AprilTags

## Robot Localization

To localize the robot in the map, this equation must be solved: 

`
RTWorldToRobot = RT_WorldToMarker * RT_MarkerToCamera * RT_CameraToRobot
`

---------------------------------------------------------------------------- 
# Media

The final result is this one: 

