# Module Bitmap

Routines for managing bitmaps used for allocation

## Detail:



## Callgraph:

![Callgraph](mods/Bitmap.dot.png)

## Public Functions:

* [BitmapBitSet](funcs/BitmapBitSet.md) - Sets a bit in a bitmap
* [BitmapBitClear](funcs/BitmapBitClear.md) - Clears a bit in a bitmap
* [BitmapBitFind](funcs/BitmapBitFind.md) - Finds the first clear bit in a bitmap
* [BitmapRangeSet](funcs/BitmapRangeSet.md) - Sets a block of bits in a bitmap
* [BitmapRangeClear](funcs/BitmapRangeClear.md) - Clears a block of bits in a bitmap
* [BitmapRangeFind](funcs/BitmapRangeFind.md) - Finds the first block of clear bits in a bitmap
* [BitmapTest](funcs/BitmapTest.md) - Runs regression tests of bitmap functions

## Modules called by Bitmap

* [Debug](mods/Debug.md) - Useful routines for debugging

## Modules that call Bitmap

* PMem - Physical memory (pageframe) allocator

