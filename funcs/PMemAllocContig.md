# Function [PMem](mods/PMem.md).PMemAllocContig

Allocates a block of physical pageframes

## Detail:

The 'block size' parameter is only a polite suggestion.  This function may
allocate more than requested, so check the return value!

Unlike PMemAllocBlock, this will never allocate a block smaller than
requested.  This is for allocating regions of memory that need to be
physically contiguous.


## Pass:

|location||description|
|:---|:---:|:---|
|`rcx`|=|requested block size in 4K pageframes|

## Return:

|location||description|
|:---|:---:|:---|
|`cf`|=|clear on success, set if no available pageframes|
|`rax`|->|first pageframe in block (physical address)|
|`rbx`|=|allocated block size (see note)|

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/PMemAllocContig.dot.png)

## Functions called by PMemAllocContig


## Functions that call PMemAllocContig


