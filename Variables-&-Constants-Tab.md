# Variables & Constants Tab

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/variablesandconstants.png)
## Data Types 
In ProductivityBlocks, there are six types:
* [**Integer**](https://www.arduino.cc/reference/en/language/variables/data-types/int/)
* [**Long**](https://www.arduino.cc/reference/en/language/variables/data-types/long/)
* [**Double**](https://www.arduino.cc/reference/en/language/variables/data-types/double/)
* [**Boolean**](https://www.arduino.cc/reference/en/language/variables/data-types/bool/)
* [**Character**](https://www.arduino.cc/reference/en/language/variables/data-types/char/)
* [**String**](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/)

For each type, there is a variable block (above left) and a constant block (above right). A variable block represents a variable in the program, and can have an editable name. Constants are unnamed values, but their value is editable.

Each type also has a shape associated with it. Variable and constant blocks may be used wherever there is a socket matching their shape:

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/variable_shape_example.PNG)

Variables are created automatically whenever a variable block with a new name is connected to the program.
Variables that are not set will have a default value (given below). To set the value of a variable, use one of the 'Set Variable' blocks:

![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Set_Integer_Variable.PNG)
![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Set_Long_Variable.PNG)
![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Set_Boolean_Variable.PNG)
![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Set_Character_Variable.PNG)
![](https://github.com/AutomationDirect/ProductivityBlocks/blob/master/images/Set_String_Variable.PNG)

## Default Values
Variables that are not set in the program will have default values:

* **Integer**: `0`
* **Long**: `0UL`
* **Double**: `0.0`
* **Boolean**: `false`
* **Character**: `' '`
* **String**: `""`

----
## Notes
* Variable blocks have a darker color than constant blocks.
* 