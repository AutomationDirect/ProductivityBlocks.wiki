# P1 HSC Channel

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/P1_HSC_Channel.PNG?raw=true)

-----
## Description
Create a new 'P1_HSC_Channel' object at a given slot.

----
## Usage
Used to create and initialize a ['P1_HSC_Channel'](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-HSC-Channel) object using 'slot' to indicate the slot number. The value of 'Channel' will be a new named variable containing a ['P1_HSC_Channel'](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-HSC-Channel) object. Use 'channel' to specify which channel of the module being created. Use the rest of the arguments to specify the configuration of the channel.

----
## Notes
* A 'P1_HSC_Channel' is a special data type in ProductivityBlocks with a unique shape.
* Each 'P1_HSC_Channel' variable is used to program a physical [P1-02HSC module](https://www.automationdirect.com/adc/shopping/catalog/programmable_controllers/productivity_series_controllers/productivity1000_(stackable_micro_plc)/specialty_modules/p1-02hsc) using the P1AM-100 CPU.
* Before using a 'P1_HSC_Channel' variable to configure or read a P1-02HSC module, use [Configure Channels](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Configure-Channels).
