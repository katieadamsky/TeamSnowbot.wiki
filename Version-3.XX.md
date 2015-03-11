*Version 3 enables the robot to pick up the salt bag, drive it into the garage, and safely deposit it.*
***

V3_00
*3/9/15*

Functions to move the salt bag were added in. One moves the robot to the salt bag, one scoops it up, and one puts it in the garage. The move_up_ramp function was modified to accommodate the robot starting from the salt bag's location to move up the ramp. The servo angles and measurements for movement were approximated, since the mechanism has not yet been constructed.

V3_10
*3/11/15*

The wrong RPS functions and turning functions were used while the robot was moving backwards, so each one was flipped.

V3_11
*3/11/15*

The tolerances for the 0 degree case of check_heading were returned to 2.

****************************************************************************************************************