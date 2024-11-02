# Welcome to the Autoparking blog!


----------------------------------------------

# **Introduction**

The objective of this practice is to implement the logic of a navigation algorithm for an automated vehicle. The vehicle must find a parking space and park properly.

![image](https://github.com/user-attachments/assets/a3b499a2-b3a1-4bd1-9ac6-f694415aeebe)


----------------------------------------------

# **API**

- import HAL - to import the HAL(Hardware Abstraction Layer) library class. This class contains the functions that sends and receives information to and from the Hardware(Gazebo).
- import GUI - to import the GUI(Graphical User Interface) library class. This class contains the functions used to view the debugging information, like image widgets.
- HAL.getPose3d() - to get all the position information
- HAL.getPose3d().x - to get the position of the robot (x coordinate)
- HAL.getPose3d().y - to get the position of the robot (y coordinate)
- HAL.getPose3d().yaw - to get the orientation of the robot with regarding the map
- HAL.getFrontLaserData() - to obtain the front laser sensor data It is composed of 180 pairs of values: (0-180º distance in millimeters)
- HAL.getRightLaserData() - to obtain the right laser sensor data It is composed of 180 pairs of values: (0-180º distance in millimeters)
- HAL.getBackLaserData() - to obtain the back laser sensor data It is composed of 180 pairs of values: (0-180º distance in millimeters)
- HAL.setV() - to set the linear speed
- HAL.setW() - to set the angular velocity

- HAL.getFrontLaserData(), HAL.getRightLaserData() and HAL.getBackLaserData() returns an instance of a Class with the following attributes:

- minAngle - Start angle of the scan [rad]
- maxAngle - End angle of the scan [rad]
- minRange - minimum range value [m]
- maxRange - maximum range value [m]
- values - A list of 180 measurements [m] (Note: values < minRange or > maxRange should be discarded)
----------------------------------------------

# Step by step

# How to move forward without bumping into a car.

Several methods have been tried here and we will explain them, but we will only be using one in the end.

## Find straight lines in cars:

From all right laser distances, we will find a line that contains all those points, after that we can correct our angular speed depending on the angle the line is tilted. To do that we need to solve the equations:
```
    x_points = np.arange(len(right_distances))
    y_points = np.array(right_distances)

    # Linear regression on points and get slope
    coefficients = np.polyfit(x_points, y_points, 1)
    slope = coefficients[0]

```

# How to find an empty space

Two methods have been tried here and we will explain them, but we will only be using one in the end.



## Parking manoeuvre in 3 scenarios:

## First scenario: empty space between two cars

Once the car is placed in a position that will allow it to manoeuvre and park properly, it will start moving by following this patter:

### The autonomized vehicle is placed next to a car, leaving the parking lot behind that car.
![image](https://github.com/user-attachments/assets/c5ae8957-07e1-4f56-b762-dddb6da464b3)

### The autonomized vehicle will move back until the right sensor detects that the depth at aproximately 25º is much higher than before(there is the free space to park)

![image](https://github.com/user-attachments/assets/d659114a-2127-4f13-ac28-8baca3ea849c)

### The autonomized vehicle will correct its position and reorientate looking forward when the back laser detects 45º is much higher than before(there is the free space to park)

![image](https://github.com/user-attachments/assets/89163fff-b9cb-486a-8daa-1bd4ee71075c)

### The autonomized vehicle will turn to align the car row once the front laser finds the front car at about its 100º, and after that it will move forward or backward to leave empty space between cars.
![image](https://github.com/user-attachments/assets/9815853d-b981-450a-831b-a6399acc7cd6)


## Second scenario: huge empty space behind one car

## Third scenario: huge empty space in front of a car

# Media:
![image](https://github.com/user-attachments/assets/5f4b4bda-e6de-4cbc-8f02-475c591e579c)

https://github.com/user-attachments/assets/6786a5e0-9ba8-40c5-9e9e-f922dff13f9b

