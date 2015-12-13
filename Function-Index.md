# Contents

* [[Console|module-index#module-console]] -  Console output for out-of-band debugging
  * [[ConsolePutChar|function-index#function-consoleputchar]] -  Writes a character, handling special characters
  * [[ConsoleClrScr|function-index#function-consoleclrscr]] -  Clears console output and resets the cursor
  * [[ConsoleInit|function-index#function-consoleinit]] -  Sets up the console output

* [[Bitmap|module-index#module-bitmap]] -  Routines for managing bitmaps used for allocation
  * [[BitmapBitClear|function-index#function-bitmapbitclear]] -  Clears a bit in a bitmap
  * [[BitmapBitFind|function-index#function-bitmapbitfind]] -  Finds the first clear bit in a bitmap
  * [[BitmapRangeFind|function-index#function-bitmaprangefind]] -  Finds the first block of clear bits in a bitmap
  * [[BitmapRangeClear|function-index#function-bitmaprangeclear]] -  Clears a block of bits in a bitmap
  * [[BitmapBitSet|function-index#function-bitmapbitset]] -  Sets a bit in a bitmap
  * [[BitmapRangeSet|function-index#function-bitmaprangeset]] -  Sets a block of bits in a bitmap
  * [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

* [[Paging|module-index#module-paging]] -  Interface to the hardware paging mechanism
  * [[PagingInit|function-index#function-paginginit]] -  Initializes hardware paging mechanism
  * [[PagingUnmap|function-index#function-pagingunmap]] -  Removes a virtual->physical memory mapped region
  * [[PagingMap|function-index#function-pagingmap]] -  Maps a virtual memory region to a physical region

* [[Debug|module-index#module-debug]] -  Useful routines for debugging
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

* [[Serial|module-index#module-serial]] -  Serial port output for out-of-band debugging
  * [[SerialInit|function-index#function-serialinit]] -  Sets up the serial port for output
  * [[SerialPutChar|function-index#function-serialputchar]] -  Writes a character to the serial port, handling special characters
  * [[SerialClrScr|function-index#function-serialclrscr]] -  Records that a screen clear happened

* [[Strapon|module-index#module-strapon]] -  32-bit to 64-bit bootstrap code
  * [[StraponStart|function-index#function-straponstart]] -  Entry point for the 32-bit to 64-bit stage

* [[No Module|module-index#module-no module]] - 

* [[PMem|module-index#module-pmem]] -  Physical memory (pageframe) allocator
  * [[PMemFree2M|function-index#function-pmemfree2m]] -  Frees a 2MB pageframe
  * [[PMemAlloc4k|function-index#function-pmemalloc4k]] -  Allocates a 4kB pageframe
  * [[PMemAllocBlock|function-index#function-pmemallocblock]] -  Allocates a block of physical pageframes
  * [[PMemInit|function-index#function-pmeminit]] -  Sets up the pageframe allocaor
  * [[PMemAllocContig|function-index#function-pmemalloccontig]] -  Allocates a block of physical pageframes
  * [[PMemFree4K|function-index#function-pmemfree4k]] -  Frees a 4kB pageframe
  * [[PMemAlloc2M|function-index#function-pmemalloc2m]] -  Allocates a 2MB pageframe
  * [[PMemFreeBlock|function-index#function-pmemfreeblock]] -  Frees a block of physical pageframes

---

# Function ConsolePutChar

Part of Module [[Console|module-index#module-console]]

 Writes a character, handling special characters

## Pass

## Return

## Side Effects

## Detail

Handles CR, LF, and TAB


## Calls

* [[ConsoleScroll|function-index#function-consolescroll]] - 
* [[ConsoleUpdateCursor|function-index#function-consoleupdatecursor]] - 

## Called By

* [[DebugPutChar|function-index#function-debugputchar]] -  Prints a character, handling special characters

---

# Function ConsoleClrScr

Part of Module [[Console|module-index#module-console]]

 Clears console output and resets the cursor

## Pass

## Return

## Side Effects

## Detail



## Calls

* [[ConsoleUpdateCursor|function-index#function-consoleupdatecursor]] - 

## Called By

* [[DebugClrScr|function-index#function-debugclrscr]] -  Clears the screen and resets the cursor (if using console debugging)
* [[ConsoleInit|function-index#function-consoleinit]] -  Sets up the console output

---

# Function ConsoleInit

Part of Module [[Console|module-index#module-console]]

 Sets up the console output

## Pass

## Return

## Side Effects

## Detail



## Calls

* [[ConsoleClrScr|function-index#function-consoleclrscr]] -  Clears console output and resets the cursor

## Called By

* [[DebugInit|function-index#function-debuginit]] -  Sets up debug printing and sets up the breakpoint handler

---

# Function BitmapBitClear

Part of Module [[Bitmap|module-index#module-bitmap]]

 Clears a bit in a bitmap

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By

* [[PMemFree4K|function-index#function-pmemfree4k]] -  Frees a 4kB pageframe
* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapBitFind

Part of Module [[Bitmap|module-index#module-bitmap]]

 Finds the first clear bit in a bitmap

## Pass

## Return

## Side Effects

## Detail

The start bit index is 64-bit aligned before starting, so under some
conditions it could return a bit before the start bit.  The start bit index
parameter is intended to be taken as a hint to speed up scans by starting
past a large group of ones, so this behavior is not treated as a bug.


## Calls


## Called By

* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapRangeFind

Part of Module [[Bitmap|module-index#module-bitmap]]

 Finds the first block of clear bits in a bitmap

## Pass

## Return

## Side Effects

## Detail

The 64-bit alignment of the start bit index that happens in BitmapBitFind
does NOT occur in this function, as it could lead to an actual bug when this
function is used to scan for a block of at least some minimum size.


## Calls


## Called By

* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapRangeClear

Part of Module [[Bitmap|module-index#module-bitmap]]

 Clears a block of bits in a bitmap

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By

* [[PMemFree2M|function-index#function-pmemfree2m]] -  Frees a 2MB pageframe
* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapBitSet

Part of Module [[Bitmap|module-index#module-bitmap]]

 Sets a bit in a bitmap

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By

* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapRangeSet

Part of Module [[Bitmap|module-index#module-bitmap]]

 Sets a block of bits in a bitmap

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By

* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapTest

Part of Module [[Bitmap|module-index#module-bitmap]]

 Runs regression tests of bitmap functions

## Pass

## Return

## Side Effects

## Detail

Only present when built with %define TEST_BITMAP 1 in defs.h


## Calls

* [[BitmapBitClear|function-index#function-bitmapbitclear]] -  Clears a bit in a bitmap
* [[DebugRegComp|function-index#function-debugregcomp]] -  Compares two register snapshots
* [[BitmapBitSet|function-index#function-bitmapbitset]] -  Sets a bit in a bitmap
* [[BitmapBitFind|function-index#function-bitmapbitfind]] -  Finds the first clear bit in a bitmap
* [[BitmapRangeFind|function-index#function-bitmaprangefind]] -  Finds the first block of clear bits in a bitmap
* [[BitmapRangeClear|function-index#function-bitmaprangeclear]] -  Clears a block of bits in a bitmap
* [[BitmapRangeSet|function-index#function-bitmaprangeset]] -  Sets a block of bits in a bitmap
* [[BitmapPrint|function-index#function-bitmapprint]] - 

## Called By


---

# Function PagingInit

Part of Module [[Paging|module-index#module-paging]]

 Initializes hardware paging mechanism

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function PagingUnmap

Part of Module [[Paging|module-index#module-paging]]

 Removes a virtual->physical memory mapped region

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function PagingMap

Part of Module [[Paging|module-index#module-paging]]

 Maps a virtual memory region to a physical region

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function DebugPrintBinW

Part of Module [[Debug|module-index#module-debug]]

 Prints a (16-bit) word in binary

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function DebugInit

Part of Module [[Debug|module-index#module-debug]]

 Sets up debug printing and sets up the breakpoint handler

## Pass

## Return

## Side Effects

## Detail

TODO: Set up breakpoint handler


## Calls

* [[SerialInit|function-index#function-serialinit]] -  Sets up the serial port for output
* [[ConsoleInit|function-index#function-consoleinit]] -  Sets up the console output

## Called By

* [[Entry|function-index#function-entry]] - 

---

# Function DebugPrintHexB

Part of Module [[Debug|module-index#module-debug]]

 Prints a (8-bit) byte in hex

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By

* [[DebugCoreDump|function-index#function-debugcoredump]] -  Dumps a block of memory to the screen in hex/ascii

---

# Function DebugPutChar

Part of Module [[Debug|module-index#module-debug]]

 Prints a character, handling special characters

## Pass

## Return

## Side Effects

## Detail

Handles CR, LF, and TAB


## Calls

* [[SerialPutChar|function-index#function-serialputchar]] -  Writes a character to the serial port, handling special characters
* [[ConsolePutChar|function-index#function-consoleputchar]] -  Writes a character, handling special characters

## Called By

* [[DebugPrintHex|function-index#function-debugprinthex]] - 
* [[DebugCoreDump|function-index#function-debugcoredump]] -  Dumps a block of memory to the screen in hex/ascii
* [[DebugRegComp|function-index#function-debugregcomp]] -  Compares two register snapshots
* [[DebugPrint|function-index#function-debugprint]] -  Prints a null-terminated string, handling special chars
* [[DebugNewLine|function-index#function-debugnewline]] -  Puts the cursor on the next line
* [[DebugPutRaw|function-index#function-debugputraw]] -  Prints a character, not handling special characters

---

# Function DebugRegComp

Part of Module [[Debug|module-index#module-debug]]

 Compares two register snapshots

## Pass

## Return

## Side Effects

## Detail

For comparing registers before/after function calls for regression tests


## Calls

* [[DebugPrint|function-index#function-debugprint]] -  Prints a null-terminated string, handling special chars
* [[DebugPrintHexQ|function-index#function-debugprinthexq]] -  Prints a (64-bit) qword in hex
* [[DebugNewLine|function-index#function-debugnewline]] -  Puts the cursor on the next line
* [[DebugPutChar|function-index#function-debugputchar]] -  Prints a character, handling special characters

## Called By

* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function DebugPrintHexQ

Part of Module [[Debug|module-index#module-debug]]

 Prints a (64-bit) qword in hex

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By

* [[DebugCoreDump|function-index#function-debugcoredump]] -  Dumps a block of memory to the screen in hex/ascii
* [[DebugRegComp|function-index#function-debugregcomp]] -  Compares two register snapshots
* [[BitmapPrint|function-index#function-bitmapprint]] - 

---

# Function DebugClrScr

Part of Module [[Debug|module-index#module-debug]]

 Clears the screen and resets the cursor (if using console debugging)

## Pass

## Return

## Side Effects

## Detail



## Calls

* [[ConsoleClrScr|function-index#function-consoleclrscr]] -  Clears console output and resets the cursor
* [[SerialClrScr|function-index#function-serialclrscr]] -  Records that a screen clear happened

## Called By


---

# Function DebugPrintHexW

Part of Module [[Debug|module-index#module-debug]]

 Prints a (16-bit) word in hex

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function DebugPrintHexD

Part of Module [[Debug|module-index#module-debug]]

 Prints a (32-bit) dword in hex

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function DebugPrint

Part of Module [[Debug|module-index#module-debug]]

 Prints a null-terminated string, handling special chars

## Pass

## Return

## Side Effects

## Detail



## Calls

* [[DebugPutChar|function-index#function-debugputchar]] -  Prints a character, handling special characters

## Called By

* [[DebugMotherfuck|function-index#function-debugmotherfuck]] -  I AM A MOTHERFUCKER
* [[DebugRegComp|function-index#function-debugregcomp]] -  Compares two register snapshots

---

# Function DebugPrintBinD

Part of Module [[Debug|module-index#module-debug]]

 Prints a (32-bit) dword in binary

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function DebugMotherfuck

Part of Module [[Debug|module-index#module-debug]]

 I AM A MOTHERFUCKER

## Pass

## Return

## Side Effects

## Detail

This is a valuable debugging routine.


## Calls

* [[DebugPrint|function-index#function-debugprint]] -  Prints a null-terminated string, handling special chars

## Called By


---

# Function DebugCoreDump

Part of Module [[Debug|module-index#module-debug]]

 Dumps a block of memory to the screen in hex/ascii

## Pass

## Return

## Side Effects

## Detail

output looks like this:

`xxxxxxxxxxxxxxxx yy yy yy (. . .) yy zzz...z`

x - address

y - hex data

z - ascii data

FIXME: will crash if address is bad


## Calls

* [[DebugPrintHexQ|function-index#function-debugprinthexq]] -  Prints a (64-bit) qword in hex
* [[DebugNewLine|function-index#function-debugnewline]] -  Puts the cursor on the next line
* [[DebugPrintHexB|function-index#function-debugprinthexb]] -  Prints a (8-bit) byte in hex
* [[DebugPutChar|function-index#function-debugputchar]] -  Prints a character, handling special characters
* [[DebugPutRaw|function-index#function-debugputraw]] -  Prints a character, not handling special characters

## Called By


---

# Function DebugPrintBinB

Part of Module [[Debug|module-index#module-debug]]

 Prints a (8-bit) byte in binary

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function DebugPrintBinQ

Part of Module [[Debug|module-index#module-debug]]

 Prints a (64-bit) qword in binary

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function DebugNewLine

Part of Module [[Debug|module-index#module-debug]]

 Puts the cursor on the next line

## Pass

## Return

## Side Effects

## Detail



## Calls

* [[DebugPutChar|function-index#function-debugputchar]] -  Prints a character, handling special characters

## Called By

* [[DebugCoreDump|function-index#function-debugcoredump]] -  Dumps a block of memory to the screen in hex/ascii
* [[DebugRegComp|function-index#function-debugregcomp]] -  Compares two register snapshots
* [[BitmapPrint|function-index#function-bitmapprint]] - 

---

# Function DebugPutRaw

Part of Module [[Debug|module-index#module-debug]]

 Prints a character, not handling special characters

## Pass

## Return

## Side Effects

## Detail

Nonprintable characters are displayed as '.'


## Calls

* [[DebugPutChar|function-index#function-debugputchar]] -  Prints a character, handling special characters

## Called By

* [[DebugCoreDump|function-index#function-debugcoredump]] -  Dumps a block of memory to the screen in hex/ascii

---

# Function SerialInit

Part of Module [[Serial|module-index#module-serial]]

 Sets up the serial port for output

## Pass

## Return

## Side Effects

## Detail

TODO: Document port setup (baud/parity/etc.)


## Calls


## Called By

* [[DebugInit|function-index#function-debuginit]] -  Sets up debug printing and sets up the breakpoint handler

---

# Function SerialPutChar

Part of Module [[Serial|module-index#module-serial]]

 Writes a character to the serial port, handling special characters

## Pass

## Return

## Side Effects

## Detail

Handles CR, LF, and TAB


## Calls


## Called By

* [[DebugPutChar|function-index#function-debugputchar]] -  Prints a character, handling special characters

---

# Function SerialClrScr

Part of Module [[Serial|module-index#module-serial]]

 Records that a screen clear happened

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By

* [[DebugClrScr|function-index#function-debugclrscr]] -  Clears the screen and resets the cursor (if using console debugging)

---

# Function StraponStart

Part of Module [[Strapon|module-index#module-strapon]]

 Entry point for the 32-bit to 64-bit stage

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function PMemFree2M

Part of Module [[PMem|module-index#module-pmem]]

 Frees a 2MB pageframe

## Pass

## Return

## Side Effects

## Detail



## Calls

* [[PMemFindRegion|function-index#function-pmemfindregion]] - 
* [[BitmapRangeClear|function-index#function-bitmaprangeclear]] -  Clears a block of bits in a bitmap

## Called By


---

# Function PMemAlloc4k

Part of Module [[PMem|module-index#module-pmem]]

 Allocates a 4kB pageframe

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function PMemAllocBlock

Part of Module [[PMem|module-index#module-pmem]]

 Allocates a block of physical pageframes

## Pass

## Return

## Side Effects

## Detail

This is for allocating regions of memory that do not have to be physically
contiguous.

The 'block size' parameter is only a polite suggestion.  This function may
allocate less or possibly more than requested - check the return value! Rcx
returns the original requested block size minus the number of blocks
allocated to set up for repeated calls.  It will return zero in the case
where the allocated block is larger than requested.


## Calls


## Called By


---

# Function PMemInit

Part of Module [[PMem|module-index#module-pmem]]

 Sets up the pageframe allocaor

## Pass

## Return

## Side Effects

## Detail



## Calls

* [[PMemFreeBlock|function-index#function-pmemfreeblock]] -  Frees a block of physical pageframes

## Called By


---

# Function PMemAllocContig

Part of Module [[PMem|module-index#module-pmem]]

 Allocates a block of physical pageframes

## Pass

## Return

## Side Effects

## Detail

The 'block size' parameter is only a polite suggestion.  This function may
allocate more than requested, so check the return value!

Unlike PMemAllocBlock, this will never allocate a block smaller than
requested.  This is for allocating regions of memory that need to be
physically contiguous.


## Calls


## Called By


---

# Function PMemFree4K

Part of Module [[PMem|module-index#module-pmem]]

 Frees a 4kB pageframe

## Pass

## Return

## Side Effects

## Detail



## Calls

* [[PMemFindRegion|function-index#function-pmemfindregion]] - 
* [[BitmapBitClear|function-index#function-bitmapbitclear]] -  Clears a bit in a bitmap

## Called By


---

# Function PMemAlloc2M

Part of Module [[PMem|module-index#module-pmem]]

 Allocates a 2MB pageframe

## Pass

## Return

## Side Effects

## Detail



## Calls


## Called By


---

# Function PMemFreeBlock

Part of Module [[PMem|module-index#module-pmem]]

 Frees a block of physical pageframes

## Pass

## Return

## Side Effects

## Detail

This is used to free blocks allocated by both PMemAllocBlock and
PMemAllocContig.  The size parameter must be the size of the block allocated,
not the size of the block originally requested.  This is why the return value
of PMemAllocBlock and PMemAllocContig are important.


## Calls

* [[PMemFindRegion|function-index#function-pmemfindregion]] - 

## Called By

* [[PMemInit|function-index#function-pmeminit]] -  Sets up the pageframe allocaor

---

