#Module Bitmap
routines for managing bitmaps used for allocation
##Detail

##Calls
##Called By
##Functions
###BitmapBitClear

Clears a bit in a bitmap
####Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index to clear
####Return

none
####Side Effects

####Detail

none
####Calls
####Called By
BitmapTest

---
###BitmapBitFind

Finds the first clear bit in a bitmap
####Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index to start search
####Return

cf	= set if no free bits, clear otherwise
rax	= bit index of found bit
####Side Effects

####Detail

The start bit index is 64-bit aligned before starting, so under some
conditions it could return a bit before the start bit.  The start bit index
parameter is intended to be taken as a hint to speed up scans by starting
past a large group of ones, so this behavior is not treated as a bug.
####Calls
####Called By
BitmapTest

---
###BitmapRangeFind

Finds the first block of clear bits in a bitmap
####Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index to start search
####Return

cf	= set if no clear bits, clear otherwise
rax	= bit index of first bit in found range
rbx	= length of found range in bits
####Side Effects

####Detail

The 64-bit alignment of the start bit index that happens in BitmapBitFind
does NOT occur in this function, as it could lead to an actual bug when this
function is used to scan for a block of at least some minimum size.
####Calls
####Called By
BitmapTest

---
###BitmapRangeClear

Clears a block of bits in a bitmap
####Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index of first bit in range
rbx	= length of range in bits
####Return

none
####Side Effects

####Detail

none
####Calls
####Called By
BitmapTest

---
###BitmapBitSet

Sets a bit in a bitmap
####Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index to set
####Return

none
####Side Effects

####Detail

none
####Calls
####Called By
BitmapTest

---
###BitmapRangeSet

Sets a block of bits in a bitmap
####Pass

rsi	-> bitmap
rcx	= bitmap size in qwords
rax	= bit index of first bit in range
rbx	= length of range in bits
####Return

none
####Side Effects

####Detail

none
####Calls
####Called By
BitmapTest

---
###BitmapTest

Runs regression tests of bitmap functions
####Pass

none
####Return

none
####Side Effects

####Detail

Only present when built with %define TEST_BITMAP 1 in defs.h
####Calls
BitmapBitClear

DebugRegComp

BitmapBitSet

BitmapBitFind

BitmapRangeFind

BitmapRangeClear

BitmapRangeSet

BitmapPrint

####Called By
---
