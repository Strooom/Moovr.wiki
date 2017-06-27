## Limit Switches
Limit Switches indicate to the controller that (one or more of the Axis of) the machine is trying to move beyond its limits. As an axis has two ends, you (may) need two limit-switches per axis. If it is not important to know in which direction the axis exceeds its limits, those two switches may be connected 'in parallel' (logical OR), reducing the number of inputs to the controller.

### Homing
Limit switches (or a set of similar extra switches) have another important use : Homing of the machine. As most machines have an open-loop control, and no absolute position feedback, at time of powering on, the Controller has no idea where all the axis are. In order to find out where the axis are, the Controller will 'slowly' move all the axis, one-by-one until a limit switch triggers. Then the Controller will set it's **Machine Coordinates** to zero.

This movement is typically done 'slowly' because the axis has limited travel beyond the limit switch (so-called 'post-travel'), and at the same time the axis has a limited maximum deceleration (it cannot stop 'immediately'). So the speed has to be reduced in order to allow the axis to stop within the travel distance beyond the closed limit switch. Otherwise the axis or limit-switch may be damaged.

Homing can easily be observed in devices such as printers, scanners, etc.

### Accurate Homing
Homing sets the absolute Machine Coordinates, and all later movements of the machine will be relative to that Machine Coordinates Origin, it is important that this position is found with good **repeatability**: if the production of an item requires several operations, (eg milling, drilling, ...) and in-between those different operations the machine is homed (eg. because you powered it down to safely replace a tool), it is important that the found Machine Coordinates Origin is the same physical position after every homing cycle.

This requires that the limit switches used for homing to open and close at exactly the same physical position. 
Some examples of this repeatability:
* mechanical microswitch Honeywell V7-1S10D8 : 0.05 - 0.25 mm (https://sensing.honeywell.com/honeywell-sensing-micro-switch-v7-basic-product-sheet-004987-3-en.pdf)
* optical Omron EE-SX-670 : 0.04 mm (https://sensing.honeywell.com/honeywell-sensing-micro-switch-v7-basic-product-sheet-004987-3-en.pdf)


### Reliable Limit Switches
 Reliable Limit Switches are not an easy thing : with its many powerfull motors moving all at the same time, a CNC is an electromagnetically noisy environment. The result is that the sensitive digital input of the controller may detect a false positive, ie. think that a limit switch is closed, while actually it is only an electromagnetic spike on one of the wires. The below scheme is one of the better ways to defend yourself against this. Use shielded wires if possible for maximum EMI resistance.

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