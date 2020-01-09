# Append to SD

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Append_to_SD.PNG?raw=true)

-----
## Description
Append text to a file on an SD card. The file will be created if it does not already exist. 

----
## Usage
The 'File' input specifies the name of the file to append to. 'Data' is the string data to append. The 'CS' input specifies the chip select pin for the desired SD card. The boolean attached to 'new line' decides whether the file append operation will place a new line character at the end.

----
## Reference
* For information regarding the SD card chip select, see [SDbegin](https://www.arduino.cc/en/Reference/SDbegin).
* This block uses the Arduino [SD](https://www.arduino.cc/en/Reference/SD) library.