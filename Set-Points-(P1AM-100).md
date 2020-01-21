# Set Points

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/set_points.PNG?raw=true)

-----
## Description
Simultaneously set all output points on a P1 digital output module. The desired set values of the points are contained in the binary digits of an integer. 

----
## Usage
Use the 'Slot' to select which P1 digital output module to set. The 'Value' is an integer whose binary digits will be written (in order) to the output points of the disired P1 digital ouput module.

----
## Notes
* This block will only work with P1 digital output modules.
* In order to use this block, your [Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program) block must have 'Use P1 Modules' set to 'true'.