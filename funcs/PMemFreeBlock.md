# Function [PMem](mods/PMem.md).PMemFreeBlock

Frees a block of physical pageframes

## Detail:

This is used to free blocks allocated by both PMemAllocBlock and
PMemAllocContig.  The size parameter must be the size of the block allocated,
not the size of the block originally requested.  This is why the return value
of PMemAllocBlock and PMemAllocContig are important.


## Pass:

|location||description|
|:---|:---:|:---|
|`rax`|->|pageframe (physical address)|
|`rbx`|=|block size in 4K pageframes|

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/PMemFreeBlock.dot.png)

## Functions called by PMemFreeBlock

* [PMemFindRegion](funcs/PMemFindRegion.md) - Finds a region?

## Functions that call PMemFreeBlock

* [PMemInit](funcs/PMemInit.md) - Sets up the pageframe allocaor

