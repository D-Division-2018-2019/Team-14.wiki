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

![screenshot 11](https://user-images.githubusercontent.com/42384936/45256984-f8d89580-b3bb-11e8-908f-b168f51b2e27.png)


MORPHOLOGICAL CHART

SL.NO|FUNCTION|MEAN-1|MEAN-2|MEAN-3|MEAN-4|
-----|--------|------|------|------|------|
1|Movement|Wheels|Crawling|Walking|Flight|
2|Gripping|Magnetic|Hook|Pivoting and Sliding|*******|
3|Control|Bluetooth|WiFi|Wired|Radio Frequency|
4|Sensing|Vision Sensing|Ultrasonic Sensor|Touch Sensor|*******|
5|Arm Movement|Hydraulic|Spur Geared|Worm Drive|Rack and Pinion|
6|Power Source|Battery|Solar Cells|Power Bank|*******|



MOVEMENT -

![](http://robosap.in/wp-content/uploads/2018/08/helix-1.png)     ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS3bcu8i_BXQOTBlFSOu0HvOXV6wGvLKGywTp6ivdK2kteoMZSO8g)     ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS9jWR3QpttNsn7fcIeEMEWSS9uBJWqFuag8njiTWZYnOCOHXmZ1g) 


GRIPPING -


![](https://d2t1xqejof9utc.cloudfront.net/screenshots/pics/fb70ec015c1504774603e14cf9e80c22/square.JPG)    ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTAtW3I01EKjrF0yMrrkpLHvFDulUeeKhRDbCk3BFqZtNwoBhT6)      ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcScWJk9ZH-12z_csSE_Kjk0bzCi4k1S-E50MuP2H9izi0pS8eWn)


CONTROL - 


![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTOLPbluanj3Dm2DbM63XNd0oSSRIF4HNh7Frc8xF6tEt4nw8DZYA)   ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRCbMjss_G1l5fb3bpvFjv0QtRZYfIm4xJ8wqcb7vGizx5q66rO)    ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS4DoZm9CNOff1p5EhdIeCewzemedRbEt2n_ai8Uh2bp3PBsGcnmw)    ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSsXsAGZxGMlP7ENQTuWwgVGiHGD8eAqk7TXKZpeTlIXxX6LQkQ)    


SENSING -

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTKV9GkiFNOzmqHXGV16PaAFJztJCude0hEyfJ7Z_NpdFtMWLHu)   ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ0mn4_csBqJ2De7eYtdEw2fO-G3oKZXOQulWkyG7gwcm4I9FQH)    ![](https://mi4.rightinthebox.com/images/50x50/201512/fardza1449110194213.jpg) 


ARM MOPVEMENT -

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSQln0RncPh4SXoeKfS0qnSHJq1wP0syafN6GBLmFzOaS4FDLv4Xg)   ![](http://icons.iconarchive.com/icons/rob-sanders/gear/256/worm-gear-icon.png)  ![](https://d2t1xqejof9utc.cloudfront.net/screenshots/pics/6d3fe185c47313f043c559da24e667a2/square.jpg)  ![](http://icons.iconarchive.com/icons/rob-sanders/gear/256/spur-gear-icon.png)


POWER SOURCE - 

![](https://www.clockparts.com/media/images/parts/products/large/d%20cell%20battery.jpg)     ![](https://www.iconexperience.com/_img/v_collection_png/256x256/shadow/solar_panel.png)      ![](https://www.compareprix.in/images/resizeimages/product/128/syska-power-pro-120-12000-mah-power-bank-large.jpg?v=72)

FEASIBLE MEANS THROUGH WHICH WE CAN ACHIEVE THE TASK


_**Design-1**_


![img_20180908_090621](https://user-images.githubusercontent.com/42384936/45249953-e1ab9080-b346-11e8-81ba-32ee7cdda925.jpg)




A PICK AND PLACE ROBOT with trackbelt wheels, Wifi controlled and Rubber Gripping. (For the rubber grip, box need not be fed by the user and wifi may consume more battery)


_**Design-2**_



![img_20180908_082629](https://user-images.githubusercontent.com/42384936/45249664-b4a8af00-b341-11e8-8078-0c2b43921927.jpg)


A PICK AND PLACE ROBOT with Plastic wheels, Bluetooth controlled and Steel Gripping. (For the steel grip, box may have to be fed as it might not grip them. Bluetooth battery consumption is less) 

_**Design-3**_


![img_20180908_090536](https://user-images.githubusercontent.com/42384936/45249968-29321c80-b347-11e8-9019-3371f89f6915.jpg)



A PICK AND PLACE ROBOT with Trackbelt wheels, Joystick controlled and Rubber Gripping.(Joystick control is user friendly)

_**Design-4**_


![img_20180908_082649](https://user-images.githubusercontent.com/42384936/45249693-149f5580-b342-11e8-8376-6c10abeb8a2a.jpg)


A PICK AND PLACE ROBOT with Plastic wheels, Wifi controlled and  Plastic Gripping.(Plastic grip might not be able to lift heavy loads)



