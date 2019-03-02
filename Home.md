# Lab 6 - Simple Robot Sensing and Movement

## By: Greta Phillips, Alyssa Kelly 

### Summary
The objective of this lab was to become familiar with the procedures involved in using the line sensors on the SensorTag robot, as well as controlling the movement of the robot. Part one of the lab involved reading the line following sensor output using the Arduino, comparing those results to the results obtained by measuring the output voltage with a multi-meter, and eventually using the Arduino voltage output readings to detect the difference between the tile floor and black tape. Part two of the lab involved writing code in Arduino to control the movement of the robot to transverse several specified courses. In order to move the robot using Arduino code, the HIGH/LOW state controllers of each input digital pin, as well as the PWM setting of the analog input pins must be known and altered. This information was given in two charts located in the lab manual, specifying the function of each pin of the H-bridge as well as how to set pins in combination to perform certain actions.
 
### Materials
* SensorTag robot built during Lab 2
* Computer with functioning Aruduino program
* Arduino Pro Mini board
* Black Tape

### Assembly Procedures

#### Part 1:
Powered on SensorTag robot assembled during Lab 2. No additional assembly needed.

#### Part 2:
No additional assembly needed from Part 1.

### Test Equipment
* Fluke Digital Multi-meter
* Arduino software
* Timer

### Test Procedure

#### Part 1 II: 
With the robot sitting on the black lab bench surface exposed to ambient light, the voltage signal produced by the left and right side light sensors was measured using a digital multi-meter. This process was repeated for both the left and right side sensors when a flashlight was shown over the light sensor (full light exposure) as well as with the light sensors covered (no light exposure).

#### Part 1 III: 
With the robot on the ground, the multi meter was used to record the voltage signal produced by the line sensors over the white floor tiles as well as the black electrical tape. Only ambient lighting was considered, full light exposure and no light exposure were not considered in this portion of the lab.

#### Part 1 IV:
A program was created in Arduino that would read the left and right line following sensors and display both sensor values in the serial monitor in two separate columns.

#### Part 1 V:
The Arduino program created in Part 1 IV was modified to displace an "X" before the sensor value if the sensor is on top of the tape and an "O" if the sensor is not on top of the tape (i.e on top of the white tile).

#### Part 2 VI:
An Arduino code was written to control both of the robot motors in order to move the robot forward at a slow, medium, and fast speed. This was done by altering the output value of the PWM pins, thereby varying the duty cycle and ultimately the output speed of the robot motors.

#### Part 2 VII: 
Utilizing the code written in Part 2 VI, the time it took for the robot to travel forward ten floor tiles at each speed was measured and recorded.

#### Part 2 VIII: 
An Arduino code was written to allow the robot to turn left, right, and in reverse by altering the state of the digital input pins, (i.e varying the state of some pins from HIGH to LOW and vice versa to alter the direction of motor turning). These functionalities were was demonstrated by writing a code to move the robot in a square.

#### Part 2 X: 
An Arduino code was written to make the robot travel 10 feet, and then reverse back 10 feet. This was done by varying the digital input pins that control the direction of the motors. 

#### Part 2 XII:
An Arduino code was written to make the robot drive straight for 5 feet, and stop when it drives over some black tape. This was accomplished by combining the light sensor values for both tile and black tape measured in Part 1 as well as the robot speeds from Part 2, and combining both into one functional code.

### Test Results
#### Part 1 II and III:
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Light%20Sensor%20Values.png)

#### Part 1 IV:
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%201a.png)

#### Part 1 V:
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%201b(1).png)
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%201b(2).png)

#### Part 2 VI:
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202a.png)

#### Part 2 VII:
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Robot%20Times.png)

#### Part 2 VIII:
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202c(1).png)
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202c(2).png)

#### Part 2 X:
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202e(1).png)
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202e(2).png)

#### Part 2 XII:
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202f(1).png)
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202f(2).png)


### Discussion

