## **Problem definition:**
Design an efficient cylindrical drawing robot for an industry were it can be proficiently used for making different Types of patterns on cylindrical objects It should be easy to use and draw patterns within minimum amount of time .The robot should be capable of working for 3 hours automating all the works and the budget must not exceed rupees 4000. The robot must be commanded and instructed through bluetooth devices.It should draw on on the cylindrical objects having diameter 15 cm. It should work wirelessly and efficiently.
## Use Case
                                                   
                                    Fig.1 Use Case Diagram  
![](https://user-images.githubusercontent.com/42598655/45256807-646d3380-b3b9-11e8-8722-3cd9e1a7e593.png)
                               
|input |output|
|------|-------|
|Cylindrical object |Designed cylindrical object     |
|Pen |   |
|  Connecting to AC source   |         |
|Coding| Pattern    |
                                        
## Functions of the system

1.Accepts power.

2.Holding and unholding of cylindrical object.

3.Holding and unholding of pen.

4.Accepts the pattern.

## Actions performed by the user
|Function 1|Function 2|Function 3|Function 4|
|----------|----------|----------|----------|
|1.switching on/off|2.Loading cylinder|3.Loading pen|4.Sending pattern|
|connecting to adaptor|Place cylindrical object|keep the pen in the pen arm|selecting the pattern|
|    |  |select the pen colour| | 

## 

# Interaction between user and the machine:
1.**Switching on**:

|User|Machine|
|----|-------|
|Switching on|Accepts power|
|            |Display to start|
|            |Start the stepper motor|
|            |Pen arm position becomes zero| 
|            |Drum positioning to zero|
|           |Display ready to draw|

2.**Switch off**:

|User|Machine|
|-----|----|
|Switch off|Accept the information|
|          |Display to off| 

3.**Loading cylindrical object**:

|User|Machine|
|----|-------|
|Placing the cylindrical object.|Sensing the object|
|Changing of the object|---|

4.**Loading of the pen**:

|User|Machine|
|----|-------|
|Placing the pen|Holding pen|
|Removing the pen|Unholding of pen|

5.**Sending the pattern**:

|User|Machine|
|----|-------|
|Selecting the pattern|Ask for the pattern|
|Sending the pattern|Accepts the pattern|
# Black Box
                                      Fig. Black Box
![](https://user-images.githubusercontent.com/42598655/45230145-9d3bd880-b2e5-11e8-998a-a132dc06e77c.png)


# Glass Box
                                       Fig.3 Glass box
![](https://user-images.githubusercontent.com/42574031/45276364-6af5cb00-b4df-11e8-932d-1572e7d7c540.png)
 
 

   
                                     Table.3 Morphological Chart 
![image](https://user-images.githubusercontent.com/42574031/45305855-d4ee8e80-b538-11e8-8b58-aceb55d61013.png)

## Legend
# Design idea 1:
* Connectivity- Bluetooth
* Designing-    Pen
* Out-put -     LED'S
* Controller-   Aurdino uno
* Senor-        IR sensors
* Signal processing-Laptop
* Motors-       Stepper motor
* Object holder-Rubber bush

# Design idea 2:
* Connectivity-Automatic Frequency controller device
* Designing-Pen
* Out-put -Buzzer
* Controller- Rasperry pi
* Senor-Obstacle sensor
* Signal processing-Cell phone
* Motors-Servo motor
* Object holder-Screw holder

# Design idea 3:
* Connectivity-Wi-fi 
* Designing-Engraving pen
* Out-put -Audio message 
* Controller- ARM micro-controler
* Senor-Obstacle sensor
* Signal processing-Joy stick
* Motors-Linear motor
* Object holder-Screw holder

# Design idea 4:
* Connectivity-Cable 
* Designing-Pen 
* Out-put -LCD display 
* Controller- Aurdino uno
* Senor-IR sensor
* Signal processing-Laptop
* Motors-Stepper motor
* Object holder-Rubber bush  
  
 


                                       
## Concept Design 1
![ee robot](https://user-images.githubusercontent.com/42495566/45287024-21d05780-b49c-11e8-8dd3-bd5179ed214d.PNG)
Mechanism:
* LED's are used for indication for completion as well as if any errors while designing.
* IR sensors are used to detect unwanted objects and stop the movement of pen arm.
* The movement of the pen arm is enabled with 3-dimensional designing.
* Its a drawing machine using 2 bar linkage arm mechanism to draw.
* The device is controlled by Arduino UNO. 
* The movement of cylindrical object controlled by stepper motor. 
##  Concept Design 2
![](https://user-images.githubusercontent.com/42598655/45309987-b42b3680-b542-11e8-982e-217dc7fbf2e6.png)
Mechanism:
* Controller of this design model is through "Raspberry Pi" which connected by USB cables to transfer data.
* Obstacle sensors are been included to indicate the obstacles in the ongoing process, this also helps the machine to avoid unnecessary interruptions.
* The machine is enabled with Automatic Frequency controlling device.
* The device is installed with an buzzer which alarms after completion and at the time of any obstacle.
 
## Concept Design 3                                      
![](https://user-images.githubusercontent.com/42598655/45311130-d8d4dd80-b545-11e8-8f57-e8c4ef68bee0.png)
Mechanism:
* Printing objects requires lower guide track for the linear movement of the pen arm.
* Linear motors are used to move the pen arm along the horizontal x-axis on the upper part of the object.
* The machine is run through the micro-controller ARM.
* Voice message is being installed for the indication of completion.
* The device connected wireless by Wi-fi and controlled by the joystick.

## Concept Design 4

![](https://user-images.githubusercontent.com/42598655/45312449-bcd33b00-b549-11e8-80f5-b6848b184c20.png)
Mechanism:
* This device is controlled by Arduino UNO.  
* Output is displayed by LCD display.
* Pen Arm is made to move along x-axis and z-axis. 
* It is connected through cables for its efficiency transfer.
* It is been controlled by computer. 