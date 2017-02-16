**Q1**: Does Mooov run on an Arduino ? 
 
**A**: Yes it could, but the amount of RAM (2K) is too small to have decent buffer sizes. The amount of CPU-cycles, and the 8-bit architecture of the At328 controller are insufficient to achieve the high motion speeds that you want. If you want a CNC controller running on an Arduino, go to GRBL. It's about the best you can get on an Arduino.
***
**Q2**: Why the Teensy 3.5 ?

**A**: In fact Mooov should not just run on 1 specific uController. Most of its code will be hardware independent. Yet for real-time performance you need interrupts, timers. Furthermore the controller communicates via some interfaces that most likely have some hardware support (serial, USB, SD-card). As a first target we selected the Teensy 3.5 because of the following:  
* powerful Cortex M4F processor, with hardware floating point. Extensive set of peripherals : timers, communications, etc.  
* a high quality design at a fair price  
* easy to program via the Arduino IDE  

***
**Q3**: Is Mooov open software ?

**A**: It depends on how you define 'open'...  
* All the source code is on Github.  
* The license is a [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/3.0/).  

But there is more to open software than just publishing the source code... We intend to properly document the internals of Mooov so everyone can easily gain a deep understanding of how it works. This should lead to an easier entry to participate and thus more people contributing to it.
Finally the CC license is 'NC' which boils down to 'fair share' : if you are making a profit by selling something that contains Mooov, you should get an agreement on that fair share first.
***
**Q4**: Why are you doing another CNC controller, we already have GRBL, SmoothieWare, TinyG, linuxCNC..

**A**: The simple reason is that the above solutions do not deliver what I want. Some of them are also a very large amount of code to go through. If you want to hack them, you're either in for a long learning curve, or you build something on top of a black box of other's people software. I don't like that.
An exception is GRBL which is quite minimalist and doing almost what I need. However it is really squeezed into its Arduino hardware. It has been ported to other HW (with more resources) but I decided it was better to learn from its legacy but still rewrite some parts from scratch.
***
