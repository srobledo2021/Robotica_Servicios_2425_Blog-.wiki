# Welcome to the Rescue People blog!


----------------------------------------------

# **Introduction**

The objective of this practice is to implement the logic that allows a quadrotor to recognize the faces of lost people and save their locations in order to perform a subsequent rescue maneuver.

![image](https://github.com/user-attachments/assets/1ce09c47-0ab5-4a75-ab24-cfb959436563)

----------------------------------------------

# **API**

### Sensors and drone state

- HAL.get_position() - Returns the actual position of the drone as a numpy array [x, y, z], in m.
- HAL.get_velocity() - Returns the actual velocities of the drone as a numpy array [vx, vy, vz], in m/s
- HAL.get_yaw_rate() - Returns the actual yaw rate of the drone, in rad/s.
- HAL.get_orientation() - Returns the actual roll, pitch and yaw of the drone as a numpy array [roll, pitch, yaw], in rad.
- HAL.get_roll() - Returns the roll angle of the drone, in rad
- HAL.get_pitch() - Returns the pitch angle of the drone, in rad.
- HAL.get_yaw() - Returns the yaw angle of the drone, in rad.
- HAL.get_landed_state() - Returns 1 if the drone is on the ground (landed), 2 if the drone is in the air and 4 if the drone is landing. 0 could be also  returned if the drone landed state is unknown.

### Actuators and drone control

The three following drone control functions are non-blocking, i.e. each time you send a new command to the aircraft it immediately discards the previous control command.

### 1. Position control
- HAL.set_cmd_pos(x, y, z, az) - Commands the position (x,y,z) of the drone, in m and the yaw angle (az) (in rad) taking as reference the first takeoff point (map frame)

### 2. Velocity control
- HAL.set_cmd_vel(vx, vy, vz, az) - Commands the linear velocity of the drone in the x, y and z directions (in m/s) and the yaw rate (az) (rad/s) in its body fixed frame

### 3. Mixed control

- HAL.set_cmd_mix(vx, vy, z, az) - Commands the linear velocity of the drone in the x, y directions (in m/s), the height (z) related to the takeoff point and the yaw rate (az) (in rad/s)

### Drone takeoff and land

Besides using the buttons at the drone teleoperator GUI, taking off and landing can also be controlled from the following commands in your code:

- HAL.takeoff(height) - Takeoff at the current location, to the given height (in m)
- HAL.land() - Land at the current location.

## Drone cameras
- HAL.get_frontal_image() - Returns the latest image from the frontal camera as a OpenCV cv2_image
- HAL.get_ventral_image() - Returns the latest image from the ventral camera as a OpenCV cv2_image

## GUI
- GUI.showImage(cv2_image) - Shows a image of the camera in the GUI
- GUI.showLeftImage(cv2_image) - Shows another image of the camera in the GUI

----------------------------------------------

# Step by step

First of all, we need the relation between the real robot position and the pixel it is located in. To do this, we move the robot to the upper left corner


### **Movement**


### **Face Recognition**


---------------------------------------------------------------------------- 
# Media

Here is a quick demo: 

https://github.com/user-attachments/assets/9c3568b8-ffc4-484c-9132-99ecedc1620c

However, the full working video is here:

[Youtube Link](https://youtu.be/JUbGTkL1nJE)
