# Function [Bitmap](mods/Bitmap.md).BitmapRangeFind

Finds the first block of clear bits in a bitmap

## Detail:

The 64-bit alignment of the start bit index that happens in BitmapBitFind
does NOT occur in this function, as it could lead to an actual bug when this
function is used to scan for a block of at least some minimum size.


## Pass:

|location||description|
|:---|:---:|:---|
|`rsi`|->|bitmap|
|`rcx`|=|bitmap size in qwords|
|`rax`|=|bit index to start search|

## Return:

|location||description|
|:---|:---:|:---|
|`cf`|=|set if no clear bits, clear otherwise|
|`rax`|=|bit index of first bit in found range|
|`rbx`|=|length of found range in bits|

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/BitmapRangeFind.dot.png)

## Functions called by BitmapRangeFind


## Functions that call BitmapRangeFind

* [BitmapTest](funcs/BitmapTest.md) - Runs regression tests of bitmap functions

