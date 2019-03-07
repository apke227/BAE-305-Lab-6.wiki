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

In the above figure, line follower sensor voltage values from Part 1 II and III are shown. Voltage values decreased as less light was absorbed. Therefore, the lowest voltage values across the line following sensor occurred when the sensor was completely covered (no light allowed to pass through) and when the robot sat on the tile (less light absorbed than on the black tape or counter top).

#### Part 1 IV:

![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%201a.png)

The constructed Arduino program set pins A4 and A5, the pins of the line following sensor, constant integer inputs. The program then read both of these constant inputs and converted their sensor values to voltages. It then printed both sensor values in columns side by side, including units. 

#### Part 1 V:

![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%201b(1).png)
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%201b(2).png)

The constructed program is a modification of the code previously constructed in Part 1 IV. This code adds the condition that an "X" is output before the sensor value if it is over the black tape and outputs an "O" before the voltage value if it is not over the tape. This was done by adding a floating threshold value to compare the line following sensor values to. By adding an if-else loop, this allowed sensor values read by the line sensors to be compared to the minimum threshold value. If read values were greater than the minimum threshold, then the robot was detected to be on the tape and would output an "X" before the voltage reading. Otherwise, the robot was detected to be on the tile and output an "O" before the voltage value.

#### Part 2 VI:

![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202a.png)

The above code controls both robot motors to move the robot forwards. By defining all input pins as constant integers before the set up loop, it allows for less iteration inside the setup and loop sections and therefore a faster running code. The STBY pin was initialized to 'HIGH" in order for motors to drive. Per the chart in the lab manual dictating the states of pins for certain motor controls, both AIN1 and BIN1 pins were set to "HIGH" and the corresponding AIN2 and BIN2 pins were set to "LOW" to produce clockwise motor rotation. In order to change the speed of robot movement, the PWM value was altered between values of 0 and 255. This change altered the duty cycle, the frequency which the analog signal is "on" rather than "off", thereby controlling the speed of the motor. A PWM value of 75 was used for the "low" speed, a value of 150 was used for the "medium" speed (shown here), and a value of 250 was used for the "high" speed.

#### Part 2 VII:

![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Robot%20Times.png)

This chart displays the time it took for the robot to traverse a distance of 10 feet at each varying speed.

#### Part 2 VIII:

![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202c(1).png)
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202c(2).png)

The above code allowed the robot to drive in a square, demonstrating the functionality of the robots ability to travel straight as well as turn right and left. In this program, the same method was utilized as in Part 2 VI to allow the robot to traverse forward. However, to allow the robot to turn, a delay on how long the robot was to traverse forward was put into place. This delay, approximately 3 seconds, allowed the robot to drive forward for 3 seconds before the PWM of one motor was altered from 150 to 0, thereby stopping one motor for a delay of 1 second and allowing the robot to turn approximately 90 degrees, and then continuing to drive straight for a time period of 3 seconds and repeating the same loop again. The repetition of this continuous loop allowed the robot to move in a square pattern with four iterations of the loop, and return to it's starting position. 

#### Part 2 X:

![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202e(1).png)
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202e(2).png)

The above code was written to allow the robot to travel forward a distance of 10 feet, then stop, and travel in reverse for a distance of 10 feet, thereby returning to it's starting position. This was accomplished by utilizing the same set up as Part 2 VI, defining the input pins as constants before the set up loop, as well as the data of approximately how long it took the robot to traverse a forward path of 10 feet that was collected in Part 2 VII. The above code sets both motors PWM's at 150 for a time of approximately 12 seconds, before setting the AIN1 and BIN1 pins to "LOW" and the AIN2 and BIN2 pins to "HIGH" thereby reversing the polarity of the motor drivers and reversing the direction of robot movement for the same delay time of 12 seconds. This continuous loop allows the robot to travel back and forth a distance of 10 feet repeatedly.  

#### Part 2 XII:

![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202f(1).png)
![](https://github.com/apke227/BAE-305-Lab-6/blob/master/Part%202f(2).png)

This code was written to make the robot traverse forward for 5 feet and stop once it has traversed over a piece of black tape. This was done by combining line follower sensor data from part 1, as well as motor driving commands from Part 2. The program is initialized the same way as Part 2 VI by defining input sensor pins before the set up loop. A constant float threshold value was defined based on the maximum voltage for the line following sensors to read to be able to move forward. If the voltage read by the line followers was less than the threshold value, the PWM values of both motors are set to a value of 100, the robot would detect that it was on the tile, surface and would traverse forward. However, as soon as the voltage value read by the line following sensors was greater than the threshold value, the robot would detect itself over the black tape, and the PWM values of both motor inputs are set to 0, thereby stopping the motion of the robot.  


### Discussion
While completing this lab there were some complications that occurred. First, was finding the proper delay time to have the robot turn in a perfect square. At first the time chosen was too short and the robot made a rhombus. This was fixed by increasing the delay time from 2 seconds to 3 seconds. The code was reran and the robot then turned in a square. The second complication was having the robot detect the black line and stop once it was sensed. This error was do to the threshold numbers that the light sensor was reading between the tile floor and the black tape being too low. The light sensitivity was re tested for black and ambient light than the threshold numbers were altered. Once the threshold was altered the robot then stopped when it sensed the black line