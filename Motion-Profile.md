The motion instructions in the G-Code cannot be executed just like that, for the simple reason that they assume an infinite acceleration/deceleration. A real physical machine only has finite maximum acceleration, deceleration and speeds.  
Thus the job of the controller is to find the motion that is closest to the G-Code motion, but within the limitations of the machine.

Machine limitations are maximum acceleration, deceleration and speed. When exceeding these, stepper-motors may loose or skip steps, a fatal malfunction in an open-loop design.

Mooov uses a so-called third-order speed profile : constant jerk (mm/s^3), linear acceleration/deceleration (mm/s^2), second order speed (mm/s), third order distance (mm). This profile is a good compromise:  
* smooth movement  
* close to fastest possible movement  
* not too complex math, most of the calculations can be prepared out of the real-time part. The real-time part is feasible on the Cortex M4F  