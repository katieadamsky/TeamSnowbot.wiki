*Version 7 is the version fine-tunes to help the robot prepare for the final competition. It includes time-outs in all the moving and RPS functions, and a new positioning and oil switch turning mechanism*

***

V7_00
*4/6/15*

Time-outs were added to all the moving, turning, and RPS functions. Modified time-outs were added to start_at_light and ram.

V7_10
*4/6/15*

CdS cell filter was adjusted, so threshold values were changed. A buzzer was added to the start_at_light to indicate when the robot was ready to respond to the light.

V7_20
*4/8/15*

Positioning values adjusted for speed and to minimize collisions. Oil pump switch code was finalized to allow it to hit the switch from either side. Servo angles for the pump switch were lowered. To turn the crank the full 360 degrees, the number of turns required on each course were measured, and added in to a switch case in crank().

V7_30
*4/10/15*

The robot now attains perfect runs most of the time, excluding mechanical malfunctions.