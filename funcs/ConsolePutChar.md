# Function [Console](mods/Console.md).ConsolePutChar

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

* [ConsoleScroll](funcs/ConsoleScroll.md) - Scrolls the console output by one line
* [ConsoleUpdateCursor](funcs/ConsoleUpdateCursor.md) - Updates the blinky hardware cursor

## Functions that call ConsolePutChar

* [DebugPutChar](funcs/DebugPutChar.md) - Prints a character, handling special characters

