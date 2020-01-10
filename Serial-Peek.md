# Serial Peek

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Serial_Peek.PNG?raw=true)

-----
## Description
Peek to see the next byte of data available from a serial port.

----
## Usage
Use the value of 'port' to select the port to read from. The block will return the first byte of incoming serial data if that data is available, but it will not remove this byte from the serial buffer. This makes it possible to check and handle the next byte of data before storing its value with the [Read](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Serial-Read) block.

----
## Reference
* For information regarding settings for a serial port, please see [Serial.peek](https://www.arduino.cc/reference/en/language/functions/communication/serial/peek/).