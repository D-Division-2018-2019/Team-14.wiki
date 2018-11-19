_**Problem definition**_:


Design a wireless operated PICK AND PLACE ROBOT which can lift up to 500g of weight. The dimension of the robot should be about 20x15(in cm). It has to lift the boxes of size 7x7(in cm).The cost of the robot should not exceed 4000(INR). It should move according to the commands given by the user.It should be shockproof, user friendly and it must be portable.


_**Inputs and outputs of the system**_



Inputs|Outputs|
------|-------|
Electricity| Heat,Sound Energy|
Box|Box|
Instructions|Performs accordingly|

![screenshot 8](https://user-images.githubusercontent.com/42384936/45221025-c8b2c900-b2cd-11e8-8d2a-1db42b88dd4c.png)



![screenshot 12](https://user-images.githubusercontent.com/42384936/45256956-b0b97300-b3bb-11e8-8cd2-849101b397f1.png)





Function-1 (User Initiation)|Function-2 (Loading)|Function-3 (Commands)|
----------------------------|--------------------|---------------------|
Switch ON|Load Boxes|Grip|
Switch OFF|*********|Pick|
**********|*********|Move to the direction as directed by the user|
**********|*********|Place the box|


1. USER INITIATION

User|Machine|
----|-------|
Switch ON|Draws Energy|
*********|Activates the parts|
*********|Display Message|
Switch OFF|Deactivates the parts|



2. LOADING MATERIAL

User|Machine|
----|-------|
Load the box|Sense the box|
************|Grip the box|
************|Pick up the box|


3. COMMANDS

User|Machine|
----|-------|
Give desired command|Accept the command|
********************|Read the command|
********************|Perform accordingly|
********************|Place the box|
********************|Display message|

_**GLASS Box**_



![screenshot 18](https://user-images.githubusercontent.com/42384936/45581964-56da1100-b8c5-11e8-9513-af036a471f74.png)



MORPHOLOGICAL CHART


![screenshot 21](https://user-images.githubusercontent.com/42384936/45924291-41df2c80-bf1a-11e8-8362-f5415b9580f1.png)





FEASIBLE MEANS THROUGH WHICH WE CAN ACHIEVE THE TASK


_**Design-1**_

![screenshot 42](https://user-images.githubusercontent.com/42384936/48722072-358cfc80-ec49-11e8-9620-db1c852d1b16.png)



In this design we make use of a fork to lift the object from the conveyor belt and place it where ever required. The fork is clipped to the piller which can slide vertically up and down to pick or place the object respectively. BlueTooth controlled.




_**Design-2**_


![screenshot 25](https://user-images.githubusercontent.com/42384936/46492705-f5ee8a80-c82b-11e8-8002-3cd07071edfb.png)



This design consists of Hydraulic Mechanism which will control the up and down movement of the arm. It has an end effector attached to it to grip the boxes from the conveyor belt. Most of the arm movements are controlled by the DC Motors. It is Wifi controlled.





_**Design-3**_

![screenshot 26](https://user-images.githubusercontent.com/42384936/46492740-128ac280-c82c-11e8-89d3-06f8153484a2.png)




Here we make use of the slider mechanism. Here we don`t use any arm, instead we make use of pulley attached with and end effector to grip the box and lift it. The pulley is attached to the frame as shown in the figure. Bluetooth Controlled.


_**Design-4**_


![img-20180924-wa0001](https://user-images.githubusercontent.com/42384936/45966911-05aae980-c04a-11e8-9da0-17f4663c46dc.jpg)


In this design we are using Bluetooth Module and we are operating the robot with some distance. Here we use Slider mechanism to pick the object and move either left right. If the given boxes are too heavy the frame or the pulley string may breakdown and cause damage .It is hard to be moved as it containes a fixed frame. The parts which we use can be available easily and they don’t cost much.










