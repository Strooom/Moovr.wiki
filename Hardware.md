CNC machines are powerful machines : motors running at high voltages / high currents (24V and more, 2A and more). Spindles of 700W or more, running on 230Vac.  
On the other hand, the uController is a fragile device : running at 3.3V - 120 MHz.  

Mooov thinks it is not a good practice to put all that on a single board. As there are plenty of good stepper-motor drivers, power supplies, solid-state relays, the CNC controller should just properly interface to those standard components.
Mooov drives optop-coupled stepper drivers and solid-state relays. It reads it's buttons and limit-swtiches from opto-coupled inputs.
