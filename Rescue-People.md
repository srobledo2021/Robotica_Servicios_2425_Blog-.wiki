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

This exercise can be splitted into two steps. The first one is the drone movement, as we need to reach the area where the survivors are and as soon as the drone runs out of battery, return back to our home base (which is the boat). The second one is the face recognition and the coordinates message.

### **Movement**

We need to reach this coordinates: 40º16’47.23” N, 3º49’01.78” W. As we are told that survivors are known to be close to that point. However, we are given a [webpage](http://rcn.montana.edu/Resources/Converter.aspx) that converts those UTM coordinates, to decimal coordinates (latitude and longitude).

Now that we know where the survivors are, we need to get there.

First step is taking off the drone with the *HAL.takeoff(height)* function. Then from all the control methods that we are able to use, we will be using the position control: set_cmd_pos(x,y,z,angle).

Once we reach the objetive point, we will start a 'squared spiral' to have a look arount that spot and find the survivors. We will be adding more side lenght to each iteration, so that squares are bigger on each iteration.

**Time** library is being used to control times when moving around and also for the battery level. We are simulating that the battery will last for about 9 minutes. This is why we have a global time counter, and as soon as we reach 7 minutes, the drone will return back to the base, and land on the green square.


### **Face Recognition**

For this section, we are using Haar Cascades from opencv. More information about this method implementation can be found [here](https://docs.opencv.org/4.5.0/db/d28/tutorial_cascade_classifier.html).

We are loading Haar Cascade models  like this:

```python3
face_cascade = cv2.CascadeClassifier(cv2.data.haarcascades + 'haarcascade_frontalface_default.xml')
```

Then we can keep the faces and get the drone coordinates in the moment of recognition.(Drone is flying above).


However, Haar Cascades method can only recognise faces when the image is not tilted, that is why as we are getting images from the ventral camera, we are constantly rotating them. (Rotation is being done with opencv too).


We are using UTM library to change latitude and altitude coordinates to UTM. Then we can print survivor´s coordinates in utm stile

---------------------------------------------------------------------------- 

# Media

Here is a quick demo: 

https://github.com/user-attachments/assets/0d20b05a-f09e-48a9-b57e-ac69ba710a6e

However, the full working video is here:

[Youtube Link](https://youtu.be/FJycOKVjhXc)
