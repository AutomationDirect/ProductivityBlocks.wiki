# Initialize P1 Modules

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Initialize_P1_Modules.PNG?raw=true)

-----
## Description
Run P1 Module initialization. 

----
## Usage
Use this block only when creating a program without the [P1 Program block](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-Program). This block initializes P1 modules, then prints which modules were initialized to the Serial Monitor.

----
## Notes
* If there are no P1 modules preset, or if the modules do not have power delivered to them, this block will loop continuously printing an error message to the Serial Monitor. Do not use this block if you are not using P1 Modules. 