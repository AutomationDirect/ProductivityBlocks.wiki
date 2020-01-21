# Configure Watchdog

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_Watchdog.PNG?raw=true)

-----
## Description
Set the watchdog mode and the number of milliseconds before the watchdog times out.

----
## Usage
The 'msec' socket sets the number of milliseconds before watchdog timeout. The value of 'Toggle' sets the mode of the watchdog feature: 

false -> watchdog timeout will stop CPU until power cycle.

true -> watchdog timeout will reset the CPU.

----
## Notes
* In order to use this block, your [Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program) block must have 'Use P1 Modules' set to 'true'.