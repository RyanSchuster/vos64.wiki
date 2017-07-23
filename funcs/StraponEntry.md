# Function [Strapon](Strapon).StraponEntry

Entry point for the 32-bit to 64-bit stage

## Detail:

Sets up some temporary paging structures, enters long mode, and jumps to the
entry point of the kernel proper (Entry).


## Pass:

None

## Return:

* Doesn't return

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/StraponEntry.dot.png)

## Functions called by StraponEntry

* [StraponMapPage](StraponMapPage) - Maps a 2M pageframe into virtual memory
* [Entry](Entry) - Entry point for the kernel proper

## Functions that call StraponEntry


