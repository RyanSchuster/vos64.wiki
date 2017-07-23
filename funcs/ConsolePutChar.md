# Function [Console](Console).ConsolePutChar

Writes a character, handling special characters

## Detail:

Handles CR, LF, and TAB


## Pass:

|location||description|
|:---|:---:|:---|
|`al`|=|character to print|

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/ConsolePutChar.dot.png)

## Functions called by ConsolePutChar

* [ConsoleScroll](ConsoleScroll) - Scrolls the console output by one line
* [ConsoleUpdateCursor](ConsoleUpdateCursor) - Updates the blinky hardware cursor

## Functions that call ConsolePutChar

* [DebugPutChar](DebugPutChar) - Prints a character, handling special characters

