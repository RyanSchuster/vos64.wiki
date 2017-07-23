# Function [Bitmap](mods/Bitmap.md).BitmapRangeSet

Sets a block of bits in a bitmap

## Detail:



## Pass:

|location||description|
|:---|:---:|:---|
|`rsi`|->|bitmap|
|`rcx`|=|bitmap size in qwords|
|`rax`|=|bit index of first bit in range|
|`rbx`|=|length of range in bits|

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/BitmapRangeSet.dot.png)

## Functions called by BitmapRangeSet


## Functions that call BitmapRangeSet

* [BitmapTest](funcs/BitmapTest.md) - Runs regression tests of bitmap functions

