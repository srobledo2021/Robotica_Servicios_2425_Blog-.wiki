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

## FSM(Finite State Machine)

We will be using a really simple FSM with 2 states(as there is no bumper):

- Spin right
- Spin left

They will be used just to test that the guessed location is the correct one.


## Visual Markers: AprilTags

A deeper explanation is done in the actual practise [wiki](https://jderobot.github.io/RoboticsAcademy/exercises/ComputerVision/marker_visual_loc). However, here is a quick explanation:

- First of all, we need to convert the image from the camera into a grayscale one.

- Then we set up the camera configuration matrix, with its focal_length and center. We won´t have distorsion coefficients.

- Using pyapriltags library, tags will be found in the image and 'detector.detect(gray)' will provide the tags. This tags provided will have information such as the corners and the id: 'tag.corners', 'tag.tag_id'.

- When more than 2 tags are found, we will be using only the nearest one, that will provide a higher 'weight', by saying this, it is meant that clearer and more precise information will be provided. More information about this can be found in this [paper](https://gsyc.urjc.es/jmplaza/papers/jornadasautomatica2016-pnp.pdf). 

- Now that we have detected the tags with their ids and corners, it is time to use this information in several methods to find the robot current location. 

## Robot Localization

To localize the robot in the map, this equation must be solved: 

`
RTWorldToRobot = RT_WorldToMarker * RT_MarkerToCamera * RT_CameraToRobot
`
- The RT_WorldToMarker matrix can be made mixing a rotation and a translation:
```
RT_WorldToMarker = np.array([
            [np.cos(tag_yaw), -np.sin(tag_yaw), 0, tag_x],
            [np.sin(tag_yaw),  np.cos(tag_yaw), 0, tag_y],
            [0,                              0, 1, tag_z],
            [0,                              0, 0, 1]
        ])

```
Third column represents the tag location X and Y ( given in the yaml file). Tag Z is known from the documentation: 0.8m.

- The RT_MarkerToCamera matrix can be made up by using the 'solvepnp()' function and so, we obtain the rotation vector and translation vector. Then 'rodrigues()' function is used to convert the rotation vector to a 3x3 matrix. 
It is done like this:  
```
cv2.solvePnP(
        TAG_CORNERS_3D, corners_2D, CAMERA_MATRIX, DIST_COEFFS, flags=cv2.SOLVEPNP_IPPE_SQUARE
    )
```
Where:

- TAG_CORNERS_3D represent the marker corners in its own coordinate system.

- corners_2D represent the detected 2D image positions of the tag corners.

- CAMERA_MATRIX,DIST_COEFFS: Define the camera's intrinsic parameters and distortion correction.

- [SOLVEPNP_IPPE_SQUARE](https://docs.opencv.org/4.x/d5/d1f/calib3d_solvePnP.html) Method is based on the paper of Toby Collins and Adrien Bartoli. "Infinitesimal Plane-Based Pose Estimation". This method is suitable for marker pose estimation. It requires 4 coplanar object points defined in the following order:

   point 0: [-squareLength / 2, squareLength / 2, 0]

   point 1: [ squareLength / 2, squareLength / 2, 0]

   point 2: [ squareLength / 2, -squareLength / 2, 0]

   point 3: [-squareLength / 2, -squareLength / 2, 0]

It is really important to know that this matrix has to be multiplied to a RT_AdjustToGazebo matrix, before the final equation. This is due to the fact that OpenCV uses the following coordinate system relative to the camera:
X points to the right,
Y points downward,
Z points forward.
In contrast, Gazebo employs a different coordinate system:
X points east,
Y points north,
Z points upward.
To align OpenCV's coordinate system with Gazebo's, two rotations are required:
A -90° rotation around the X-axis,
Followed by a -90° rotation around the Z-axis.

Knowing this, we can calculate the 'final' RT_MarkerToCamera matrix:
```
RT_MarkerToCamera = np.dot(RT_AdjustToGazebo , RT_MarkerToCamera)

```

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

- The RTWorldToRobot matrix represents the relation between the actual map and the robot location. Robot coordinates will actually be obtained from this matrix, taking into account that this matrix summarizes the location and rotation. Robot X and Y can be obtained from the third column(translation part of the matrix). For the yaw, first thing needed is the pitch:
```
pitch = atan2(-R[2, 0], sqrt(R[0, 0] * R[0, 0] + R[1, 0] * R[1, 0]))
```
   R[2, 0] forward direction

   sqrt{R[0, 0]^2 + R[1, 0]^2}  forward direction in the XY plane.

   atan2: calculates the angle while considering the quadrant of the input.

Once pitch is known, the yaw angle can be extracted as:
```
yaw = np.arctan2(rotation_matrix[1, 0] / np.cos(pitch), rotation_matrix[0, 0] / np.cos(pitch)) +  np.pi / 2

```
Adding 90º is being made for the coordinate system's alignment between the camera's and the world’s frame.

---------------------------------------------------------------------------- 
# Media

In this video it is shown how the robot detects both tags but takes the one with more 'weight' as reference:

https://github.com/user-attachments/assets/6d421dd5-fb67-4ed8-9b53-2c53239f23e8

Here's a video of the robot going through a phase with no reference tags and using the odometry instead:


https://github.com/user-attachments/assets/84d55f80-2d9f-4be4-985c-3980e9a1edc0

---------------------------------------------------------------------------- 
# Issues

Due to the huge delay in Gazebo while using Unibotics, some features like the states, could not be tested properly.