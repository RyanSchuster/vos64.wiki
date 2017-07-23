# Function [Bitmap](mods/Bitmap.md).BitmapRangeClear

Clears a block of bits in a bitmap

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

![Callgraph](funcs/BitmapRangeClear.dot.png)

## Functions called by BitmapRangeClear


## Functions that call BitmapRangeClear

* [BitmapTest](funcs/BitmapTest.md) - Runs regression tests of bitmap functions
* [PMemFree2M](funcs/PMemFree2M.md) - Frees a 2MB pageframe

