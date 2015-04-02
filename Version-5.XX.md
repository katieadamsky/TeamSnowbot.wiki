*All the major tasks of the robot have been added now. Version 5 allows a synthesis of all the objectives, including many new functions to position in between each.*

***

V5_00
*3/29/15*

New method for dropping the salt bag was coded. Positioning from garage to oil switch was refined, then perfected. A new method for pressing the buttons was coded as well, in the function ram(). 

V5_01
*3/29/15*

New threshold value for crank function cds cell.

V5_02
*3/30/15*

In crank(), a single equals sign was changed to a double equals sign, to fix the if statement, and allow the crank to turn in the right direction.

V5_10
*3/30/15*

Many positioning values in move_to_saltbag(), scoop(), position_to_buttons_final(), position_to_crank_final(), and move_to_garage() were adjusted. Because deposit_saltbag() doesn't quite get the bag inside the garage, the function poke() was added to nudge the saltbag in a little farther.

V5_20
*3/30/15*

Many more slight number adjustments.  saltholdingangle was decreased, the robot attempts to go up the ramp forwards in this version, and the distance travelled before the scoop drops was altered.

V5_21
*3/31/15*

Slightly changing distance and angle values while moving to saltbag, up ramp, and to crank enabled the robot to correctly position to all 3. Note: the addition of penny weights to the front of the chassis allows the robot to move up the ramp at 40 percent motor power.

V5_30
*3/31/15*

Modified many positioning values. Focused on positioning to crank, positioning to buttons, and garage. Many old versions of functions were eliminated to enhance readability.

V5_40
*4/1/15*

Robot was able to navigate the course fairly well, aside from getting stuck on the fence. Salt bag poke() moving distance was increased to make it more likely that it would make it into the garage.

V5_50
*4/1/15*

Angles positioning to buttons were further adjusted. move_down_ramp was modified to not always check y minus.

V5_60-80
*4/1/15*

Positioning from crank to buttons was fine-tuned. Positioning between the crank and going back down the ramp is effective. Adding weights to the front affected scoop()'s ability to move, so these values are no longer effective. A bug in crank() getting it stuck in a while loop was removed.

V5_90
*4/2/15*

An attempt to fix the inaccuracies in the RPS was added, calibrate_x and calibrate_y. The check_x/y_plus/minus were also modified to accommodate this change.