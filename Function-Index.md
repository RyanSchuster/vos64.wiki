#Function BitmapBitClear

Clears a bit in a bitmap
Part of Module bitmap
##Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index to clear
##Return

none
##Side Effects

##Detail

none
##Calls


##Called By
* BitmapTest - 
Runs regression tests of bitmap functions


#Function DebugRegComp

Part of Module <Null Module>
##Pass

##Return

##Side Effects

##Detail

##Calls


##Called By
* BitmapTest - 
Runs regression tests of bitmap functions


#Function BitmapPrint

Part of Module <Null Module>
##Pass

##Return

##Side Effects

##Detail

##Calls
* DebugPrintHexQ - 
* DebugNewLine - 


##Called By
* BitmapTest - 
Runs regression tests of bitmap functions


#Function BitmapBitSet

Sets a bit in a bitmap
Part of Module bitmap
##Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index to set
##Return

none
##Side Effects

##Detail

none
##Calls


##Called By
* BitmapTest - 
Runs regression tests of bitmap functions


#Function DebugPrintHexQ

Part of Module <Null Module>
##Pass

##Return

##Side Effects

##Detail

##Calls


##Called By
* BitmapPrint - 


#Function BitmapRangeFind

Finds the first block of clear bits in a bitmap
Part of Module bitmap
##Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index to start search
##Return

cf	= set if no clear bits, clear otherwise
rax	= bit index of first bit in found range
rbx	= length of found range in bits
##Side Effects

##Detail

The 64-bit alignment of the start bit index that happens in BitmapBitFind
does NOT occur in this function, as it could lead to an actual bug when this
function is used to scan for a block of at least some minimum size.
##Calls


##Called By
* BitmapTest - 
Runs regression tests of bitmap functions


#Function BitmapRangeClear

Clears a block of bits in a bitmap
Part of Module bitmap
##Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index of first bit in range
rbx	= length of range in bits
##Return

none
##Side Effects

##Detail

none
##Calls


##Called By
* BitmapTest - 
Runs regression tests of bitmap functions


#Function BitmapRangeSet

Sets a block of bits in a bitmap
Part of Module bitmap
##Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index of first bit in range
rbx	= length of range in bits
##Return

none
##Side Effects

##Detail

none
##Calls


##Called By
* BitmapTest - 
Runs regression tests of bitmap functions


#Function DebugNewLine

Part of Module <Null Module>
##Pass

##Return

##Side Effects

##Detail

##Calls


##Called By
* BitmapPrint - 


#Function BitmapBitFind

Finds the first clear bit in a bitmap
Part of Module bitmap
##Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index to start search
##Return

cf	= set if no free bits, clear otherwise
rax	= bit index of found bit
##Side Effects

##Detail

The start bit index is 64-bit aligned before starting, so under some
conditions it could return a bit before the start bit.  The start bit index
parameter is intended to be taken as a hint to speed up scans by starting
past a large group of ones, so this behavior is not treated as a bug.
##Calls


##Called By
* BitmapTest - 
Runs regression tests of bitmap functions


#Function BitmapTest

Runs regression tests of bitmap functions
Part of Module bitmap
##Pass

none
##Return

none
##Side Effects

##Detail

Only present when built with %define TEST_BITMAP 1 in defs.h
##Calls
* BitmapBitClear - 
Clears a bit in a bitmap
* DebugRegComp - 
* BitmapBitSet - 
Sets a bit in a bitmap
* BitmapBitFind - 
Finds the first clear bit in a bitmap
* BitmapRangeFind - 
Finds the first block of clear bits in a bitmap
* BitmapRangeClear - 
Clears a block of bits in a bitmap
* BitmapRangeSet - 
Sets a block of bits in a bitmap
* BitmapPrint - 


##Called By


