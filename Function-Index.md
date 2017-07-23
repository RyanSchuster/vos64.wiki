# Function Index

![Full Callgraph](func_index_graph.dot.png)

* Module [Bitmap](mods/Bitmap.md) - Routines for managing bitmaps used for allocation:
  * [BitmapBitSet](funcs/BitmapBitSet.md) - Sets a bit in a bitmap
  * [BitmapBitClear](funcs/BitmapBitClear.md) - Clears a bit in a bitmap
  * [BitmapBitFind](funcs/BitmapBitFind.md) - Finds the first clear bit in a bitmap
  * [BitmapRangeSet](funcs/BitmapRangeSet.md) - Sets a block of bits in a bitmap
  * [BitmapRangeClear](funcs/BitmapRangeClear.md) - Clears a block of bits in a bitmap
  * [BitmapRangeFind](funcs/BitmapRangeFind.md) - Finds the first block of clear bits in a bitmap
  * [BitmapTest](funcs/BitmapTest.md) - Runs regression tests of bitmap functions
* Module [Console](mods/Console.md) - Console output for out-of-band debugging:
  * [ConsoleInit](funcs/ConsoleInit.md) - Sets up the console output
  * [ConsolePutChar](funcs/ConsolePutChar.md) - Writes a character, handling special characters
  * [ConsoleClrScr](funcs/ConsoleClrScr.md) - Clears console output and resets the cursor
* Module [Debug](mods/Debug.md) - Useful routines for debugging:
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
* Module [Entry](mods/Entry.md) - :
  * [Entry](funcs/Entry.md) - Entry point for the kernel proper
* Module [PMem](mods/PMem.md) - Physical memory (pageframe) allocator:
  * [PMemInit](funcs/PMemInit.md) - Sets up the pageframe allocaor
  * [PMemAlloc4K](funcs/PMemAlloc4K.md) - Allocates a 4kB pageframe
  * [PMemAlloc2M](funcs/PMemAlloc2M.md) - Allocates a 2MB pageframe
  * [PMemAllocBlock](funcs/PMemAllocBlock.md) - Allocates a block of physical pageframes
  * [PMemAllocContig](funcs/PMemAllocContig.md) - Allocates a block of physical pageframes
  * [PMemFree4K](funcs/PMemFree4K.md) - Frees a 4kB pageframe
  * [PMemFree2M](funcs/PMemFree2M.md) - Frees a 2MB pageframe
  * [PMemFreeBlock](funcs/PMemFreeBlock.md) - Frees a block of physical pageframes
* Module [Paging](mods/Paging.md) - Interface to the hardware paging mechanism:
* Module [Serial](mods/Serial.md) - Serial port output for out-of-band debugging:
  * [SerialInit](funcs/SerialInit.md) - Sets up the serial port for output
  * [SerialPutChar](funcs/SerialPutChar.md) - Writes a character to the serial port, handling special characters
  * [SerialClrScr](funcs/SerialClrScr.md) - Records that a screen clear happened
* Module [Strapon](mods/Strapon.md) - 32-bit to 64-bit bootstrap code:
  * [StraponEntry](funcs/StraponEntry.md) - Entry point for the 32-bit to 64-bit stage
