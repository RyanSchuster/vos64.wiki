# Function [Debug](Debug).DebugPrintHexQ

Prints a (64-bit) qword in hex

## Detail:



## Pass:

|location||description|
|:---|:---:|:---|
|`rdx`|=|number to print|

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/DebugPrintHexQ.dot.png)

## Functions called by DebugPrintHexQ

* [DebugPrintHex](DebugPrintHex) - Internally called by DebugPrintHex[B|W|D|Q]

## Functions that call DebugPrintHexQ

* [BitmapPrint](BitmapPrint) - Prints bitmap contents for debugging
* [DebugCoreDump](DebugCoreDump) - Dumps a block of memory to the screen in hex/ascii
* [DebugRegComp](DebugRegComp) - Compares two register snapshots

