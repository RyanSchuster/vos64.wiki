# Module Debug

Useful routines for debugging

## Detail:

Can print out to the console or the serial port if DEBUG_CONSOLE and
DEBUG_SERIAL macros are set to 1, respectively.


## Callgraph:

![Callgraph](mods/Debug.dot.png)

## Public Functions:

* [DebugInit](DebugInit) - Sets up debug printing and sets up the breakpoint handler
* [DebugPrint](DebugPrint) - Prints a null-terminated string, handling special chars
* [DebugNewLine](DebugNewLine) - Puts the cursor on the next line
* [DebugClrScr](DebugClrScr) - Clears the screen and resets the cursor (if using console debugging)
* [DebugPutChar](DebugPutChar) - Prints a character, handling special characters
* [DebugPutRaw](DebugPutRaw) - Prints a character, not handling special characters
* [DebugPrintHexB](DebugPrintHexB) - Prints a (8-bit) byte in hex
* [DebugPrintHexW](DebugPrintHexW) - Prints a (16-bit) word in hex
* [DebugPrintHexD](DebugPrintHexD) - Prints a (32-bit) dword in hex
* [DebugPrintHexQ](DebugPrintHexQ) - Prints a (64-bit) qword in hex
* [DebugPrintBinB](DebugPrintBinB) - Prints a (8-bit) byte in binary
* [DebugPrintBinW](DebugPrintBinW) - Prints a (16-bit) word in binary
* [DebugPrintBinD](DebugPrintBinD) - Prints a (32-bit) dword in binary
* [DebugPrintBinQ](DebugPrintBinQ) - Prints a (64-bit) qword in binary
* [DebugCoreDump](DebugCoreDump) - Dumps a block of memory to the screen in hex/ascii
* [DebugMotherfuck](DebugMotherfuck) - I AM A MOTHERFUCKER
* [DebugRegComp](DebugRegComp) - Compares two register snapshots

## Modules called by Debug

* [Console](Console) - Console output for out-of-band debugging
* [Serial](Serial) - Serial port output for out-of-band debugging

## Modules that call Debug

* Bitmap - Routines for managing bitmaps used for allocation
* Entry - 

