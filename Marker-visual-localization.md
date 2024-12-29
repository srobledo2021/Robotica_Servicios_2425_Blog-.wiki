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
- The RTWorldToRobot matrix represents the relation between the actual map and the robot location
- The RT_WorldToMarker matrix 
- The RT_MarkerToCamera matrix can be made up by using the 'solvepnp()' function and so, we obtain the rotation vector and translation vector. Then 'rodrigues()' fucntion is used to convert the rotation vector to a 3x3 matrix. 
It is done like this:  
```
cv2.solvePnP(
        TAG_CORNERS_3D, corners_2D, CAMERA_MATRIX, DIST_COEFFS, flags=cv2.SOLVEPNP_IPPE_SQUARE
    )
```
Where:
    - TAG_CORNERS_3D represent the marker coorners in its own coordinate system.

    - [SOLVEPNP_IPPE_SQUARE](https://docs.opencv.org/4.x/d5/d1f/calib3d_solvePnP.html) Method is based on the paper of Toby Collins and Adrien Bartoli. "Infinitesimal Plane-Based Pose Estimation". This method is suitable for marker pose estimation. It requires 4 coplanar object points defined in the following order:
point 0: [-squareLength / 2, squareLength / 2, 0]
point 1: [ squareLength / 2, squareLength / 2, 0]
point 2: [ squareLength / 2, -squareLength / 2, 0]
point 3: [-squareLength / 2, -squareLength / 2, 0]

- The RT_CameraToRobot matrix can be obtained from the sdf files included in the wiki [link](https://github.com/JdeRobot/RoboticsInfrastructure/blob/humble-devel/CustomRobots/turtlebot3/models/turtlebot3_waffle/model.sdf). It represents the relation between the 'camera_link' and the 'base_link' of the robot. It is this one: 
```
RT_CameraToRobot = np.array([
            [1, 0, 0, 0.069],
            [0, 1, 0, -0.047],
            [0, 0, 1, 0.107],
            [0, 0, 0, 1]
        ])
```
![image](https://github.com/user-attachments/assets/3ba8cb20-6a46-458b-bd6a-7374397bf79a)

---------------------------------------------------------------------------- 
# Media

The final result is this one: 

