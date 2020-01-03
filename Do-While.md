# Do While

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/do_while.png?raw=true)

-----
## Description
Runs a set of commands repeatedly while the 'condition' is 'true/HIGH'.

----
## Usage
Place a boolean value in the 'condition' and connect desired blocks under the 'commands' hook. These blocks will run in order repeatedly unless the value of the 'condition' becomes 'false/LOW'. The 'condition' is checked after each repeat. If the 'condition' is 'false/LOW', the program will exital the 'Do While' block. Placing a 'break' block inside the 'commands' will cause the program to exit the current 'Do While' block.

----
## Notes
* If the 'condition' of a 'Do While' block is always 'true/HIGH', the program cannot continue past the 'while' block without a 'break' block. Be sure to double check your 'condition' and use the 'break' block as needed.
