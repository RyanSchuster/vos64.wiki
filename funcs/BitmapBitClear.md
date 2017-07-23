# Function [Bitmap](mods/Bitmap.md).BitmapBitClear

Clears a bit in a bitmap

## Detail:



## Pass:

|location||description|
|:---|:---:|:---|
|`rsi`|->|bitmap|
|`rcx`|=|bitmap size in qwords|
|`rax`|=|bit index to clear|

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/BitmapBitClear.dot.png)

## Functions called by BitmapBitClear


## Functions that call BitmapBitClear

* [BitmapTest](funcs/BitmapTest.md) - Runs regression tests of bitmap functions
* [PMemFree4K](funcs/PMemFree4K.md) - Frees a 4kB pageframe

