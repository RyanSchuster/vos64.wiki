# Function [Debug](Debug).DebugPutRaw

Prints a character, not handling special characters

## Detail:

Nonprintable characters are displayed as '.'


## Pass:

|location||description|
|:---|:---:|:---|
|`al`|=|character to print|

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/DebugPutRaw.dot.png)

## Functions called by DebugPutRaw

* [DebugPutChar](DebugPutChar) - Prints a character, handling special characters

## Functions that call DebugPutRaw

* [DebugCoreDump](DebugCoreDump) - Dumps a block of memory to the screen in hex/ascii

