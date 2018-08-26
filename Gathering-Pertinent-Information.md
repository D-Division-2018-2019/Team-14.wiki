#  INTRODUCTION
It`s a robot which reduces manual work to a certain extent and increases the efficiency of the work which involves muscular energy(man power) can be defined as a _**PICK AND PLACE ROBOT**_.
These robots are used in many places in a large scale. Some of the places are: Cargo Industries,Automobile Industries,Ship Building Industry.etc.
It is basically a robot which picks an object and place is in the desired place.
**ADVANTAGES**
1. These robots do not get fatigue.
2. They make the work progress faster.
3. They are flexible and accurate.

**Materials Required:-**
1. AT89S52(8051 Microcontroller)

2. Bluetooth/WiFi Module

3. Robot Chassis

4. DC Motor

5. Motor Driver IC

6. Vtg Regulator IC

7. IC Sockets

8. Crystal Oscillators

9. Resistors

10. Capacitors

11. Transistors

12. Cable and Connectors

13. PCB

14. LED

15. Push Button


 


SL.NO|Components or Parts Used|Mechanism/Working |Links|
-----|------------------------|------------------|-----|          
1|Arm or manuplator      |  Joints               |https://www.slideshare.net/mobile/mrf54/pick-amp-place-robot-ppt|
2|End Effector           |                       |https://www.slideshare.net/mobile/mrf54/pick-amp-place-robot-ppt|
3|Drive Mechanism        |Rotation-Rotary Motion |https://www.slideshare.net/mobile/mrf54/pick-amp-place-robot-ppt|
4|Controller             |                       |https://www.slideshare.net/mobile/mrf54/pick-amp-place-robot-ppt|
5|Base                   |                       |https://www.slideshare.net/mobile/mrf54/pick-amp-place-robot-ppt|
6|Sensors and Transducers| Physical-Voltage      |https://www.slideshare.net/mobile/mrf54/pick-amp-place-robot-ppt|


_**DC Motors**_-They rotate in both directions depending on polarities .These motors have high speed .

_**Arm**_-This is used to pick various objects and place it where ever required .It works on DC motor 

**_Lifter_**-It is made up of metal .It is used to lift objects .It is attached to worm gear n spur gear

**_Track wheel_**-This provides movement to the robot with the help of DC motor.

_**Worm Drive**_ -It is a gear like arrangement(used in a form of screw).

_**Chassis**_-It is a skeleton of a machine consisting of frame(plastic/metal)

_**Power supply**_-In order to rotate the DC Motor we need power supply of 6-12V,4.5A.

_**_WiFi-Bluetooth Module_**_-It is a device which helps us to control the robot through wireless modes.

_****LED****_-It is used to indicate message given by the robot to the user.

_**PCB**_-Printed Circuit Board helps us connect the components electrically and control them.


**WORKING OF THE PICK AND PLACE ROBOT.**

The basic work in this Robot is done by the joints.These joints are similar to human body joints,which connect two parts of the robot.They can either be rotary joint or linear joint.To join or link any part of the robot,we must have the knowledge of Degree of Freedom and Degree of Movement.
Degree of Freedom refers to the linear or rotational motion of the joints.
Degree of Movement implies to the number of axis the body can be moved.
In a basic pick and place robot,tow bodies are moving along the base with the help of rotary joint.Rotary joint gives 360 Degree axes.

1.The base of the robot is attached to the wheels to give it a linear motion.

2.The 1st rigid body is fixed,which supports the 2nd rigid body with the help of End Effectors.

3.The 2nd rigid body provides degree of movement in all the 3 axes.

4.The End Effectors should have all the 6 Degree of Freedom.

As a whole the working can be summarised as follows:-

1.The whlees which is attached to the base gives the movement to the robot in the desired diretion.

2.The rigid bodies bends down or becomes straight in order to pick or place the object.

**TO CONTROL THE ROBOT**

The robot is controlled by controlling the end effector.The motion could be hydraulic or pnuematic.To get the desired movement out of the robots it is very essenstial to control the DC Motors and the End Effectors.
The motion can be controlled by giving commands using simple wireless communication such as WiFi or Bluetooth moduels.
![Controlling]![](https://www.elprocus.com/wp-content/uploads/2013/09/Block-Diagram-showing-Transmitter-of-a-pick-and-place-robot1.jpg)

The transmitter part includes a keypad which is bound to the microcontroller.Any number(decimals) which is pressed is coverted to 4 digit binary code by the microcontroller. The encoder coverts parallel output to serial data and is given to the transmitter.

The reciever side has a decoder which is bound to the microcontroller.The work of the decoder is to convert the recieved command in the serial format tot the parallel form and gives the data to the microcontroller.Based on the information recieved by the microcontroller,it gives signals to the driver motor to drive the respective motor.

![Driver Motors]![](https://www.elprocus.com/wp-content/uploads/2013/09/Block-Diagram-showing-Receiver-of-a-pick-and-place-robot1.jpg)

This system consists of two motors which give the motion to the whole body of the robot and the other two motors help in the movement of the arm of the robot.The gripper here needs to be controlled to ensure that it grabs the given object effectively.In order to achieve this certain amount of pressure must be applied. This is taken care by the motors that control the movement of the arm of the robot.The output from the arm motors is connected to 10Ohms/2W resistors.A high voltage is developed across the resistor which in return causes logic high level at the output of the optiosolator. It interrupts the pin of the microcontroller connected to the optiosolator.Output through a PNP transistor gets a low logic signal which finally stops the process of the grip.
Thus through simple RF Communication we can easily control a pick and place robot.





# APPLICATIONS

1.Handling

2.Industries

3.Debarring

4.Welding

5.Sealing

6.Defense

7.Medical

[Pick and Place Robot]![](https://www.tu-eshop.com/image/cache/catalog/Gadgets/Infrared%20Controlled%20Octamotion%20Pick-n-Place%20Robot%20Arm%20DIY%20Kit-500x500.png)

References:-

1.https://youtu.be/2s8wkdNNmg8

2.https://youtu.be/HHNbpmOhWHU

3.https://www.elprocus.com/pick-n-place-robot/

4.https://www.slideshare.net/mobile/mrf54/pick-amp-place-robot-ppt
