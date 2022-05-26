# Useless machine with multiple switches
### Source : Youtube 
Source link : [M. S. Useless machine ](https://www.google.com/imgres?imgurl=https%3A%2F%2Fi.ytimg.com%2Fvi%2FNqk_nWAjBus%2Fmaxresdefault.jpg&imgrefurl=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNqk_nWAjBus&tbnid=TxWA9VymPqis7M&vet=12ahUKEwik1v_N9v33AhVUKbcAHQSaBEkQMygAegUIARCxAQ..i&docid=jW0NizpdN16M5M&w=1280&h=720&q=useless%20machine%20multiple%20switches&ved=2ahUKEwik1v_N9v33AhVUKbcAHQSaBEkQMygAegUIARCxAQ)

Source of components : [For components](https://www.instructables.com/Arduino-Most-Useless-Machine-Ever-project/)

## Components  : 
* wooden jewelry box (you can get these at your local craft store for less than $5)
*  Arduino UNO
*  10k ohm resistor
*  small SPDT switches
*  servo motor
*  wires
*  9v battery
*  popsicle sticks
*  wood glue
*  some 0.5" x 0.5 " wooden rod
*  old coax cable
*  2 pcs of small hinges



![image](https://user-images.githubusercontent.com/105150965/170573360-64dce729-b55b-499f-8b81-70a923dc9988.png)



## Mechanism : 
The Arduino "listens" to the state of the switch and actuates the servo when the switch is activated.

In the OFF state, the Arduino sends the servo to the reset position (box lid closed). When a user flips the switch to ON, the Arduino sends a signal to the servo and actuates a finger to push the switch to the OFF state. This repeats for all the switches.