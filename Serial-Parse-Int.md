# Serial Parse Int

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Serial_Parse_Int.PNG?raw=true)

-----
## Description
Get the next valid integer in a serial buffer.

----
## Usage
Use the value of 'port' to select the port to read from. The block will return the first valid integer from a serial input buffer (unless it times out). The 'lookahead' specifies how to parse while the 'ignore' is a character to ignore in the parsing. For information on the 'lookahead' values, see the link below.

----
## Reference
* For more information, please see [Serial.parseInt](https://www.arduino.cc/reference/en/language/functions/communication/serial/parseint/).