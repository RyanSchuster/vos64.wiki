# Function [Debug](Debug).DebugRegComp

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

* [DebugPrint](DebugPrint) - Prints a null-terminated string, handling special chars
* [DebugNewLine](DebugNewLine) - Puts the cursor on the next line
* [DebugPutChar](DebugPutChar) - Prints a character, handling special characters
* [DebugPrintHexD](DebugPrintHexD) - Prints a (32-bit) dword in hex
* [DebugPrintHexQ](DebugPrintHexQ) - Prints a (64-bit) qword in hex

## Functions that call DebugRegComp

* [BitmapTest](BitmapTest) - Runs regression tests of bitmap functions

