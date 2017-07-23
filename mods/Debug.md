# Module Debug

Useful routines for debugging

## Detail:

Can print out to the console or the serial port if DEBUG_CONSOLE and
DEBUG_SERIAL macros are set to 1, respectively.


## Callgraph:

![Callgraph](mods/Debug.dot.png)

## Public Functions:

* [DebugInit](funcs/DebugInit.md) - Sets up debug printing and sets up the breakpoint handler
* [DebugPrint](funcs/DebugPrint.md) - Prints a null-terminated string, handling special chars
* [DebugNewLine](funcs/DebugNewLine.md) - Puts the cursor on the next line
* [DebugClrScr](funcs/DebugClrScr.md) - Clears the screen and resets the cursor (if using console debugging)
* [DebugPutChar](funcs/DebugPutChar.md) - Prints a character, handling special characters
* [DebugPutRaw](funcs/DebugPutRaw.md) - Prints a character, not handling special characters
* [DebugPrintHexB](funcs/DebugPrintHexB.md) - Prints a (8-bit) byte in hex
* [DebugPrintHexW](funcs/DebugPrintHexW.md) - Prints a (16-bit) word in hex
* [DebugPrintHexD](funcs/DebugPrintHexD.md) - Prints a (32-bit) dword in hex
* [DebugPrintHexQ](funcs/DebugPrintHexQ.md) - Prints a (64-bit) qword in hex
* [DebugPrintBinB](funcs/DebugPrintBinB.md) - Prints a (8-bit) byte in binary
* [DebugPrintBinW](funcs/DebugPrintBinW.md) - Prints a (16-bit) word in binary
* [DebugPrintBinD](funcs/DebugPrintBinD.md) - Prints a (32-bit) dword in binary
* [DebugPrintBinQ](funcs/DebugPrintBinQ.md) - Prints a (64-bit) qword in binary
* [DebugCoreDump](funcs/DebugCoreDump.md) - Dumps a block of memory to the screen in hex/ascii
* [DebugMotherfuck](funcs/DebugMotherfuck.md) - I AM A MOTHERFUCKER
* [DebugRegComp](funcs/DebugRegComp.md) - Compares two register snapshots

## Modules called by Debug

* [Console](mods/Console.md) - Console output for out-of-band debugging
* [Serial](mods/Serial.md) - Serial port output for out-of-band debugging

## Modules that call Debug

* Bitmap - Routines for managing bitmaps used for allocation
* Entry - 

