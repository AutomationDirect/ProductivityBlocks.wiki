# Read from SD

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Read_from_SD.PNG?raw=true)

-----
## Description
Seek to a position in a file on an SD card and read a specified amount of content. 

----
## Usage
The 'File' input specifies the name of the file to read from. The value of 'Seek' is the position in the file to begin reading from, and 'Length' specifies how many characters to read from that location. The 'CS' input specifies the chip select pin for the desired SD card.

----
## Notes
* The 'File' input must specify a file that exists on the SD card.
* The value of 'Seek' and 'Length' must be positive numbers.

----
## Reference
* For information regarding the SD card chip select, see [SDbegin](https://www.arduino.cc/en/Reference/SDbegin).
* This block uses the Arduino [SD](https://www.arduino.cc/en/Reference/SD) library.