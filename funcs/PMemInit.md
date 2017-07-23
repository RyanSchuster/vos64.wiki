# Function [PMem](mods/PMem.md).PMemInit

Sets up the pageframe allocaor

## Detail:



## Pass:

|location||description|
|:---|:---:|:---|
|`rbx`|->|multiboot data structure (physical address)|

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/PMemInit.dot.png)

## Functions called by PMemInit

* [PMemFreeBlock](funcs/PMemFreeBlock.md) - Frees a block of physical pageframes

## Functions that call PMemInit

* [Entry](funcs/Entry.md) - Entry point for the kernel proper

