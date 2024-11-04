# Welcome to the Autoparking blog!


----------------------------------------------

# **Introduction**

The goal of this practice is to implement the logic of a navigation algorithm for an automated vehicle. The vehicle must find a parking space and park properly.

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
There is a very similar way to to this which is:

## Singular Value Decomposition (SVD) 
In this exercise, Singular Value Decomposition (SVD) is used to help keep the car aligned with a set of distances measured by its right-side sensor. The SVD can find the direction of these points,the line or direction of the wall or obstacles on the car's right side. The car then uses this information to adjust its angle to maintain a constant distance.

First of all, we set the indices as y-coordinates and the distances as y-coordinates
Then we define a point matrix that combines those x points and y points, suitable for applying SVD. Each row in points represents a single point in the right-side profile of detected objects.


From this structured matrix of points, SVD can analyze the relationship of distances on the right side, providing the principal direction for aligning the vehicle. To find the principal direction we calculate the mean of each column, centering the points around the origin by subtracting this mean. The we apply SVD to decompose the centered points matrix.

The resulting vh matrix (V transposed) contains the principal directions of the point cloud in descending order of significance.
The first row of vh, vh[0], represents the primary direction vector. This vector indicates the predominant orientation of objects on the right side, which the vehicle can use to stay aligned.

By aligning the vehicle with this principal direction, the system maintains a steady path parallel to the objects on the right side.


# How to find an empty space?

Two methods have been tried here and we will explain them, but we will only be using one in the end.

## **Confidence Variable( The one used in this exercise)**

We will be using two confirmation steps and once they both succeed, we will be able to park afterwards.
For this method we will have two counters, one first counter from the front laser, that will measure all distances from 0º to 60º. Every laser beam measurement that finds and empty space in the front right of the car, will add the counter up 1. Once we have this first confirmation, same thing will be done when the empty space is located on the right side of our car, but this time measures will be taken with the right laser. Once we have both confirmations, we will be sure there is a suitable place to park.


https://github.com/user-attachments/assets/716e9527-c627-47f1-afeb-0a90e20cf07e



## Kalman filter
In this exercise, the Kalman Gain is a factor that determines how much weight the new measurement (from the sensor) should have in updating the car’s current estimate of its position or distance from the wall.


https://github.com/user-attachments/assets/0a1776ca-7d24-4ef7-bfe6-579496d9b2bf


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

Full demo:
[Youtube Link](https://youtu.be/rsV4oHcTaHU) or speed up video:

https://github.com/user-attachments/assets/95da8b9f-7620-4898-a009-d7da34b7ab22

Parking manoeuvre:
![image](https://github.com/user-attachments/assets/5f4b4bda-e6de-4cbc-8f02-475c591e579c)

https://github.com/user-attachments/assets/6786a5e0-9ba8-40c5-9e9e-f922dff13f9b

