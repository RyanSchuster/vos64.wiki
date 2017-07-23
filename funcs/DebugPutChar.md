# Function [Debug](Debug).DebugPutChar

Prints a character, handling special characters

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

![Callgraph](funcs/DebugPutChar.dot.png)

## Functions called by DebugPutChar

* [ConsolePutChar](ConsolePutChar) - Writes a character, handling special characters
* [SerialPutChar](SerialPutChar) - Writes a character to the serial port, handling special characters

## Functions that call DebugPutChar

* [DebugPrint](DebugPrint) - Prints a null-terminated string, handling special chars
* [DebugNewLine](DebugNewLine) - Puts the cursor on the next line
* [DebugPutRaw](DebugPutRaw) - Prints a character, not handling special characters
* [DebugCoreDump](DebugCoreDump) - Dumps a block of memory to the screen in hex/ascii
* [DebugRegComp](DebugRegComp) - Compares two register snapshots
* [DebugPrintHex](DebugPrintHex) - Internally called by DebugPrintHex[B|W|D|Q]

