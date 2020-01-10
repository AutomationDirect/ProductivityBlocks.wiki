# Configure Channels

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_Channels_1.PNG?raw=true)

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Configure_Channels_2.PNG?raw=true)

-----
## Description
Configure the channels of a ['P1_HSC_Module'](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-HSC-Module) object variable.

----
## Usage
Used to initialize the channels of a physical [P1-02HSC module](https://www.automationdirect.com/adc/shopping/catalog/programmable_controllers/productivity_series_controllers/productivity1000_(stackable_micro_plc)/specialty_modules/p1-02hsc). Place the desired 'P1_HSC_Module' variable in the 'HSC' input to specify which module to configure. If you have created ['P1_HSC_Channel'](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-HSC-Channel) variables, you may place them in the 'Chan 1' or 'Chan 2' inputs to assign them to the desired 'P1_HSC_Module' variable.

----
## Notes
* If the channels of a 'P1_HSC_Module' variable have already been configured using [Get Channel](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Get-Channel), then the first 'Configure Channels' may be used.
