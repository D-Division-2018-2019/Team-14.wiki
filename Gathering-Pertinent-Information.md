**# Introduction**

_**PICK AND PLACE ROBOT**_

A PICK AND PLACE ROBOT is a robot which picks up the object from one place and places it to the desired place as per the user`s commands. These type of robots are widely used in Defence, Medical and Industries.

_**SOME EXISTING SOLUTIONS(1)**_

High speed pick and place robot can be mounted on a stand to allow the robot to access their entire workspace. Product will enter the robotic envelope after it`s orientation is identified by and upstream vision system. Using a custom end of the arm tool, the product will be picked and placed  by the robot at the desired location. Product can pass/fail inspection based on the customer designed specifications.

_**BENEFITS OF PICK AND PLACE ROBOTS:-**_

1.Automates to processes that involve fast moving conveyor belts.

2.Provides fast output.

3.Eliminates fixtures therefore reduces the cost.

4.2D vision is flexible and easy to adapt.


**APPLICTAIONS OF PICK AND PLACE ROBOTS:-**

1.Fast Assembly

2.Inspection and quality control

3.Fast Packaging

4.Fast sorting

_**SPECIFICATIONS OF PICK AND PLACE ROBOT:-**_

1.Vision can identify more than 100 products on the belts

2.High picking and placing accuracy is maintained

3.Vision sensors are stationary-mounted

4.Robotic system interfaces with PLC.

_**SOME EXISTING SOLUTIONS(2)**_

At the transmitting end using android application device ,commands are sent to the  receiver to control the movement of the robot either to move forward, backward and left or right .etc.
At the receiving end 4 motors are interfaced to the microcontroller where two of them are used for the arm and gripper movement of the robot while the other two motors are used for the body movements. The android application device transmitter acts as a remote control(RC) which has an advantage of adequate range, while the receiver  end  Bluetooth device is fed to the microcontroller to drive the DC Motor via motor drive IC. Remote operation could be achieved by a smartphone/Tablets. Etc. The main advantage of this robot is its soft gripping arm that is designed to avoid extra pressure on the object for the reason of safety. Further the project could be enhanced by  fixing it with a camera so that the person controlling it can remotely gain access to the gripper arm.

1.DC motor              
                                                                                                                                                                                          

2.Bluetooth module 
                                                                                  
3.LED

4.Capacitors

5.Resistors

6.Voltage Regulators

7.Battery

8.Microcontrollers

9.Diodes

_**SOME EXISTING SOLUTIONS(3)**_


The robot that we build will have a robotic arm integrated with it and actuation of the robotic arm is done with help of the DC Motors and it receives commands from the user through RF Remote. An RF module will be integrated on the robot and will receive commands through MC 8051 microcontroller. You will program the microcontroller in such a way that on receiving commands from the user, the robot can move in all the directions and also can stop for pick and place accordingly.
In total there will be 4 motors and the user can control all the motors by sending out commands through RF Remote.


_**Project Description:-**_

**AT89S52**- It is a low power, high performance CMOS-8 bit microcontroller. This microcontroller is powerful and has high flexibility and cost effective solution to many embedded control applications.

**L293D**-It is a quadruple high current half-driver. It is designed to provide bidirectional drive current up to 600mA  at a voltage ranging from 4.5v-36v. It is mainly used to drive inductive loads.

**DC Motors**- This is an electric machine which converts electrical energy into mechanical energy. This is a most commonly used actuation device.

**RF Module**-The module has 2 units which acts as the transmitter and receiver. It receives signal from the user and actuates it accordingly.
End Effector-It is the portion of the robotic arm which is connected to facilitate the gripping and handling of the objects. This can follow the analogy of the human arm.

_**Project Implementation:-**_

1.	The robot has joints that are analogous to the human joints and are used to join two rigid bodies.

2.	This robot consist of two rigid bodies on the moving robot and are connected by the rotary joint.

3.	The bottom base acts as a chassis and is embedded to the wheels to enable linear movement.

4.	The first rigid body is fixed to the base and connects second rigid body to the end effector. The second rigid body is provided to move along the three axes and has three degree of freedom. And the end effector is used to provide six degree of freedom.

5.	The transistor consist of the keypad that is interfaced with the 8051 microcontroller and whenever the button is pressed, the decimal format is converted to 4 binary digits and the parallel output is applied to the coder.

6.	The encoder coverts parallel data to serial data and sent to the transmitter, which is then transmitted to antenna.

7.	The receiver side contains the decoder that converts the received command in serial data to parallel data and gives the data to the microcontroller. Based on the commands appropriate input signals will be given to the motor drivers to drive the respective motor.


_**SOFTWARE REQUIREMENTS:-**_

Keil Uvision3 

Embedded C Language


_**COMPONENTS OF PICK AND PLACE ROBOT**_

1._**DC MOTORS**_:  This is very commonly used in robotics. DC motor can rotate in both direction depending upon the polarity of the current through the motor .These motors have free running torque and ideally zero. There motors have high speed which can be reduced with the help of gears.

![DC motor]![](https://www.motiondynamics.com.au/images/magictoolbox_cache/80543c918ed05ba09145ba56f4b3651f/3/0/30649/original/1865431272/25w_gpg_motor_front_forward.jpg)
_**2.GRIPPER ARM**_: The gripper module is a state of the art robotic arm which can be used in various pick and place robots . it works on the DC Motor
Change in rotation and rotation and direction of he DC Motors,generate open and close action .
The DC Mtor can be easily controlled with help of DPDT switch or with the help of any microcontroller .

![Gripper arm]

_**3.LIFTER ASSEMBLY**_:It is made from laser cut metal and acrylic. There is an wormgear and spur gear assembly which is attached with the provid torque so that gripper can pick and lift the load.

_**4.TRACK WHEEL**_: track wheel is a circular wheel with a rubber grip fastened on DC Motor shaft by screw.Track wheel provide helping movement of the robot in any direction.

_**5.WORM DRIVE**_: Worm drive is a gear arrangement in which a worm meshed with a worm gear (which is similar in appearance to a spur gear,and is also called worm wheel).

_**6.CHESSIS**_: A chasis consists of a intenal framework that supports a manmade object in its construction and use. It is analogous to an animals skeleton. An example of a  chasis is underpart of a motor vehicle, consisting of a framework (on which the body is mounted).here metallic chessis is used.1

_**7.POWER SUPPLY**_:To provide energy to DC Motor for movement of robot a battery of dc is used .






SL.NO|Components or Parts Used|Mechanism/Working |Links|
-----|------------------------|------------------|-----|          
1|DC motor                   | IT IS USED FOR ROTATION OF ARM AND WHEELS                |https://www.slideshare.net/mrf54/pick-amp-place-robot-ppt     |
2|Gripper arm              | USED TO HOLD OBJECTS|https://www.elprocus.com/pick-n-place-robot/| 
3|  LIFTER ASSEMBLY                          | USED TO LIFT THE OBJECTS                 | https://www.bastiansolutions.com/solutions/technology/industrial-robotics/industrial-robotic-solutions/pick-and-place    |
4|  TRACK WHEEL                          |   HELPS IN THE MOVEMENT OF ROBOT FROM ONE PLACE TO ANOTHER               | .http://www.edgefxkits.com/pick-n-place-robotic-arm-and-movement-controlled-by-android-wirelessly    |
5| WORM DRIVE                            | IT IS IN GEARARRANGEMENT|https://www.google.com/urlsa=t&rct=j&q=&esrc=s&source=web&cd=14&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjANegQIBhAB&url=https%3A%2F%2Fwww.engineersgarage.com%2Fcontribution%2Fcell-phone-controlled-pick-and-place-robot&usg=AOvVaw0vzRpp9YMClR-Ftp7sbL1T    |
6|      CHASSIS                                  | FRAMEWORK AND SUPPORT FOR ROBOT                 | https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=15&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjAOegQICRAB&url=https%3A%2F%2Fwww.robots.com%2Fapplications%2Fpick-and-place&usg=AOvVaw0PpM6Ey1CzmkbLepVmmwVp    |
7|  POWER SUPPLY                           | FRAMEWORK AND SUPPORT FOR ROBOT                 |   https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=16&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjAPegQIAxAB&url=https%3A%2F%2Fwww.skyfilabs.com%2Fproject-ideas%2Fpick-and-place-robot-vehicle&usg=AOvVaw0VKA8b9S04wcKNcdTJjfp3                         |

_**REFERENCES**_

PORTALS LINKS FOR PICK AND PLACE ROBOT        
	   PROJECT

1.https://www.elprocus.com/pick-n-place-robot/

2.https://www.bastiansolutions.com/solutions/technology/industrial-robotics/industrial-robotic-solutions/pick-and-place

3.http://www.edgefxkits.com/pick-n-place-robotic-arm-and-movement-controlled-by-android-wirelessly

4.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=14&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjANegQIBhAB&url=https%3A%2F%2Fwww.engineersgarage.com%2Fcontribution%2Fcell-phone-controlled-pick-and-place-robot&usg=AOvVaw0vzRpp9YMClR-Ftp7sbL1T

5.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=15&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjAOegQICRAB&url=https%3A%2F%2Fwww.robots.com%2Fapplications%2Fpick-and-place&usg=AOvVaw0PpM6Ey1CzmkbLepVmmwVp

6.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=16&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjAPegQIAxAB&url=https%3A%2F%2Fwww.skyfilabs.com%2Fproject-ideas%2Fpick-and-place-robot-vehicle&usg=AOvVaw0VKA8b9S04wcKNcdTJjfp3

7.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=17&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjAQegQIABAB&url=http%3A%2F%2Fnevonprojects.com%2Fremote-controlled-pick-place-robotic-vehicle%2F&usg=AOvVaw0Gev2NohrSisFIM2hxXE-t

8.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjACegQICRAB&url=https%3A%2F%2Fwww.instructables.com%2Fid%2FArduino-Pick-N-Place-Android-Robot%2F&usg=AOvVaw0Yz3jcdlc1qJ4GcJs12LLS

9.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjADegQIBBAC&url=http%3A%2F%2Fijsetr.org%2Fwp-content%2Fuploads%2F2017%2F12%2FIJSETR-VOL-6-ISSUE-12-1568-1573.pdf&usg=AOvVaw2Rv_ZPHzwP92QR-qu0XkJn

10.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=6&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAFegQIBhAB&url=https%3A%2F%2Fwww.hackster.io%2Fs_r-tronics%2Fpick-and-place-app-control-robot-a8acb2&usg=AOvVaw2T3aq-5Og6NekKVOQMkZ4K

11.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAGegQIBRAB&url=https%3A%2F%2Fcreate.arduino.cc%2Fprojecthub%2Fprojects%2Ftags%2Frobot%3Fpage%3D7&usg=AOvVaw1AOwzo81PaojOwV_P1TQ7C

12.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=8&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAHegQICBAB&url=https%3A%2F%2Fwww.elementzonline.com%2Fbluetooth-controlled-pick-place-robot-arduino-and-android-app-based-368&usg=AOvVaw1-Hz-aGfrC8BdTbMFzGUkJ

13.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=9&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAIegQIAhAB&url=http%3A%2F%2Fmicrocontrollerslab.com%2Fpick-place-multi-axis-robotic-arm-arduino%2F&usg=AOvVaw0kHyPogK2ctbDJ4oPpHEAF

14.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=21&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAUegQIBxAB&url=https%3A%2F%2Fcircuitdigest.com%2Fmicrocontroller-projects%2Fdiy-arduino-robotic-arm-tutorial&usg=AOvVaw2YueqArpz78nGwUAo5dQpG

15.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=13&cad=rja&uact=8&ved=2ahUKEwj1rezL2YzdAhXCrY8KHSqMC544ChAWMAJ6BAgIEAE&url=https%3A%2F%2Fwww.researchgate.net%2Fpublication%2F316611175_Pick_and_Place_Robotic_Arm_Implementation_Using_Arduino&usg=AOvVaw2Cz5uFx77vFn-APsBjRV4F

16.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=21&cad=rja&uact=8&ved=2ahUKEwj1rezL2YzdAhXCrY8KHSqMC544ChAWMAp6BAgDEAE&url=http%3A%2F%2Fwww.electronics-lab.com%2Farduino-pick-n-place-android-robot%2F&usg=AOvVaw1P3NJqewj6f8QGO4rDQBkF

17.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=22&cad=rja&uact=8&ved=2ahUKEwj1rezL2YzdAhXCrY8KHSqMC544ChAWMAt6BAgCEAI&url=https%3A%2F%2Fwww.ijareeie.com%2Fupload%2F2015%2Fapril%2F55_19_Wireless.pdf&usg=AOvVaw0vXHp9kPR3LyZ-rekG4DI_

18.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=23&cad=rja&uact=8&ved=2ahUKEwj1rezL2YzdAhXCrY8KHSqMC544ChAWMAx6BAgBEAE&url=https%3A%2F%2Fthestempedia.com%2Fproject%2Fpick-place-robotic-arm%2F&usg=AOvVaw2w49vRzUFAgcuH9bR0bIzd

19.https://www.elprocus.com/pick-n-place-robot/

20.https://www.bastiansolutions.com/solutions/technology/industrial-robotics/industrial-robotic-solutions/pick-and-place

21.http://www.edgefxkits.com/pick-n-place-robotic-arm-and-movement-controlled-by-android-wirelessly

22.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=14&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjANegQIBhAB&url=https%3A%2F%2Fwww.engineersgarage.com%2Fcontribution%2Fcell-phone-controlled-pick-and-place-robot&usg=AOvVaw0vzRpp9YMClR-Ftp7sbL1T

23.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=15&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjAOegQICRAB&url=https%3A%2F%2Fwww.robots.com%2Fapplications%2Fpick-and-place&usg=AOvVaw0PpM6Ey1CzmkbLepVmmwVp

24.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=16&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjAPegQIAxAB&url=https%3A%2F%2Fwww.skyfilabs.com%2Fproject-ideas%2Fpick-and-place-robot-vehicle&usg=AOvVaw0VKA8b9S04wcKNcdTJjfp3

25.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=17&cad=rja&uact=8&ved=2ahUKEwi9-YLm14zdAhWJPY8KHd76A9AQFjAQegQIABAB&url=http%3A%2F%2Fnevonprojects.com%2Fremote-controlled-pick-place-robotic-vehicle%2F&usg=AOvVaw0Gev2NohrSisFIM2hxXE-t

26.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjACegQICRAB&url=https%3A%2F%2Fwww.instructables.com%2Fid%2FArduino-Pick-N-Place-Android-Robot%2F&usg=AOvVaw0Yz3jcdlc1qJ4GcJs12LLS

27.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjADegQIBBAC&url=http%3A%2F%2Fijsetr.org%2Fwp-content%2Fuploads%2F2017%2F12%2FIJSETR-VOL-6-ISSUE-12-1568-1573.pdf&usg=AOvVaw2Rv_ZPHzwP92QR-qu0XkJn

28.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=6&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAFegQIBhAB&url=https%3A%2F%2Fwww.hackster.io%2Fs_r-tronics%2Fpick-and-place-app-control-robot-a8acb2&usg=AOvVaw2T3aq-5Og6NekKVOQMkZ4K

29.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAGegQIBRAB&url=https%3A%2F%2Fcreate.arduino.cc%2Fprojecthub%2Fprojects%2Ftags%2Frobot%3Fpage%3D7&usg=AOvVaw1AOwzo81PaojOwV_P1TQ7C

30.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=8&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAHegQICBAB&url=https%3A%2F%2Fwww.elementzonline.com%2Fbluetooth-controlled-pick-place-robot-arduino-and-android-app-based-368&usg=AOvVaw1-Hz-aGfrC8BdTbMFzGUkJ

31.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=9&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAIegQIAhAB&url=http%3A%2F%2Fmicrocontrollerslab.com%2Fpick-place-multi-axis-robotic-arm-arduino%2F&usg=AOvVaw0kHyPogK2ctbDJ4oPpHEAF

32.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=21&cad=rja&uact=8&ved=2ahUKEwiNwbyY2YzdAhXMqY8KHSANAWIQFjAUegQIBxAB&url=https%3A%2F%2Fcircuitdigest.com%2Fmicrocontroller-projects%2Fdiy-arduino-robotic-arm-tutorial&usg=AOvVaw2YueqArpz78nGwUAo5dQpG

33.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=13&cad=rja&uact=8&ved=2ahUKEwj1rezL2YzdAhXCrY8KHSqMC544ChAWMAJ6BAgIEAE&url=https%3A%2F%2Fwww.researchgate.net%2Fpublication%2F316611175_Pick_and_Place_Robotic_Arm_Implementation_Using_Arduino&usg=AOvVaw2Cz5uFx77vFn-APsBjRV4F

34.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=21&cad=rja&uact=8&ved=2ahUKEwj1rezL2YzdAhXCrY8KHSqMC544ChAWMAp6BAgDEAE&url=http%3A%2F%2Fwww.electronics-lab.com%2Farduino-pick-n-place-android-robot%2F&usg=AOvVaw1P3NJqewj6f8QGO4rDQBkF

35.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=22&cad=rja&uact=8&ved=2ahUKEwj1rezL2YzdAhXCrY8KHSqMC544ChAWMAt6BAgCEAI&url=https%3A%2F%2Fwww.ijareeie.com%2Fupload%2F2015%2Fapril%2F55_19_Wireless.pdf&usg=AOvVaw0vXHp9kPR3LyZ-rekG4DI_

36.https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=23&cad=rja&uact=8&ved=2ahUKEwj1rezL2YzdAhXCrY8KHSqMC544ChAWMAx6BAgBEAE&url=https%3A%2F%2Fthestempedia.com%2Fproject%2Fpick-place-robotic-arm%2F&usg=AOvVaw2w49vRzUFAgcuH9bR0bIzd



