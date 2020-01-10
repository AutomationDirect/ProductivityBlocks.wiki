# Read Inputs

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Read_Inputs_1.PNG?raw=true)

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Read_Inputs_2.PNG?raw=true)

-----
## Description
Read the 8-bit status of all inputs on a ['P1_HSC_Module'](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-HSC-Module) variable or read the 4-bit status of the four inputs of a ['P1_HSC_Channel'](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-HSC-Channel) variable.

----
## Usage
Used to read the input status bits (bitmapped in order) of a ['P1_HSC_Module'](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1-HSC-Module) variable. These blocks return an integer whose first 8 bits contain the status of the inputs. The value of 'HSC' specifies which module to read, and the value of 'Channel' specifies which channel.

**Bit mappings:**

**Read Inputs (HSC):**

| bit   | value    |
|-------|----------|
| bit 1 | status1A |
| bit 2 | status1B | 
| bit 3 | status1Z |
| bit 4 | statusIN |
| bit 5 | status2A |
| bit 6 | status2B |
| bit 7 | status2Z |
| bit 8 | status4IN |

**Read inputs (Channel):**

| bit | channel 1 | channel 2 |
|------------|-----------|-----------|  
| bit 1 | status1A | status2A |
| bit 2 | status1B | status2B |
| bit 3 | status1Z | status2Z |
| bit 4 | status3IN | status4IN |

----
## Notes
* These blocks may be used independently.
* The second block only reads the status of one 'Channel' while the first reads the status of both channels.

----
## Reference
* For the precise bit-mapping, see both functions titled 'readInputs' in the [P1AM-100 Library](https://github.com/facts-engineering/P1AM/blob/master/src/P1_HSC.cpp). 

