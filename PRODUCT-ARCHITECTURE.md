_**CLUSTERING**_



![screenshot 19](https://user-images.githubusercontent.com/42384936/45581975-78d39380-b8c5-11e8-9c06-3ded8916e369.png)



 _**Sub system list**_


1.Power supply unit 

2.Controlling unit

3.Moving unit (Arm  movement)


### 1) POWER SUPPLY UNIT


|POWER SUPPLY UNIT| | CONTROLLING UNIT| MOVING UNIT|
|-----------------|-|-----------------|------------|
| |MATERIALS|0|0|
| |DATA|0|0|
| |ENERGY|1|1|
| |SPATIAL ARRANGEMENT|0|1|

### JUSTIFICATION

POWER SUPPLY UNIT TO CONTROLLING UNIT(ENERGY) - power supply unit supplies power to the controlling unit.

POWER SUPPLY UNIT TO MOVING  UNIT(ENERGY) - power supply unit supplies power to the moving unit.

POWER SUPPLY UNIT TO MOVING  UNIT(SPATIAL ARRANGEMENT) - power supply unit is placed in the moving unit.



### 2)CONTROLLING UNIT 

|CONTROLLING unit| |POWER supply|MOVING unit|
|----------------|-|------------|-----------|
|                |MATERIAL|0|0|
|  |DATA|1|1|
|  |ENERGY |1|1|
|  |SPATIAL ARRANGEMENT|0|0|



### JUSTIFICATION


CONTROLLING UNIT TO POWER SUPPLY UNIT(DATA)-Data is received by the sensor which is connected to the power source. It will guide the robot through the control unit.

CONTROLLING UNIT TO MOVING UNIT(DATA)-When the data is given the parts involved in motion gets activated.

CONTROLLING UNIT TO POWER SUPPLY UNIT(ENERGY)-Without the energy we cannot activate control unit(Sensor).



### 3)MOVING UNIT


|MOVING UNIT||POWER SUPPLY|CONTROLLING UNIT|
|-----------|-|-----------|----------------|
||MATERAIAL|0|0|
||DATA|0|1|
||ENERGY|1|0|
||SPATIAL ARRANGEMENT|0|0|


### JUSTIFICATION

MOVING  UNIT TO CONTROLLING UNIT(DATA)-When the data is given the parts involved in motion gets activated.


MOVING UNIT TO POWER SUPPLY UNIT(ENERGY)-power supply unit is placed in the moving unit.






