# Function [Debug](mods/Debug.md).DebugRegComp

Compares two register snapshots

## Detail:

For comparing registers before/after function calls for regression tests


## Pass:

|location||description|
|:---|:---:|:---|
|`r14`|->|pre snapshot|
|`r15`|->|post snapshot|

## Return:

|location||description|
|:---|:---:|:---|
|`cf`|=|set if mismatch, clear if match|

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/DebugRegComp.dot.png)

## Functions called by DebugRegComp

* [DebugPrint](funcs/DebugPrint.md) - Prints a null-terminated string, handling special chars
* [DebugNewLine](funcs/DebugNewLine.md) - Puts the cursor on the next line
* [DebugPutChar](funcs/DebugPutChar.md) - Prints a character, handling special characters
* [DebugPrintHexD](funcs/DebugPrintHexD.md) - Prints a (32-bit) dword in hex
* [DebugPrintHexQ](funcs/DebugPrintHexQ.md) - Prints a (64-bit) qword in hex

## Functions that call DebugRegComp

* [BitmapTest](funcs/BitmapTest.md) - Runs regression tests of bitmap functions

