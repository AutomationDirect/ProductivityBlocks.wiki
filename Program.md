# Program

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/programblock.png?raw=true)

-----
## Description
Represents an Arduino sketch with [setup](https://www.arduino.cc/reference/en/language/structure/sketch/setup/) and [loop](https://www.arduino.cc/reference/en/language/structure/sketch/loop/) functions. Blocks placed under the 'setup' hook will complete their operations in the 'setup' phase of the Arduino program. Blocks placed under the 'loop' hook will run continuously during the 'loop' phase of the Arduino program.

----
## Notes
* There may only be one [Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program), [Loop](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Loop) or [P1 Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-Program) block in the ProductivityBlocks canvas. If there is more than one of these blocks in a ProductivityBlocks program, the 'verify' and 'upload' will fail until the extra blocks are removed.
* To use P1 modules with this 'Program' block, the modules must be initialized with the [Initialize P1 Modules](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Initialize-P1-Modules) block before the modules may be used.