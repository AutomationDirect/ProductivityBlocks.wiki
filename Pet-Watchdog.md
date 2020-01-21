# Pet Watchdog

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Pet_Watchdog.PNG?raw=true)

-----
## Description
"Pet" the "watchdog" to reset the watchdog timer.

----
## Usage
"petting" the watchdog will reset the watchdog timer. If the "watchdog" is not "pet" before the timer reached the timeout time, the watchdog will trigger and reset/halt the P1AM-CPU depending on the setting given by the 'Configure Watchdog' block.

----
## Notes
* The watchdog is an advanced feature and is not recommended for new users.
* In order to use this block, your [Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program) block must have 'Use P1 Modules' set to 'true'.