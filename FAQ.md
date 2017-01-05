**Q1**: Does Mooov run on an Arduino ? 
 
**A**: Yes it could, but the amount of RAM (2K) is too small to have decent buffer sizes. The amount of CPU-cycles, and the 8-bit architecture of the At328 controller are insufficient to achieve the high motion speeds that you want. If you want a CNC controller running on an Arduino, go to GRBL. It's about the best you can get on an Arduino
***
**Q2**: Why the Teensy 3.5 ?
***
**Q3**: Is Mooov open software ?

**A**: Yes, it is open source, all the source code is on Github. The license is a [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/3.0/).
***
