![Sexy Callgraph Image](callgraph.png)

# Contents

* [[Console|module-index#module-console]] -  Console output for out-of-band debugging
* [[Bitmap|module-index#module-bitmap]] -  Routines for managing bitmaps used for allocation
* [[No_Module|module-index#module-no_module]] - 
* [[Paging|module-index#module-paging]] -  Interface to the hardware paging mechanism
* [[Debug|module-index#module-debug]] -  Useful routines for debugging
* [[Serial|module-index#module-serial]] -  Serial port output for out-of-band debugging
* [[Strapon|module-index#module-strapon]] -  32-bit to 64-bit bootstrap code
* [[PMem|module-index#module-pmem]] -  Physical memory (pageframe) allocator

---

# Module Console

 Console output for out-of-band debugging

## Detail

This is not meant as a device driver, only as one possible output for the
Debug module.


## Functions

* [[ConsolePutChar|function-index#function-consoleputchar]] -  Writes a character, handling special characters
* [[ConsoleClrScr|function-index#function-consoleclrscr]] -  Clears console output and resets the cursor
* [[ConsoleInit|function-index#function-consoleinit]] -  Sets up the console output

## Calls

* [[No_Module|module-index#module-no_module]] - 
* [[Console|module-index#module-console]] -  Console output for out-of-band debugging

## Called By

* [[Debug|module-index#module-debug]] -  Useful routines for debugging
* [[Console|module-index#module-console]] -  Console output for out-of-band debugging

---

# Module Bitmap

 Routines for managing bitmaps used for allocation

## Detail



## Functions

* [[BitmapBitClear|function-index#function-bitmapbitclear]] -  Clears a bit in a bitmap
* [[BitmapBitFind|function-index#function-bitmapbitfind]] -  Finds the first clear bit in a bitmap
* [[BitmapRangeFind|function-index#function-bitmaprangefind]] -  Finds the first block of clear bits in a bitmap
* [[BitmapRangeClear|function-index#function-bitmaprangeclear]] -  Clears a block of bits in a bitmap
* [[BitmapBitSet|function-index#function-bitmapbitset]] -  Sets a bit in a bitmap
* [[BitmapRangeSet|function-index#function-bitmaprangeset]] -  Sets a block of bits in a bitmap
* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

## Calls

* [[Debug|module-index#module-debug]] -  Useful routines for debugging
* [[No_Module|module-index#module-no_module]] - 
* [[Bitmap|module-index#module-bitmap]] -  Routines for managing bitmaps used for allocation

## Called By

* [[PMem|module-index#module-pmem]] -  Physical memory (pageframe) allocator
* [[Bitmap|module-index#module-bitmap]] -  Routines for managing bitmaps used for allocation

---

# Module No_Module



## Detail



## Functions


## Calls

* [[Debug|module-index#module-debug]] -  Useful routines for debugging
* [[No_Module|module-index#module-no_module]] - 

## Called By

* [[No_Module|module-index#module-no_module]] - 
* [[PMem|module-index#module-pmem]] -  Physical memory (pageframe) allocator
* [[Console|module-index#module-console]] -  Console output for out-of-band debugging
* [[Bitmap|module-index#module-bitmap]] -  Routines for managing bitmaps used for allocation

---

# Module Paging

 Interface to the hardware paging mechanism

## Detail

This does not manage memory, see modules PMem and VMem


## Functions

* [[PagingInit|function-index#function-paginginit]] -  Initializes hardware paging mechanism
* [[PagingUnmap|function-index#function-pagingunmap]] -  Removes a virtual->physical memory mapped region
* [[PagingMap|function-index#function-pagingmap]] -  Maps a virtual memory region to a physical region

## Calls


## Called By


---

# Module Debug

 Useful routines for debugging

## Detail

Can print out to the console or the serial port if DEBUG_CONSOLE and
DEBUG_SERIAL macros are set to 1, respectively.


## Functions

* [[DebugPrintBinW|function-index#function-debugprintbinw]] -  Prints a (16-bit) word in binary
* [[DebugInit|function-index#function-debuginit]] -  Sets up debug printing and sets up the breakpoint handler
* [[DebugPrintHexB|function-index#function-debugprinthexb]] -  Prints a (8-bit) byte in hex
* [[DebugPutChar|function-index#function-debugputchar]] -  Prints a character, handling special characters
* [[DebugRegComp|function-index#function-debugregcomp]] -  Compares two register snapshots
* [[DebugPrintHexQ|function-index#function-debugprinthexq]] -  Prints a (64-bit) qword in hex
* [[DebugClrScr|function-index#function-debugclrscr]] -  Clears the screen and resets the cursor (if using console debugging)
* [[DebugPrintHexW|function-index#function-debugprinthexw]] -  Prints a (16-bit) word in hex
* [[DebugPrintHexD|function-index#function-debugprinthexd]] -  Prints a (32-bit) dword in hex
* [[DebugPrint|function-index#function-debugprint]] -  Prints a null-terminated string, handling special chars
* [[DebugPrintBinD|function-index#function-debugprintbind]] -  Prints a (32-bit) dword in binary
* [[DebugMotherfuck|function-index#function-debugmotherfuck]] -  I AM A MOTHERFUCKER
* [[DebugCoreDump|function-index#function-debugcoredump]] -  Dumps a block of memory to the screen in hex/ascii
* [[DebugPrintBinB|function-index#function-debugprintbinb]] -  Prints a (8-bit) byte in binary
* [[DebugPrintBinQ|function-index#function-debugprintbinq]] -  Prints a (64-bit) qword in binary
* [[DebugNewLine|function-index#function-debugnewline]] -  Puts the cursor on the next line
* [[DebugPutRaw|function-index#function-debugputraw]] -  Prints a character, not handling special characters

## Calls

* [[Debug|module-index#module-debug]] -  Useful routines for debugging
* [[Serial|module-index#module-serial]] -  Serial port output for out-of-band debugging
* [[Console|module-index#module-console]] -  Console output for out-of-band debugging

## Called By

* [[Debug|module-index#module-debug]] -  Useful routines for debugging
* [[No_Module|module-index#module-no_module]] - 
* [[Bitmap|module-index#module-bitmap]] -  Routines for managing bitmaps used for allocation

---

# Module Serial

 Serial port output for out-of-band debugging

## Detail



## Functions

* [[SerialInit|function-index#function-serialinit]] -  Sets up the serial port for output
* [[SerialPutChar|function-index#function-serialputchar]] -  Writes a character to the serial port, handling special characters
* [[SerialClrScr|function-index#function-serialclrscr]] -  Records that a screen clear happened

## Calls


## Called By

* [[Debug|module-index#module-debug]] -  Useful routines for debugging

---

# Module Strapon

 32-bit to 64-bit bootstrap code

## Detail

Because the jerk-offs who wrote the multiboot standard are WAAAY behind in
the game.

This sets up the state that multiboot compatible bootloaders _should_ set up
for 64-bit images.

FIXME: This makes the assumption that all the multiboot data structures are
in the lower 2MB of ram.


## Functions

* [[StraponStart|function-index#function-straponstart]] -  Entry point for the 32-bit to 64-bit stage

## Calls


## Called By


---

# Module PMem

 Physical memory (pageframe) allocator

## Detail



## Functions

* [[PMemFree2M|function-index#function-pmemfree2m]] -  Frees a 2MB pageframe
* [[PMemAlloc4k|function-index#function-pmemalloc4k]] -  Allocates a 4kB pageframe
* [[PMemAllocBlock|function-index#function-pmemallocblock]] -  Allocates a block of physical pageframes
* [[PMemInit|function-index#function-pmeminit]] -  Sets up the pageframe allocaor
* [[PMemAllocContig|function-index#function-pmemalloccontig]] -  Allocates a block of physical pageframes
* [[PMemFree4K|function-index#function-pmemfree4k]] -  Frees a 4kB pageframe
* [[PMemAlloc2M|function-index#function-pmemalloc2m]] -  Allocates a 2MB pageframe
* [[PMemFreeBlock|function-index#function-pmemfreeblock]] -  Frees a block of physical pageframes

## Calls

* [[No_Module|module-index#module-no_module]] - 
* [[Bitmap|module-index#module-bitmap]] -  Routines for managing bitmaps used for allocation
* [[PMem|module-index#module-pmem]] -  Physical memory (pageframe) allocator

## Called By

* [[PMem|module-index#module-pmem]] -  Physical memory (pageframe) allocator

---

