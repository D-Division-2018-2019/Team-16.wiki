# **INTRODUCTION:**

 Cylindrical drawing is one of the feather in a cap of Automation and Robotics World. In today's modern world there is a need for alternate and more efficient devices to all the works and labours. So we are on a project to build an automated machine which prints, paints and gives texturing on cylindrical objects such as bottles, cup, flower vase, cylindrical mud pots etc.,
 
# **EXISTING SOLUTIONS OF THE PROBLEM:**

The existing solution to this problem are 3-D printers like **STARTT MACHINE**,pressing and engraving machine like **helix rotatory inkjet** printer machine the machine or the **artisan's and craftsmen's **traditional way of painting and designing the cylindrical objects

**HELIX ROTATORY INKJET PRINTERS:**
   The latest revolution in inkjet printing this helix printer.It is designed to print superior quality single or multicolour 
  images.The helix minimizes part setup time with a single,advanced quick change tooling structure designed for both cylinder and tapered parts.one can simply import a image,choose the quantity for production and print directly to the product with user-friendly software.The helix rotatory inkjet printer achieves a superior balance between speed and image quality.The helix is a heavy-duty state-of-the-art machine designed and built by the Inkcups now team in USA [1].

  **Innovative printing option in helix machine:**
1. Top-to-Bottom and full wrap print.
2. Mirror print.
3. Contour print.
4. Tone-on-tone.

  **STARTT MACHINE**:
Startt machine a 3-D painting device.
   Which is capable of:
* Achieve better quality,strength and speed.
* Easily maintain the 3-D printer when needed.
* choose the right machine for our needs.
* Upgrade and modify parts for specific applications.
 
  Components of startt machine:
1. Print display.
2. Extruder.
3. cooling fan.
4. Hot end.
5. 3D print.
6. Print bed[2].


![](https://upload.wikimedia.org/wikipedia/commons/7/75/Airwolf_3d_Printer.jpg)

                                        Fig.1 STARTT Machine [3]                     
           
  **ARTISANS AND CRAFTMAN**:

   In early days cylindrical and spherical hollow objects were designed and painted by artisan and craftsman.

![figure.2 Artisans and craftman [2]](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTqFwSf0FDrz5bI2vItr0hZ3aMjfB34FdlGHQyN_jcSzwIF19SD)
                                                
                                   Fig.2 Artists and Craftsmen [4]

  
   ## Source for cylindrical drawing robot:
##    
   The information and resources regarding our project are gathered from search engines and much more electronic
   and web sources such as youtube,social media and many science and related websites such as 
   instructable.com,forum.adafruit.com etc.,
   This information wasn't just enough for making an feasible and efficient machine which we were on search,hence we 
   visited 
   many nearby industries near Hubli-dharwad and belgaum.
   The visited industries and institution include central village pottery industry,khanapur(belgaum).

![figure.3 Sources of cylindrical drawing robot](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR4ap12C_RG-5MnUJN2TshpgJpFd840sNGRtYGTVtnx1jw6zl4a)
                                                          
                                           Fig.3 Hand crafted [5]


#  DIY PROJECTS
     
  ##  Incredible Drawbot:
   Unlike many drawbot designs which make use of flat CNC plotters or wall-mounted cable systems, A stepper motor and 
   connected shaft within the cardboard linkage orients the pen vertically.For horizantal movement,a stepper motor in a 
   nearby rotary table slips the paper back and forth beneath the pen because the system only uses two axes,the design
   does not allow for a way to control the pen to be lifted off the page.instead images are processed into a single 
   unbroken line[6].
 
 

  ## Eggbot   
    
![](https://c1.staticflickr.com/7/6108/6349985456_118bf59ae6_b.jpg)
                                                 
                                             Fig.4 Eggbot [7]

   An EggBot is a compact,easy to use robot that uses two precise stepping motors to draw on the surface of the 
   spherical 
   surface and egg-shaped objects.
   Motion control artist Bruce shapiro created the original EggBot in 1990.
   *EggBot contains two stepper motors fitted with EBB driver board and pen arms(proximal and distal).
   * And USB cable with plugin power supply.
   * hex ball drivers[8].     









# MAIN COMPONENTS AND THEIR DESCRIPTION OF CYLINDRICAL DRAWING ROBOT

                                 Table.1 Components and their Principle
|__Sl.No__|_____Components or Parts Used_____|_____________Principle____________|_________________Links______________|
|---------|----------------------------------|----------------------------------|-------------------------------------|
|1.       | Stepper motor                    |Converts excitation pulses to phase winding|https://embedjournal.com/stepper-motors-introduction-and-working-principle/|
|2.       | H-Bridge                         |Allow dc motors to run forward and backward|www.modularcircuits.com/blog/articles/h-bridge-secrets/h-bridges-the-basics|
|3.	|Pen arm(proximal and distal)	|For hold and grip of the pen	|www.recorderchartsandpens.com/pen-arm/|
|4.	|Stepper motor controller	|Rotate stepper motor at particular step angle|http://www.servosteppermotor.com/stepper-drive-solutions-1347185.html|
|5.     |Power source|The primary function of a power supply is to convert electric current from a source to the correct voltage, current, and frequency to power the load|https://en.wikipedia.org/wiki/Power_supply
|6.     |USB cables|USB cable assemblies are some of the most popular cable types available, used mostly to connect computers to peripheral devices such as cameras, camcorders, printers, scanners, and more|http://www.l-com.com/what-is-a-usb-cable
|7.     |Wires| transmission of electricity or electrical signals|www.edisontechcenter.org/wires.html|
|8.     |LCD|It is a p–n junction diode that emits light when activated|https://en.wikipedia.org/wiki/Light-emitting_diode|
|9.     |Bluetooth sensors|Wireless command and functioning|www.blueradios.com/hardware_sensors.htm|
|10.|Arduino|Converts computer commands into mechanical energy|https://en.wikipedia.org/wiki/Arduino|


### STEPPER MOTOR









![](https://c1.staticflickr.com/5/4659/40420024942_07b52f3435_b.jpg)
                            
                                         Fig.5- Stepper motor [9]


Stepper motors effectively have multiple "toothed" electromagnets arranged around a central gear-shaped piece of iron. The electromagnets are energized by an external driver circuit or a micro controller. To make the motor shaft turn, first, one electromagnet is given power, which magnetically attracts the gear's teeth. When the gear's teeth are aligned to the first electromagnet, they are slightly offset from the next electromagnet. This means that when the next electromagnet is turned on and the first is turned off, the gear rotates slightly to align with the next one. From there the process is repeated. Each of those rotations is called a "step", with an integer number of steps making a full rotation. In that way, the motor can be turned by a precise angle.





### ARDUINO


![](http://nellocastellano.com/wp-content/uploads/2016/04/Yun_Fritzing1.png)
           
                                         Fig.6 Arduino [10]

Arduino board designs use a variety of microprocessors and controllers. The boards are equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards or Breadboards (shields) and other circuits. The boards feature serial communications interfaces, including Universal Serial Bus (USB) on some models, which are also used for loading programs from personal computers. The microcontrollers are typically programmed using a dialect of features from the programming languages C and C++. In addition to using traditional compiler toolchains, the Arduino project provides an integrated development environment (IDE) based on the Processing language project[5].


### H-BRIDGE
![](https://sites.google.com/site/arduinoosiliscop/_/rsrc/1456614391890/a3/1/H-B%20TRANS.jpg)

                                           Fig.7 H-Bridge [11]
 

H-bridge is an electronic circuit that changes the polarity of voltage applied to load.it allows DC motors to run forward and backward[6]. 



### STEPPER MOTOR CONTROLLER
![](https://c1.staticflickr.com/9/8153/7563629862_7b6cbc7be7_b.jpg)

                              Fig.8 Stepper Motor Controller [12]

 Motor controller is a device or a group of devices which controls the function of stepper motor.



### PEN ARM
![](https://c1.staticflickr.com/7/6206/6122659405_b63f2ceaf9_b.jpg)
                           
                                Fig.9 Pen Arm [13]
 

### BLUETOOTH SENSORS
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRPLn8w8geh-co5DhYmx3681N_DlmeaJrJSs_tfXa3eS37KmstS)
                Fig.10 Bluetooth Sensors [14]
 
## Cost estimation 
|_________components_________|_price(in INR)_|
|----------------------------|---------------|
|Stepper Motor|700|
|Arduino|590|
|Pen arm|950|
|Stepper  motor controller|875|
|Wires|200|
|USB cables|300|
|Bluetooth Sensors|371|
|H-Bridge| 300|
|LCD Display|1300|
|TOTAL ESTIMATED COST|4286|





# **Advantages:**
 
  1.The cylindrical drawing robot is as easy to use, compact robot that can draw on cylindrical shaped objects.
  
  2.industrial chores are made easy by this robot.
 
  3.workers count can be cuttdown.
 
  4.The designs to be painted/sketched can be done more precisely.

  5.Different varieties of sketches can be printed easily.
 
  6.Less consumption of time.

  

















# Reference 
   1] Article.1 - Helix Rotatory Inkjet Printer http://www.inkcups.com/equipment/industrial-uv-inkjet-printers/rotary- 
          inkjet-printer/Default.aspx

   2] http://startt3d.com/index.php/specs/

   3]  Fig.1 STARTT machine- https://upload.wikimedia.org/wikipedia/commons/7/75/Airwolf_3d_Printer.jpg
  
  
   4]  Fig.2 Artisans and craftsman- (https://encrypted-tbn0.gstatic.com/images? 
         q=tbn:ANd9GcTqFwSf0FDrz5bI2vItr0hZ3aMjfB34FdlGHQyN_jcSzwIF19SD)
  
  
   5]  Fig.3 Crafted with hand- https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR4ap12C_RG- 
      5MnUJN2TshpgJpFd840sNGRtYGTVtnx1jw6zl4a)
 

   6]  Fig.4 Eggbot-https://c1.staticflickr.com/7/6108/6349985456_118bf59ae6_b.jpg
  

   7]  Article on Arduino-https://www.elprocus.com/arduino-basics-and-design/
  

   8]  Article on H-bridge-https://www.hackster.io/arnabdasbwn/crazy-engineer-s-drawing-robot-arduino-grbl-corexy-drawbot- 
     fb5269
  

   9]  Fig.5 Stepper motor-(https://c1.staticflickr.com/5/4659/40420024942_07b52f3435_b.jpg)
  


  10]  Fig.6 Arduino-(http://nellocastellano.com/wp-content/uploads/2016/04/Yun_Fritzing1.png)                       
  


  11]  Fig.7 H-bridge-(https://sites.google.com/site/arduinoosiliscop/_/rsrc/1456614391890/a3/1/H-B%20TRANS.jpg



  12]  Fig.8 Stepper motor controller- (https://c1.staticflickr.com/9/8153/7563629862_7b6cbc7be7_b.jpg)


  13]  Fig.9 Pen Arm-https://c1.staticflickr.com/7/6206/6122659405_b63f2ceaf9_b.jpg


  14]  Fig.10