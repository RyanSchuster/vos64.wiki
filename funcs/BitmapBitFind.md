# Function [Bitmap](mods/Bitmap.md).BitmapBitFind

Finds the first clear bit in a bitmap

## Detail:

The start bit index is 64-bit aligned before starting, so under some
conditions it could return a bit before the start bit.  The start bit index
parameter is intended to be taken as a hint to speed up scans by starting
past a large group of ones, so this behavior is not treated as a bug.


## Pass:

|location||description|
|:---|:---:|:---|
|`rsi`|->|bitmap|
|`rcx`|=|bitmap size in qwords|
|`rax`|=|bit index to start search|

## Return:

|location||description|
|:---|:---:|:---|
|`cf`|=|set if no free bits, clear otherwise|
|`rax`|=|bit index of found bit|

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/BitmapBitFind.dot.png)

## Functions called by BitmapBitFind


## Functions that call BitmapBitFind

* [BitmapTest](funcs/BitmapTest.md) - Runs regression tests of bitmap functions

