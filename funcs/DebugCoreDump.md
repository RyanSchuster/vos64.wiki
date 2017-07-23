# Function [Debug](Debug).DebugCoreDump

Dumps a block of memory to the screen in hex/ascii

## Detail:

output looks like this:

`xxxxxxxxxxxxxxxx yy yy yy (. . .) yy zzz...z`

x - address

y - hex data

z - ascii data

FIXME: will crash if address is bad


## Pass:

|location||description|
|:---|:---:|:---|
|`rdi`|->|memory to dump|
|`rcx`|=|number of 16-byte blocks to dump|

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/DebugCoreDump.dot.png)

## Functions called by DebugCoreDump

* [DebugNewLine](DebugNewLine) - Puts the cursor on the next line
* [DebugPutChar](DebugPutChar) - Prints a character, handling special characters
* [DebugPutRaw](DebugPutRaw) - Prints a character, not handling special characters
* [DebugPrintHexB](DebugPrintHexB) - Prints a (8-bit) byte in hex
* [DebugPrintHexQ](DebugPrintHexQ) - Prints a (64-bit) qword in hex

## Functions that call DebugCoreDump


