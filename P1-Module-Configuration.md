# P1 Module Configuration

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-04AD.PNG?raw=true)![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-AD.PNG?raw=true)

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-04THM.PNG?raw=true)![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-04RTD.PNG?raw=true)

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-04NTC.PNG?raw=true)

-----
## Description
Configure the settings of a P1 analog input module.

----
## Usage
P1 analog input modules may be configured to the desired settings before using them to read analog input data. Depending on the module being configured, different module configuration blocks are used to manage the analog channel settings.

The parameters to the right of each configuration block are each to be filled with a single byte of data that corresponds to the desired setting. To configure a module, simply select the desired values from the drop down menus:

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_Drop_Down.PNG?raw=true)

----
## Notes
* In order to use these blocks, your [Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program) block must have 'Use P1 Modules' set to 'true'.
* These Blocks should be used in the 'setup' portion of your program.
* Module Configuration Blocks (pictured above) should be used once for each analog input module in your program.
* The P1-08ADL-1, P1-08ADL-2, P1-04ADL-1 and P1-04ADL-2 are all configured with the 'Configure P1-AD' block.

----
## Reference
For more information on the P1 analog module settings, see the P1AM documentation [here](https://facts-engineering.github.io). Each module has its own documentation for its configuration data.