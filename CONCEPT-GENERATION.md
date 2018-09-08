## **Problem definition:**
Design an efficient cylindrical drawing robot for an industry were it can be proficiently used for making different Types of patterns on cylindrical objects It should be easy to use and draw patterns within minimum amount of time .The robot should be capable of working for 3 hours automating all the works and the budget must not exceed rupees 4000. The robot must be commanded and instructed through bluetooth devices.It should draw on on the cylindrical objects having diameter 15 cm. It should work wirelessly and efficiently.
## Use Case
                                                   
                                    Fig.1 Use Case Diagram  
![](https://user-images.githubusercontent.com/42598655/45249819-b88a0080-b344-11e8-9c02-b3e0b5ceba0d.png)
                                 
  Table.2 Inputs and outputs of the system
                               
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
1.**Switching on/off**:

|User|Machine|
|----|-------|
|Switching on|Accepts power|
|            |Machine positioning to zero|
|            |Drum positioning to zero|
|           |Indication|
 
2.**Loading cylindrical object**:

|User|Machine|
|----|-------|
|placing the cylindrical object.|Holding of the object|
|Changing of the object|Unholding of the object|

3.**Loading of the pen**:

|User|Machine|
|----|-------|
|Placing the pen|Holding pen|
|Removing the pen|Unholding of pen|

4.**Sending the pattern**:

|User|Machine|
|----|-------|
|Selecting the pattern|Ask for the pattern|
|Sending the pattern|Accepts the pattern|
# Black Box
                                      Fig. Black Box
![](https://user-images.githubusercontent.com/42598655/45230145-9d3bd880-b2e5-11e8-998a-a132dc06e77c.png)


# Glass Box
                                       Fig.3 Glass box
 ![](https://user-images.githubusercontent.com/42598655/45234428-4f2dd180-b2f3-11e8-8a99-690879bf967b.png)
# 
 

   
                                       Table.3 Morphological Chart 

|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|--------|-----|----|-----|-----|
|Switches|digital|analog|gester sensor|bio-metric sensor|
|pattern selection|Joystick/Remote control|voice command|Wireless,bluetooth|Manually|
|Output signal|LED'S|buzzer|LCD screen display|audio signal|
|Drawing|Pens|Pencils|Lazer|Paint Brush|
                                       
## Concept Design 1
  ![](https://user-images.githubusercontent.com/42574031/45250010-e3c21f00-b347-11e8-99f9-93354c4a96f8.png)


                                     Fig.4 concept design  

1.Cylindrical object can be rotated in all directions through stepper motors.

2.Object is placed horizantally.                    

## design 2
  ![](https://github.com/D-Division-2018-2019/Team-16/issues/5#issue-358262635)

