## Limit Switches
Limit Switches indicate to the controller that the machine is trying to move beyond its limits. Reliable Limit Switches are not an easy thing : with its many powerfull motors moving all at the same time, a CNC is an electromagnetically noisy environment. The result is that the sensitive digital input of the controller may detect a false positive, ie. think that a limit switch is closed, while actually it is only an electromagnetic spike on one of the wires. The below scheme is one of the better ways to defend yourself against this. Use shielded wires if possible for maximum EMI resistance.

After experimenting with lots of limit-switch setups, I can recommend the following:
* Keep the cables from the switches as short as possible: this implicates to have the triggering 'finger' moving, and the switch itself stationary: 
    * For the Z-axis : have two 'fingers' moving up/down with the Z-axis, and have the switch(es) itself fixed on the XY gantry.
    * For the X/Y-axis : have the finger on the gantry, and the switch on the base of the machine.
* Optical switches such as OMRON's EE-SX-670 family have interesting advantages : 
    * They can be used with 5 to 24 Vdc
    * They can provide Normal Closed (NC) or Normal Open (NO) signal, so no need to invert the signal further down the processing.
    * They provide an optical indication of their state
    * They have very accurate opening/closing position, so they will provide accurate homing.
One disadvantage is that they may give a false trigger due to dust or chips, so they may need regular cleaning.

![Limit Switches](https://github.com/Strooom/Mooov/blob/master/Documentation/images/Limit%20Switches.png)