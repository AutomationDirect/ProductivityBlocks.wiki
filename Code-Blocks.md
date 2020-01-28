# C++ Code Blocks

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/code_blocks.PNG?raw=true)

----
## Description
These blocks allow you to inject your own C++ code into your block program.

----
## Usage
Use the 'C++ Code Block' and 'C++ Code Line' blocks to write C++ code directly into your block program. When ProductivityBlocks generates code in the Arduino Sketch using the 'verify' or 'upload' buttons, these blocks will put the text they contain into the Sketch. 

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/code_block_usage.PNG)

The 'VAR' blocks above are used to reference variables that are created with C++ Code Blocks:

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/code_block_var_usage.PNG)

The 'C++ Declarations' block provides a way to place code blocks above the 'setup()' and 'loop()' functions in an Arduino Sketch. Only 'C++ Code Block' and 'C++ Code Line' can be placed here.

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/C++_Declarations.PNG)

## Using Arduino Tabs
The Arduino IDE allows you to add tabs to your Sketch. Since ProductivityBlocks writes text to the active tab, other tabs may be used to write code that can be used with Code Blocks:

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/tab1.PNG)

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/tab2.PNG)

----
## Notes
* C++ Code Blocks are intended for users who can program with C++ code. Users without programming experience are encouraged to learn basic C++ programming before using them.