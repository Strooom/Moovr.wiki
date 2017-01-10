CNC machines are powerful machines : motors running at high voltages / high currents (24V and more, 2A and more). Spindles of 700W or more, running on 230Vac.  
On the other hand, the uController is a fragile device : running at 3.3V - 120 MHz.  

Mooov thinks it is not a good practice to put all that on a single board. As there are plenty of good stepper-motor drivers, power supplies, solid-state relays, the CNC controller should just properly interface to those standard components.
Mooov drives opto-coupled stepper drivers and solid-state relays. It reads it's buttons and limit-switches from opto-coupled inputs.

## Stepper Motor Drivers
Dedicated motor drivers, based on Toshiba TB6600A are available at very low cost. They can be powered with 12, 24 or 36V and deliver up to 4A per motor winding. Microstepping ensures a very smooth movement. Maximum current and microstepping-mode can be selected with a set of DIP-switches.  
The interface towards the uController is opto-coupled and standardized (enable, step, dir), so at any time you can upgrade this part to something better (eg Servo Motors) without any changes to the overall architecture.  
![Stepper Motor Driver - TB6600A - Front](https://github.com/Strooom/Mooov/blob/master/Documentation/images/Stepper%20motor%20driver%20TB6600A%20-%20Front.png)
![Stepper Motor Driver - TB6600A - Back](https://github.com/Strooom/Mooov/blob/master/Documentation/images/Stepper%20motor%20driver%20TB6600A%20-%20Back.png)

## Limit Switches
Limit Switches indicate to the controller that the machine is trying to move beyond its limits. Reliable Limit Switches are not an easy thing : with its many powerfull motors moving all at the same time, a CNC is an electromagnetically noisy environment. The result is that the sensitive digital input of the controller may detect a false positive, ie. think that a limit switch is closed, while actually it is only an electromagnetic spike on one of the wires. The below scheme is one of the better ways to defend yourself against this. Use shielded wires if possible for maximum EMI resistance.

![Limit Switches](https://github.com/Strooom/Mooov/blob/master/Documentation/images/Limit%20Switches.png)
