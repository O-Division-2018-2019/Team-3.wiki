
## Problem definition
### Task 2.1:For the choosen need statement the problem definition is:
"To design a machine that is able to entertain the people with pleasent music,can switch between tunes swiftly. It should be safe to use by all age gaps. The budget of machine should not exceed Rs 5000/-.The machine should have dimensions of 1*1*1 ft.The machine should not exceed 5 Kg .The machine should be constructed in such a way that it is able to play the instrument for minimum 1 hr in single stretch. Play the beat as instructed by the user,gives light indication while shifting from one beat to another and also indicates on and off of the system ."

### Task 2.2:List the inputs,outputs of the system and represent the black box model:

|sl.no|Inputs|Outputs| 
|-----|------|-------|
|1.|Power supply(Energy)|Sound energy,mechanical energy|
|2.|Providing music|Sound|
|3.|Programming the musical notes|Mechanical work|

### Black box model:
![](https://user-images.githubusercontent.com/47130813/52916602-a656ba00-3307-11e9-8dbf-3e69a33b3e13.png)
### Task 2.3:The functions of the system:
1. The machine should have a light to indicate whether the machine is on or off-indication.
2. The machine should have more then one beat-playing beats.
3. The machine can change the speed of beats-speed changing.
4. Drumsticks are used to hit the instruments-movement of drumsticks
### Functional tree:

![](https://user-images.githubusercontent.com/47130955/52988869-fed0a900-3426-11e9-8037-c08ee02f0d33.png)

# Table Of User And System Interaction:
## 1.Turning on the system
|user action|machine response|
|-----------|---------------|
|connecting a power source|Device gets started.|
|                         |A light glows indicating that the device has started|
## 2.operation of the system
|user action |machine response|
|------------|----------------|
|connecting the bot with the input source|establishes a connection |
|                                         |gets ready to take and follow the command|
## 3.setting of tune
|user action|machine response|
|-----------|----------------|
|entering the codes of the tunes|receives the signal|
|                               |process and validate the signal|
## 4.playing the instrument
|user action|machine response|
|-----------|----------------|
|sends tune in form of signal|identifies the signal to be played|
|                             |according to the beats in the tune ,the bot will hit the the instruments with drumsticks |
|                            |melodious tunes is produced|

### Glass box representation:

![](https://user-images.githubusercontent.com/47130955/52987714-502a6980-3422-11e9-9033-b47b82b67ef9.png)


### Task 2.4:Complete the morphological chart by exploring the other alternative means of acheiving the functions.
|sl.no|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|-----|--------|------|------|------|------|
|1.|Indication|LED bulb|Incandescent bulb|halogen bulb|-|
|2.|Playing beats|DC motor|Servo motor|Stepper motor|-|
|3.|Speed of beats|BLDC motor|Servo motor|Stepper motor|-|
|4.|Movement of drumsticks|CAM mechanism|Spring and String|Coded servo motor|electromagnetic induction| 

