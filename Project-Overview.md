
# Project Brief
This project is to develop a pair of sensors (both thingy:52) which can detect and classify the physical activity of a person.
The aim is to be able to distinguish between each of the activities e.g. running vs walking vs sitting vs standing etc. 
This will be viewable on a web dashboard (TagoIO) which will show which activity is currently being done, as well as show the category of movement over time.

It will achieve classification using a ML method, namely K-Nearest Neighbours, which will require collection of training data before final demo.

This sensor will be strapped to the wearers body/arm/leg and training data will be collected.

Then after a period of time testing will start. During this time the tester will do a series of exercise and the dashboard will update in real time to classify the activity of the person. 

# Key Performance Indicators

1.) Training Data:
A large amount of training data (10,000 samples) should be collected for a successful project.

2.) Classification Time:
The Classifier should get a good estimate within 5 seconds.

3.) Repeatability:
The classification should be easily repeatable, and person independent. 
I.e training on one person should allow classification for another.

4.) Accuracy
The prediction should be correct >80% of the time

5.) Dashboard:
The dashboard should update in as close to real time as possible. 

# Still to fill out...
# System Overview 
(Hardware Architecture - block diagram of system)


![Untitled Diagram drawio(1)](https://github.com/ethanvdv/Volsung-Obsidian/assets/70505118/d50d500e-084a-4ff4-8616-14804d0ea35f)

(Top-level flow chart of software implementation (mote))

![Software_FlowChart_Mote](https://github.com/ethanvdv/Volsung-Obsidian/blob/main/CSSE4011_Top_Level_Software_Flowchart.png)

(Top-level flow chart of software implementation (PC))

![Software_FlowChart_PC](https://github.com/ethanvdv/Volsung-Obsidian/blob/main/CSSE4011_Top_Level_Software_Flowchart_PC.png)

# Sensor Integration
Accelerometer and gyroscope sensors are used. The accelerometer will detect the movement on the remote device (Thingy) and the gyroscope sensor will detect the angular velocity on the remote device. Both sensors will produce their x, y, z output and these outputs are transmitted over to the base node using BLE signals. By using an accelerometer and a gyroscope, the complete position of the user strapped with the remote device will be known. And by using these positional data, the base node can predict the current action of the user. I.e., acceleration in x, and z without significant changes in y (height) means running/walking, while change in y (height) without changes in x or z would be sitting.  


# Algorithms scheme
The Machine Learning algorithm selected is k-Nearest Neighbours. This will be used for the classification of the movements. 

KNN searches an existing dataset for the nearest k data points to the point we want to classify. This is perfect for our usage as data for each activity should be clustered together.