# Function [Entry](mods/Entry.md).Entry

Entry point for the kernel proper

## Detail:



## Pass:

None

## Return:

* Doesn't return

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/Entry.dot.png)

## Functions called by Entry

* [PMemInit](funcs/PMemInit.md) - Sets up the pageframe allocaor
* [DebugInit](funcs/DebugInit.md) - Sets up debug printing and sets up the breakpoint handler

## Functions that call Entry

* [StraponEntry](funcs/StraponEntry.md) - Entry point for the 32-bit to 64-bit stage

