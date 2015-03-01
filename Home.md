Welcome to the TeamSnowbot wiki! The following is a log of each revision made to the code, as well as the date it was created.

******************************************************************************************************************

V1_00
2/26/15

Original code created for the first performance test. The program was designed for the robot to start when a light turned on, and drive to the upper level using a combination of rotary encoding and RPS (Robot Positioning System) data to position it.



V1_10
2/27/15

Since the robot mechanism to support the RPS data had not been constructed yet, all functions and commands related to the RPS were removed. The start light function was debugged, and the threshold value for the start light was changed.



V1_11
2/27/15

Slight formatting adjustments were made to the display.


V1_20
3/1/15

Since an RPS platform was built on the robot, the RPS commands were added back in. Each encoder and the CdS cell were assigned to a different IO port