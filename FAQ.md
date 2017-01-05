**Q1**: Does Mooov run on an Arduino ? 
 
**A**: Yes it could, but the amount of RAM (2K) is too small to have decent buffer sizes. The amount of CPU-cycles, and the 8-bit architecture of the At328 controller are insufficient to achieve the high motion speeds that you want. If you want a CNC controller running on an Arduino, go to GRBL. It's about the best you can get on an Arduino.
***
**Q2**: Why the Teensy 3.5 ?

**A**: In fact Mooov should not just run on 1 specific uController. Most of its code will be hardware independent. Yet for real-time performance you need interrupts, timers. Furthermore the controller communicates via some interfaces that most likely have some hardware support (serial, USB, SD-card). As a first target we selected the Teensy 3.5 because of the following:  
* powerful Cortex M4F processor, with hardware floating point. Extensive set of peripherals : timers, communications, etc.  
* a high quality design at a fair price  
* easy to program via de Arduino IDE  

***
**Q3**: Is Mooov open software ?

**A**: Yes, it is open source, all the source code is on Github. The license is a [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/3.0/).
But there is more to open software than just publishing the source code... We intend to properly document the internals of Mooov so everyone can easily gain a deep understanding of how it works. This should lead to spending less time in answering questions about it, as well as an easy access for the DIY-CNC community to participate.
Finally the CC license is 'NC' which boils down to 'fair share' : if you are making a profit by selling something that contains Mooov, you should get an agreement on that fair share first.
***
