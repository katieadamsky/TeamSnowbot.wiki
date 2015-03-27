*Version 4 gives the robot the capability to turn the crank. Many functions for synthesizing the robots tasks into one cohesive run are added as well.*

***

V4_00
*3/23/15*

Position to crank function and skeleton for crank turning function were added. Crank turning function is pending experimental information regarding servo angle and mechanism. check_heading() was revised to account for the QR code being slightly tilted.

V4_10
*3/24/15*

Crank functions were modified with more precise measurements. The original move_up_ramp was added back in temporarily, for the upcoming performance test.

V4_20
*3/24/15*

RPS is fully operational!!!!! HUZZAH!!!!!!!! Robot accurately positions itself to the crank. blaze it.

V4_30
*3/24/15*

The robot can scoop the salt! HUZZZAH!!!!

V4_40
*3/25/15*

Functions to connect all the different tasks together began to be added in.
Note: in finalcountdown.cpp, a function was written to allow the robot to deliver a fun surprise ;) see also: darthvader.cpp

V4_50
*3/25/15*

More connectors were added. Some RPS commands were modified to change direction.

V4_60
*3/25/15*

Introducing drive_right_backwards and drive_left_backwards to the positioning functions. This enables easier turning when the robot is facing backwards, rather than having to worry about negative signs.

V4_70
*3/26/15*

Positioning was fine-tuned. Many alternative functions were added for trying different ways for the robot to move up the ramp without falling over.

V4_80

move_up_ramp_original1 was the final selection to move up the ramp. Small changes in threshold values for cds were made. Robot can reach crank, if it makes it up the ramp.

V4_90
*3/27/15*

The crank turned 90 degrees with this module. 