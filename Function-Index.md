# Function Index

![Full Callgraph](func_index_graph.dot.png)

* Module [Bitmap](Bitmap) - Routines for managing bitmaps used for allocation:
  * [BitmapBitSet](BitmapBitSet) - Sets a bit in a bitmap
  * [BitmapBitClear](BitmapBitClear) - Clears a bit in a bitmap
  * [BitmapBitFind](BitmapBitFind) - Finds the first clear bit in a bitmap
  * [BitmapRangeSet](BitmapRangeSet) - Sets a block of bits in a bitmap
  * [BitmapRangeClear](BitmapRangeClear) - Clears a block of bits in a bitmap
  * [BitmapRangeFind](BitmapRangeFind) - Finds the first block of clear bits in a bitmap
  * [BitmapTest](BitmapTest) - Runs regression tests of bitmap functions
* Module [Console](Console) - Console output for out-of-band debugging:
  * [ConsoleInit](ConsoleInit) - Sets up the console output
  * [ConsolePutChar](ConsolePutChar) - Writes a character, handling special characters
  * [ConsoleClrScr](ConsoleClrScr) - Clears console output and resets the cursor
* Module [Debug](Debug) - Useful routines for debugging:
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
* Module [Entry](Entry) - :
  * [Entry](Entry) - Entry point for the kernel proper
* Module [PMem](PMem) - Physical memory (pageframe) allocator:
  * [PMemInit](PMemInit) - Sets up the pageframe allocaor
  * [PMemAlloc4K](PMemAlloc4K) - Allocates a 4kB pageframe
  * [PMemAlloc2M](PMemAlloc2M) - Allocates a 2MB pageframe
  * [PMemAllocBlock](PMemAllocBlock) - Allocates a block of physical pageframes
  * [PMemAllocContig](PMemAllocContig) - Allocates a block of physical pageframes
  * [PMemFree4K](PMemFree4K) - Frees a 4kB pageframe
  * [PMemFree2M](PMemFree2M) - Frees a 2MB pageframe
  * [PMemFreeBlock](PMemFreeBlock) - Frees a block of physical pageframes
* Module [Paging](Paging) - Interface to the hardware paging mechanism:
* Module [Serial](Serial) - Serial port output for out-of-band debugging:
  * [SerialInit](SerialInit) - Sets up the serial port for output
  * [SerialPutChar](SerialPutChar) - Writes a character to the serial port, handling special characters
  * [SerialClrScr](SerialClrScr) - Records that a screen clear happened
* Module [Strapon](Strapon) - 32-bit to 64-bit bootstrap code:
  * [StraponEntry](StraponEntry) - Entry point for the 32-bit to 64-bit stage
