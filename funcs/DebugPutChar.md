# Function [Debug](mods/Debug.md).DebugPutChar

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

* [ConsolePutChar](funcs/ConsolePutChar.md) - Writes a character, handling special characters
* [SerialPutChar](funcs/SerialPutChar.md) - Writes a character to the serial port, handling special characters

## Functions that call DebugPutChar

* [DebugPrint](funcs/DebugPrint.md) - Prints a null-terminated string, handling special chars
* [DebugNewLine](funcs/DebugNewLine.md) - Puts the cursor on the next line
* [DebugPutRaw](funcs/DebugPutRaw.md) - Prints a character, not handling special characters
* [DebugCoreDump](funcs/DebugCoreDump.md) - Dumps a block of memory to the screen in hex/ascii
* [DebugRegComp](funcs/DebugRegComp.md) - Compares two register snapshots
* [DebugPrintHex](funcs/DebugPrintHex.md) - Internally called by DebugPrintHex[B|W|D|Q]

