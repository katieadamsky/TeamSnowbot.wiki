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

V3_20
*3/12/15*

Another attempt at fixing the positioning bugs, the robot will now start backwards and drive backwards into the salt bag to save it from the motion of turning. Several RPS commands were removed from move_up_ramp in an effort to simplify its motion.

V3_30
*3/12/15*

The move_forward functions were adjusted to set the motors to a negative percent, rather than making the encoders try to go a negative distance, which doesn't work. This should allow the robot to move normally. Headers were added to increase readability.

**************************************************************************************************************