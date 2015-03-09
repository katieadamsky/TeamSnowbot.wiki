Welcome to the TeamSnowbot wiki! The following is a log of each revision made to the code, as well as the date it was created.

******************************************************************************************************************

V1_00
*2/26/15*

Original code created for the first performance test. The program was designed for the robot to start when a light turned on, and drive to the upper level using a combination of rotary encoding and RPS (Robot Positioning System) data to position it.



V1_10
*2/27/15*

Since the robot mechanism to support the RPS data had not been constructed yet, all functions and commands related to the RPS were removed. The start light function was debugged, and the threshold value for the start light was changed.



V1_11
*2/27/15*

Slight formatting adjustments were made to the display.


V1_20
*3/1/15*

Since an RPS platform was built on the robot, the RPS commands were added back in. Each encoder and the CdS cell were assigned to a different IO port.

V1_30
*3/2/15*
__SUCCESS__

This version is the one that finally completed the performance test. Each motor turned in the opposite direction, so the signs had to be switched on the right side motor commands. These same adjustments would have to be made to the RPS related commands, so they were commented out to accommodate the deadline, to be added back in at a later date. Also, a bug in the cds cell was fixed, changing the threshold value and changing it from a digital input pin to an analog one. 

V1_42
*3/2/15*

All backwards motor commands were fixed, and RPS was added back in. Sleeps in the RPS functions were made shorter to increase speed.

V1_50
*3/3/15*

The pulse lengths and coordinates of the RPS commands were updated to accommodate the higher-powered motors. 

*************************************************************************************************************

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

V3_00
*3/9/15*

Functions to move the salt bag were added in. One moves the robot to the salt bag, one scoops it up, and one puts it in the garage. The move_up_ramp function was modified to accommodate the robot starting from the salt bag's location to move up the ramp. The servo angles and measurements for movement were approximated, since the mechanism has not yet been constructed.