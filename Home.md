# Lab 7 - Sensors and Feedback Control

## By: Greta Phillips and Alyssa Kelly

### Summary

The goal of this lab was to become familiar with the concept of line following. Utilizing data gathered in Lab 6 about threshold values for the Redbot's light sensor voltages for both light and dark surfaces, as well as data gathered about motor control commands, the lab objective was to have the robot follow a marked black line path on the floor using only light sensor readings. To do so, a program was written to make the robot follow the line, detect the end of the line, turn around, and return to the starting location. 
 
### Materials
* SensorTag Redbot built during Lab 2
* Arduino program
* Arduino Pro Mini Board
* Black Tape

### Assembly Procedures

Assembly consisted of powering on the SensorTag Redbot built during Lab 2. No other assembly procedures necessary. 

### Test Equipment

* Arduino Software

### Test Procedure

![](https://github.com/apke227/BAE-305-Lab-7/blob/master/Lab%207%20Picture%201.png)

![](https://github.com/apke227/BAE-305-Lab-7/blob/master/Lab%207%20Picture%202.png)

![](https://github.com/apke227/BAE-305-Lab-7/blob/master/Lab%207%20Picture%203.png)

![](https://github.com/apke227/BAE-305-Lab-7/blob/master/Lab%207%20Picture%204.png)


The above code was created to allow the Redbot to follow the line, detect the end of the line, turn around, and follow the same path pack to it's starting point. At the beginning of the program, each of the motor and sensor pins are defined to be easily referenced. 

The set up loop consisted only of the serial begin command.

The running loop began with defining the threshold values for both the left and right line follower. The threshold used was the minimum possible voltage output of the line sensors for which they detected being on the tile and not on the tape. These thresholds were taken in Lab 6. After establishing the thresholds for each sensor, the real time sensor value for both the left and right line followers were detected by Arduino and converted into voltage readings to be compared to the threshold values. These values are printed into the serial monitor for easier debugging. 

The first if loop begins in order to determine whether or not both line sensor values fall below their respective threshold values. If this is the case, then both the left and right motor are set to move forward. 

The next consecutive else if loop is defined for the case that the left line follower voltage value reads above the threshold while the right value still reads below the threshold. If this is the case, this means that the left line follower is over the black tape but the right still remains over the tile. The response to this reading is turning the right motor state to 0 (off) while maintaining the left motor state to allow the robot to follow the turn of the tape. 

The next consecutive else if loop is defined for the exact opposite case as stated directly above. It is defined for the right line follower voltage reading above the threshold while the left line follower voltage still reads below the threshold. If this is the case, the right line follower is over the tape and the left line follower is over the tile. The response to this reading is turning the left motor state to 0 (off) while maintaining the right motor to follow the turn of the tape. 

The final else if loop is defined for the case that both the left and right line follower voltages read above their respective threshold values. This means that both of the line followers are sitting on the black tape, which indicates that the Redbot has reached the end of it's path and needs to turn around. After sensing that both line follower values are above the threshold, the Redbot stops for 1 second and then turns around before continuing forward. The turning was done by altering the states of the pins controlling both of the motor directions to get the wheels to change directions. The turn type completed by these controls on this specific Redbot is a "Zero Degree Turn" where the robot turns 180 degrees and maintains its same lateral position.


### Test Results

The result of uploading the previously defined code to the Redbot and executing it was the robot successfully following the black tape through four iterations. 
_Click on the picture to watch it work!_
[![](http://img.youtube.com/vi/yWhZcdihp4M/0.jpg)](http://www.youtube.com/watch?v=yWhZcdihp4M "Robot Line Follower")

### Discussion

Overall, the program successfully fulfilled the objective of the lab. The problem solving method implemented in this lab was to use both line sensor readings simultaneously, rather than only using one sensor, to determine the position of the Redbot and take appropriate action based on that position. 

Some difficulties encountered during the performance of this lab were threshold readings,  maintaining a constant voltage output from the batteries, as well as getting the Redbot to turn. Because the life of the batteries drained with each run of the Redbot, it was difficult to determine a constant value for threshold readings as they varied with battery life. Because the above code did not set motor speed as a function of voltage readings from the sensor, and was simply a predetermined constant value, this made the time based turning command difficult to execute towards the end of the battery life.  

