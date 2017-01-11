The motion instructions in the G-Code cannot be executed just like that, for the simple reason that they assume an infinite acceleration/deceleration. A real physical machine only has finite maximum acceleration, deceleration and speeds.  
Thus the job of the controller is to find the motion that is closest to the G-Code motion, but within the limitations of the machine.

Machine limitations are maximum acceleration, deceleration and speed. When exceeding these, stepper-motors may loose or skip steps, a fatal malfunction in an open-loop design.

Mooov can use **both** **second-order** (constant acceleration) or **third-order** (constant jerk) speed profile : constant jerk (mm/s^3), linear acceleration/deceleration (mm/s^2), second order speed (mm/s), third order distance (mm). This profile is a good compromise:  
* smooth movement  
* close to fastest possible movement  
* not too complex math, most of the calculations can be prepared out of the real-time part. The real-time part is feasible on the Cortex M4F

## Trajectory and Speed Calculations
Trajectories and Speed-profiles are prepared in a non-real-time part of the code. These calculations are done in double precision when needed to ensure minimizing rounding errors, maximizing accuracy.
Then the execution of the motion is done by real-time parts and here the math is single precision floating point, as this is supported in hardware.

## Is single-precision floating-point providing enough accuracy ?  
Imagine a 3000 mm long machine, with 0.01mm resolution. So this axis can have 300 000 'positions' or roughly 18 bits.
A single-precision float has 24-bits of resolution, so 6 bits of 'spare' resolution on top of our machine's needs.