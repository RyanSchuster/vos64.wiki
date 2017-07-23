# Module PMem

Physical memory (pageframe) allocator

## Detail:



## Callgraph:

![Callgraph](mods/PMem.dot.png)

## Public Functions:

* [PMemInit](PMemInit) - Sets up the pageframe allocaor
* [PMemAlloc4K](PMemAlloc4K) - Allocates a 4kB pageframe
* [PMemAlloc2M](PMemAlloc2M) - Allocates a 2MB pageframe
* [PMemAllocBlock](PMemAllocBlock) - Allocates a block of physical pageframes
* [PMemAllocContig](PMemAllocContig) - Allocates a block of physical pageframes
* [PMemFree4K](PMemFree4K) - Frees a 4kB pageframe
* [PMemFree2M](PMemFree2M) - Frees a 2MB pageframe
* [PMemFreeBlock](PMemFreeBlock) - Frees a block of physical pageframes

## Modules called by PMem

* [Bitmap](Bitmap) - Routines for managing bitmaps used for allocation

## Modules that call PMem

* Entry - 

