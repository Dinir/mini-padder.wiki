Here are some issues I found that can be resolved by the user. 

# D-pad/stick I assigned moves weird. 

There’s a chance the assigned input is not actually seen by the computer as what it physically looks like.

Check the manual of the gamepad to see if the part supports switching the input it sends as. Typically there is a switch with Left Stick, D-Pad, Right Stick labeled, or a button combination to change the input of the d-pad/stick. 

# Analog sticks keep showing up although I didn’t intentionally move them.

The deadzone of the sticks in the mapping is not proper for the gamepad. 

Currently deadzone is assumed when you finish assigning inputs - while waiting your answer telling if it’s a gamepad or a joystick, it keeps tracking the most shifted value of both sticks, so try reassigning the inputs. 

If you skip assigning any stick axes, it will put `”nosticks”` on the mapping’s properties, which makes the renderer to entirely skip rendering sticks. 

These two features will be made available without needing to take the assignment process. 