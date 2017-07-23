# Function [Bitmap](mods/Bitmap.md).BitmapTest

Runs regression tests of bitmap functions

## Detail:

Only present when built with %define TEST_BITMAP 1 in defs.h


## Pass:

None

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/BitmapTest.dot.png)

## Functions called by BitmapTest

* [BitmapBitSet](funcs/BitmapBitSet.md) - Sets a bit in a bitmap
* [BitmapBitClear](funcs/BitmapBitClear.md) - Clears a bit in a bitmap
* [BitmapBitFind](funcs/BitmapBitFind.md) - Finds the first clear bit in a bitmap
* [BitmapRangeSet](funcs/BitmapRangeSet.md) - Sets a block of bits in a bitmap
* [BitmapRangeClear](funcs/BitmapRangeClear.md) - Clears a block of bits in a bitmap
* [BitmapRangeFind](funcs/BitmapRangeFind.md) - Finds the first block of clear bits in a bitmap
* [BitmapPrint](funcs/BitmapPrint.md) - Prints bitmap contents for debugging
* [DebugRegComp](funcs/DebugRegComp.md) - Compares two register snapshots

## Functions that call BitmapTest


