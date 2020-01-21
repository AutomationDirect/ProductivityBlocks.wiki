# P1 Module Configuration

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-04AD.PNG?raw=true)![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-AD.PNG?raw=true)

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-04THM.PNG?raw=true)![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-04RTD.PNG?raw=true)

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_P1-04NTC.PNG?raw=true)

-----
## Description
Configure the channels of a P1 analog input module.

----
## Usage
P1 analog input modules may be configured to the desired settings before using them to read analog input data. Depending on the module being configured, different module configuration blocks are used to manage the analog channel settings.

The parameters to the right of each configuration block are each to be filled with a single byte of data that corresponds to the desired setting. To choose the appropriate parameter values, please navigate to the page for your P1 Module in the P1AM Module documentation found [here](https://facts-engineering.github.io), then use the table labeled "Module Configuration Data".

----
## Notes
* In order to use these blocks, your [Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program) block must have 'Use P1 Modules' set to 'true'.

----
## Reference
For information on the P1 analog module settings, please see the P1AM documentation [here](https://facts-engineering.github.io). Each module has its own documentation for its configuration data.