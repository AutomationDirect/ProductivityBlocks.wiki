### Welcome to the ProductivityBlocks Wiki!

Here you will find documentation for the ProductivityBlocks tool, and for the blocks found in the program. Each block has a page with a description and a summary of the block's usage. Use the navigation pane on the right to find the information you need. Below is a quick introduction to the software.

----
# Getting Started

ProductivityBlocks is a graphical block programming tool that writes c++ code to the Arduino editor. 

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/startscreen.png)

Each block represents a piece of a program that will run on Arduino CPUs.

----

## Making a Program
To create a program, use the tabs on the left side of the application to select a block category: 

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/selecttab.png)

Then click and drag the desired block into the main canvas: 

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/placeblock.png)

Blocks snap into place when dragged close enough to a connector with the right shape.
To remove a block from your program, drag it over the tabs on the left of the screen and release.

----

## Loading a Program
Once a block program has been created, click the 'Verify' button to check the generated c++ code:

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/verify.png)

When the program is ready, use the 'Upload' button to push the program to a connected Arduino board.

----

## Block Programming Basics
There are a few special blocks called [Program Blocks](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program-Tab) that represent an entire program:

**Loop**

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/loopblock.png)

**Program**

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/programblock.png)

**P1 Program**

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/p1_programblock.png)

After placing one of these blocks on the main canvas, the rest of the program can be created by snapping other blocks onto its connectors. Blocks that are not attached to them will not generate any text.

Note that block programs must only have one of these special blocks in the main canvas, otherwise it will not be able to 'verify' or 'upload'. 

## Block Types

There are four different kinds of blocks:

### 1. Program Blocks: 
Contain the c++ program to be loaded onto an Arduino board (as described above).

 ![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/p1_programblock.png) ![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/programblock.png)

**CAUTION:** 
If you are not using P1 modules, the [P1 Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/P1%20Program) block (above left) will not run. Use the [Program](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Program) block (above right) if you are not using P1 modules.

### 2. Command Blocks:
Processes to be done in the program.

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/digitalwrite_1.png) ![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/monitorprintscreen.png)

### 3. Function Blocks:
Processes that return a value to be used in the program.

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/digitalread_1.png) ![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/analogread_1.png)

### 4. Data Blocks:
Variables and constants.

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/integerconstant.png) ![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/booleanconstant.png) ![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/characterconstant.png) ![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/stringvariable.png)

## Data Types

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/variablesandconstants.png)

There are 5 different basic data types in ProductivityBlocks. Each type has a variable block and a constant block to go with it. For more information on variables and constants, see the [Variables & Constants](https://github.com/AutomationDirect/ProductivityBlocks/wiki/Variables-&-Constants-Tab) page.

## Usage Notes:
* When selecting the 'verify' or 'upload' buttons, ProductivityBlocks will write text to the active tab in the [Arduino IDE](https://www.arduino.cc/en/Software/Main).
* When using multiple instances of the Arduino IDE (having multiple windows open), please note that each window may have a separate instance of ProductivityBlocks running with it. Take note of this when you open ProductivityBlocks for each Arduino IDE window so that you can keep track of this pairing.

**Useful Links:**

* [Arduino](https://www.arduino.cc)

* [Arduino Language Reference](https://www.arduino.cc/reference/en/)

* [P1AM-100 C++ Library](https://github.com/facts-engineering/P1AM)

* [P1AM-100 Module Documentation](https://facts-engineering.github.io/)