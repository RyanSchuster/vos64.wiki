# Function [Entry](Entry).Entry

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

* [PMemInit](PMemInit) - Sets up the pageframe allocaor
* [DebugInit](DebugInit) - Sets up debug printing and sets up the breakpoint handler

## Functions that call Entry

* [StraponEntry](StraponEntry) - Entry point for the 32-bit to 64-bit stage

