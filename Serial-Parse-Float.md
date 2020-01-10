# Serial Parse Float

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Serial_Parse_Float.PNG?raw=true)

-----
## Description
Get the next valid floating point number in a serial buffer.

----
## Usage
Use the value of 'port' to select the port to read from. The block will return the first valid floating point number from a serial input buffer (unless it times out). The 'lookahead' specifies how to parse while the 'ignore' is a character to ignore in the parsing. For information on the 'lookahead' values, see [Serial.parseFloat](https://www.arduino.cc/reference/en/language/functions/communication/serial/parsefloat/).

----
## Notes
* If storing the output of this block in a variable, use the 'Double' variable type (see [Variables & Constants](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Variables-&-Constants-Tab))

----
## Reference
* For more information, please see [Serial.parseFloat](https://www.arduino.cc/reference/en/language/functions/communication/serial/parsefloat/).