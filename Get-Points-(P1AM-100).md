# Get Points

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/get_points.PNG?raw=true)

----
## Description
Simultaneously retrieve all input points from a P1 digital input module. The input points are all packed into the binary digits of an integer.

----
## Usage
Use the 'Slot' to select which P1 digital input module to retrieve input data from. The output of the 'Get Points' block is an integer whose binary digits are the values of the input points (starting with point 1). 

----
## Notes
* This block will only work with P1 digital input modules.
* Module initialization must be completed before using this block. See the [P1 Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-Program) and [Initialize P1 Modules](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Initialize-P1-Modules) blocks.