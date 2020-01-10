# P1 Program

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/p1_programblock.png?raw=true)

-----
## Description
Represents an Arduino sketch with [setup](https://www.arduino.cc/reference/en/language/structure/sketch/setup/) and [loop](https://www.arduino.cc/reference/en/language/structure/sketch/loop/) functions that also uses the P1AM library. Blocks placed under the 'setup' hook will complete their operations in the 'setup' phase of the Arduino program. Blocks placed under the 'loop' hook will run continuously during the 'loop' phase of the Arduino program. This block generates an Arduino program that will attempt to discover P1 Modules during the 'setup' phase.

----
## Notes
* There may only be one [Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program), [Loop](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Loop) or [P1 Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-Program) block in the ProductivityBlocks canvas. If there is more than one of these blocks in a ProductivityBlocks program, the 'verify' and 'upload' will fail until the extra blocks are removed.

* This block will automatically initialize P1 modules. If there are no P1 Modules connected, or if there is no power delivered to the modules, the program will not continue past the initialization. To create a program with no P1 modules, use the [Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program) block.