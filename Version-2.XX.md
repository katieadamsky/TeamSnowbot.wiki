*Version 2 contains additional software to press the buttons in the correct order, by interpreting the RPS signals and processing the information to determine the button sequence.*

V2_00
*3/4/15*

Several functions to press the buttons were added in, using fake values, since this cannot be determined experimentally until the robot's mechanism is built. A new positioning function was added to move the robot to the top of the ramp, then to the buttons. 

V2_10
*3/4/15*

The servo min and max were experimentally determined. Positioning was changed to use the move_up_ramp function first, then the position_to_buttons from the top of the ramp.

V2_11
*3/4/15*

Coordinate values and distances were adjusted for clearing obstacles.

V2_20
*3/4/15*

Values were further adjusted.

V2_30
*3/6/15*
__SUCCESS__

A bug involving positioning was fixed. The method of pressing the buttons was adjusted to have the robot simply ram the wall.

V2_40
*3/7/15*

The bug in the check_heading function causing the robot to spin in circles was fixed. A decision structure was added in to decide when to press each button.

V2_50
*3/8/15*

The robot was given more space in front of the wall to adjust its servo. More information was printed to the screen for debugging purposes.

V2_60
*3/8/15*

The button pressing code was modified again to more correctly position the robot.

************************************************************************************************************
