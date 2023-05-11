
# Project Brief
This project is to develop a sensor (thingy:52) which can detect and classify the physical activity of a person.
The aim is to be able to distinguish between each of the activities e.g. running vs walking vs sitting vs push ups etc. 
This will be viewable on a web dashboard (Tagoio) which will show which activity is currently being done, as well as show the category of movement over time.
It will achieve classification using a ML method, namely K-Nearest Neighbours, which will require collection of training data before final demo.

This sensor will be strapped to the wearers body/arm/leg and training data will be collected.

Then after a period of time testing will start. When testing, 
# Key Performance Indicators

1.) Training Data:
A large amount of training data (x,000 samples) should be collected for a successful project.

2.) Classification Time:
The Classifier should get a good estimate within x time/amount of samples.

3.) Repeatability:
The classification should be easily repeatable, and person independent. 
I.e training on one person should allow classification for another.
....

4.) Accuracy
The prediction should be correct >80% of the time

5.) Scalability:
The set up of the project should allow for more sensors to be easily added or removed.
i.e If initially training with one sensor on someone's wrist, adding another sensor on someone's leg should improve the classification


# Still to fill out...
# System Overview 
(Hardware Architecture - block diagram of system, Top-level flow
chart of software implementation (mote and PC).


![Untitled Diagram drawio(1)](https://github.com/ethanvdv/Volsung-Obsidian/assets/70505118/d50d500e-084a-4ff4-8616-14804d0ea35f)


# Sensor Integration
Accelerometer and gyroscope sensors are used. The accelerometer will detect the movement on the remote device (Thingy) and the gyroscope sensor will detect the angular velocity on the remote device. Both sensors will produce their x, y, z output and these outputs are transmitted over to the base node using BLE signals. By using an accelerometer and a gyroscope, the complete position of the user strapped with the remote device will be known. And by using these positional data, the base node can predict the current action of the user. I.e., acceleration in x, and z without significant changes in y (height) means running/walking, while change in y (height) without changes in x or z would be sitting.  



# Wireless Network Communication or IoT protocols/Web dashboards
The connection between the Mobile nodes and the base node will be done using BLE. Both mobile nodes will advertise their accelerometer and gyroscope data, and then the base node will filter for these devices and collect the data. This will then be processed using python and uploaded using MQTT to a TagoIO dashboard.

## Packet Structure
<html><body>
<!--StartFragment-->

1 | 2 | 3 | 4 | 5 | 6 | 7
-- | -- | -- | -- | -- | -- | --
Thingy:52 Node ID | X_accel | Y_accel | Z_accel | X_gyro | Y_gyro | Z_gyro

<!--EndFragment-->
</body>
</html>
  
# Algorithms schemes used - e.g. Machine learning approaches