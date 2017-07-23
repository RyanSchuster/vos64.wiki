# Module PMem

Physical memory (pageframe) allocator

## Detail:



## Callgraph:

![Callgraph](mods/PMem.dot.png)

## Public Functions:

* [PMemInit](funcs/PMemInit.md) - Sets up the pageframe allocaor
* [PMemAlloc4K](funcs/PMemAlloc4K.md) - Allocates a 4kB pageframe
* [PMemAlloc2M](funcs/PMemAlloc2M.md) - Allocates a 2MB pageframe
* [PMemAllocBlock](funcs/PMemAllocBlock.md) - Allocates a block of physical pageframes
* [PMemAllocContig](funcs/PMemAllocContig.md) - Allocates a block of physical pageframes
* [PMemFree4K](funcs/PMemFree4K.md) - Frees a 4kB pageframe
* [PMemFree2M](funcs/PMemFree2M.md) - Frees a 2MB pageframe
* [PMemFreeBlock](funcs/PMemFreeBlock.md) - Frees a block of physical pageframes

## Modules called by PMem

* [Bitmap](mods/Bitmap.md) - Routines for managing bitmaps used for allocation

## Modules that call PMem

* Entry - 

