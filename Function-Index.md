# Contents

* [[No Module|module-index#module-no module]] - 

* [[bitmap|module-index#module-bitmap]] -  Routines for managing bitmaps used for allocation
  * [[BitmapBitClear|function-index#function-bitmapbitclear]] -  Clears a bit in a bitmap
  * [[BitmapBitFind|function-index#function-bitmapbitfind]] -  Finds the first clear bit in a bitmap
  * [[BitmapRangeFind|function-index#function-bitmaprangefind]] -  Finds the first block of clear bits in a bitmap
  * [[BitmapRangeClear|function-index#function-bitmaprangeclear]] -  Clears a block of bits in a bitmap
  * [[BitmapBitSet|function-index#function-bitmapbitset]] -  Sets a bit in a bitmap
  * [[BitmapRangeSet|function-index#function-bitmaprangeset]] -  Sets a block of bits in a bitmap
  * [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapBitClear

Part of Module [[bitmap|module-index#module-bitmap]]

 Clears a bit in a bitmap

## Pass

## Return

## Side Effects

## Detail

none


## Calls


## Called By

* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapBitFind

Part of Module [[bitmap|module-index#module-bitmap]]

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

Part of Module [[bitmap|module-index#module-bitmap]]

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

Part of Module [[bitmap|module-index#module-bitmap]]

 Clears a block of bits in a bitmap

## Pass

## Return

## Side Effects

## Detail

none


## Calls


## Called By

* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapBitSet

Part of Module [[bitmap|module-index#module-bitmap]]

 Sets a bit in a bitmap

## Pass

## Return

## Side Effects

## Detail

none


## Calls


## Called By

* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapRangeSet

Part of Module [[bitmap|module-index#module-bitmap]]

 Sets a block of bits in a bitmap

## Pass

## Return

## Side Effects

## Detail

none


## Calls


## Called By

* [[BitmapTest|function-index#function-bitmaptest]] -  Runs regression tests of bitmap functions

---

# Function BitmapTest

Part of Module [[bitmap|module-index#module-bitmap]]

 Runs regression tests of bitmap functions

## Pass

## Return

## Side Effects

## Detail

Only present when built with %define TEST_BITMAP 1 in defs.h


## Calls

* [[BitmapBitClear|function-index#function-bitmapbitclear]] -  Clears a bit in a bitmap
* [[DebugRegComp|function-index#function-debugregcomp]] - 
* [[BitmapBitSet|function-index#function-bitmapbitset]] -  Sets a bit in a bitmap
* [[BitmapBitFind|function-index#function-bitmapbitfind]] -  Finds the first clear bit in a bitmap
* [[BitmapRangeFind|function-index#function-bitmaprangefind]] -  Finds the first block of clear bits in a bitmap
* [[BitmapRangeClear|function-index#function-bitmaprangeclear]] -  Clears a block of bits in a bitmap
* [[BitmapRangeSet|function-index#function-bitmaprangeset]] -  Sets a block of bits in a bitmap
* [[BitmapPrint|function-index#function-bitmapprint]] - 

## Called By


---

