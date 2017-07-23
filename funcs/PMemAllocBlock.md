# Function [PMem](mods/PMem.md).PMemAllocBlock

Allocates a block of physical pageframes

## Detail:

This is for allocating regions of memory that do not have to be physically
contiguous.

The 'block size' parameter is only a polite suggestion.  This function may
allocate less or possibly more than requested - check the return value! Rcx
returns the original requested block size minus the number of blocks
allocated to set up for repeated calls.  It will return zero in the case
where the allocated block is larger than requested.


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
|`rcx`|=|number of requested pageframes not allocated|

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/PMemAllocBlock.dot.png)

## Functions called by PMemAllocBlock


## Functions that call PMemAllocBlock


