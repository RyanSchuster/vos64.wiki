# Module Bitmap

Routines for managing bitmaps used for allocation

## Detail:



## Callgraph:

![Callgraph](mods/Bitmap.dot.png)

## Public Functions:

* [BitmapBitSet](BitmapBitSet) - Sets a bit in a bitmap
* [BitmapBitClear](BitmapBitClear) - Clears a bit in a bitmap
* [BitmapBitFind](BitmapBitFind) - Finds the first clear bit in a bitmap
* [BitmapRangeSet](BitmapRangeSet) - Sets a block of bits in a bitmap
* [BitmapRangeClear](BitmapRangeClear) - Clears a block of bits in a bitmap
* [BitmapRangeFind](BitmapRangeFind) - Finds the first block of clear bits in a bitmap
* [BitmapTest](BitmapTest) - Runs regression tests of bitmap functions

## Modules called by Bitmap

* [Debug](Debug) - Useful routines for debugging

## Modules that call Bitmap

* PMem - Physical memory (pageframe) allocator

