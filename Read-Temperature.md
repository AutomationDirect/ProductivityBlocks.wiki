# Read Temperature

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/read_temperature.png?raw=true)

-----
## Description
Retrieve the value of a temperature input point from a P1 analog temperature module.

----
## Usage
Use the 'Slot' to select which P1 analog temperature module to retrieve input data from. The 'Point' is the desired analog input point/channel of the P1 analog temperature module. This block returns the temperature value of the selected input point/channel.

----
## Notes
* This block will only work with P1 analog input modules.
* Module initialization must be completed before using this block. See the 'P1 Program' and 'Initialize P1 Modules' blocks.
* In order to read the temperature in the correct units, a P1 temperature module must be configured first. See 'P1 Module Config'.